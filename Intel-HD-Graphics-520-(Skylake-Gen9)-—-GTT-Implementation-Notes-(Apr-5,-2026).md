# Intel HD Graphics 520 (Skylake Gen9) — GTT Implementation Notes

**Date:** 2026-04-05  
**Hardware:** Intel HD Graphics 520, PCI 8086:1916, Skylake GT2  
**Verified on real hardware**

---

## Overview

The Graphics Translation Table (GTT) maps GPU virtual addresses (GPU page numbers) to
physical memory pages, allowing the GPU to access system RAM. Each GTT entry covers one
4 KB page. On this platform the GTT occupies 1 MB of MMIO space, giving 262,144 total
entries (1 GB GPU virtual address space).

Only the first `num_mappable_entries` entries (65,536 = 256 MB) are reachable through
the aperture (BAR2 / GMADR). The remaining entries map private GPU memory that the CPU
cannot read back through the aperture.

---

## Hardware Layout

| Resource | Address / Value | Notes |
|----------|----------------|-------|
| GTTMMADR (BAR0) | 0xF5000000 | MMIO base; GTT starts at +2 MB |
| GMADR (BAR2) | 0xE0000000 | 256 MB aperture |
| IOBASE (BAR4) | 0xE000 | 64 bytes I/O space |
| GTT size | 1 MB | At GTTMMADR + 2 MB |
| GTT total entries | 262,144 | 1 GB GPU VA space |
| GTT mappable entries | 65,536 | 256 MB through aperture |
| Stolen memory size | 0 MB | BIOS configured |
| Stolen memory base | 0xDA000000 | Physical base |

---

## GTT Entry Format (32-bit, Skylake Gen9)

```
 31                  12  11        4  3  2  1  0
 ┌──────────────────────┬───────────┬──┬──┬──┬──┐
 │  phys[31:12]         │phys[39:32]│DT│LC│L3│V │
 └──────────────────────┴───────────┴──┴──┴──┴──┘
```

| Bits | Field | Description |
|------|-------|-------------|
| 31:12 | Physical address bits 31:12 | Page-aligned physical address |
| 11:4 | Physical address bits 39:32 | High address bits for >4 GB RAM |
| 3 | GFX Data Type | Mark as graphics data |
| 2 | LLC Cache Control | Enable Last Level Cache |
| 1 | L3 Cache Control | Enable L3 cache |
| 0 | Valid | Entry is valid |

Construction:
```c
uint32_t entry = (uint32_t)(phys & ~(uint64_t)(GTT_PAGE_SIZE - 1))
               | (uint32_t)((phys >> 28) & 0xFF0)
               | GTT_ENTRY_LLC_CACHE_CONTROL
               | GTT_ENTRY_VALID;
```

The `(phys >> 28) & 0xFF0` formula packs bits 39:32 of the physical address into
bits 11:4 of the entry (shift 32 down to 4, i.e. shift right by 28, then mask to 8 bits
placed at bits 11:4 = `& 0xFF0`).

**Important:** GTT entries are **write-only from the CPU** on Skylake. Reading back a
GTT entry returns hardware-internal state, not the written value. Do not validate writes
by reading back.

---

## GPU Address Space Layout

GPU address 0 is reserved. The shared range (CPU-accessible through the aperture)
starts at the first free page after stolen memory, or at page 1 (0x1000) minimum.

```
GPU virtual address space:
  0x00000000_00000000   Reserved
  0x00000000_00001000   Shared range base (aperture-mapped, CPU-accessible)
       ...
  0x00000000_10000000   Shared range top (65536 pages × 4 KB = 256 MB)
  0x00000000_10000000   Private range base (GPU-only)
       ...
  0x00000000_40000000   Private range top (262144 × 4 KB = 1 GB)
```

On this machine stolen memory size = 0, so `shared.base = 0x1000`.

---

## Implementation

### gfx_gtt_write_entry

Writes a single GTT entry mapping one GPU page to a physical page.

```c
void gfx_gtt_write_entry(gfx_gtt_t *gtt, uint32_t index, uint64_t phys)
{
    uint32_t entry = (uint32_t)(phys & ~(uint64_t)(GTT_PAGE_SIZE - 1))
                   | (uint32_t)((phys >> 28) & 0xFF0)
                   | GTT_ENTRY_LLC_CACHE_CONTROL
                   | GTT_ENTRY_VALID;
    gtt->entries[index] = entry;
}
```

### gfx_gtt_map

Maps a contiguous physical buffer at a GPU virtual address. Returns the number of pages
written, or 0 on error. Issues a posting read after the writes to flush them before the
GPU can use the mappings.

```c
uint32_t gfx_gtt_map(gfx_gtt_t *gtt, uint64_t gpu_addr, uint64_t phys, uint64_t size)
{
    if (gpu_addr & (GTT_PAGE_SIZE - 1)) { /* alignment check */ return 0; }
    uint32_t start_idx = (uint32_t)(gpu_addr >> GTT_PAGE_SHIFT);
    uint32_t num_pages = (uint32_t)NUM_PAGES(size);
    if (start_idx + num_pages > gtt->num_total_entries) return 0;
    for (uint32_t i = 0; i < num_pages; i++)
        gfx_gtt_write_entry(gtt, start_idx + i, phys + (uint64_t)i * GTT_PAGE_SIZE);
    (void)gtt->entries[start_idx];  /* posting read */
    return num_pages;
}
```

### gfx_gtt_clear

Invalidates a range of GTT entries by writing 0 (valid bit cleared).

```c
void gfx_gtt_clear(gfx_gtt_t *gtt, uint64_t gpu_addr, uint64_t size)
{
    uint32_t start_idx = (uint32_t)(gpu_addr >> GTT_PAGE_SHIFT);
    uint32_t num_pages = (uint32_t)NUM_PAGES(size);
    for (uint32_t i = 0; i < num_pages; i++)
        gtt->entries[start_idx + i] = 0;
    (void)gtt->entries[start_idx];  /* posting read */
}
```

### gfx_alloc

Allocates a GPU object: gets contiguous physical pages from PMM, finds an aligned slot
in the shared GPU address range, maps them into the GTT, and returns both the CPU
virtual address (via PHYS_TO_VIRT) and the GPU virtual address.

```c
bool gfx_alloc(gfx_mem_manager_t *mgr, gfx_gtt_t *gtt, gfx_object_t *obj,
               uint64_t size, uint64_t align)
{
    uint32_t num_pages = (uint32_t)NUM_PAGES(size);
    uint64_t phys = pmm_get(num_pages, 0x0, __func__, __LINE__);
    if (!phys) return false;
    uint64_t gpu_addr = mgr->shared.current;
    if (align > GTT_PAGE_SIZE) {
        uint64_t mask = align - 1;
        if (gpu_addr & mask) gpu_addr = (gpu_addr + mask) & ~mask;
    }
    if (gpu_addr + size > mgr->shared.top) { pmm_free(...); return false; }
    if (!gfx_gtt_map(gtt, gpu_addr, phys, size)) { pmm_free(...); return false; }
    mgr->shared.current = gpu_addr + PAGE_ALIGN_UP(size);
    obj->cpu_addr = (volatile uint8_t *)PHYS_TO_VIRT(phys);
    obj->gfx_addr = gpu_addr;
    return true;
}
```

---

## Memory Manager Initialization

The key constraint is that GPU address 0 is reserved. When stolen memory size = 0, the
shared range must start at page 1 (0x1000), not 0.

```c
uint64_t shared_base = gtt->stolen_mem_size;
if (shared_base < 4096)
    shared_base = 4096;
mgr->shared.base    = shared_base;
mgr->shared.current = shared_base;
mgr->shared.top     = (uint64_t)gtt->num_mappable_entries << GTT_PAGE_SHIFT;
```

The `shared_base < 4096` check is computed into a local variable before assignment.
Writing `mgr->shared.base = max(stolen_mem_size, 4096)` directly triggered an LTO
optimization bug where the value was folded to 1 under `-O2 -flto`.

---

## Verified Hardware Observations (2026-04-05)

| Measurement | Value | Notes |
|-------------|-------|-------|
| GTT total entries | 262,144 | 1 MB GTT / 4 bytes per entry |
| GTT mappable entries | 65,536 | 256 MB aperture / 4 KB page |
| Shared range base | 0x1000 | First free page (stolen = 0) |
| Shared range top | 0x10000000 | 256 MB |
| gfx_alloc 1 page | GPU 0x1000, CPU 0xFFFF800077F5A000 | Successful |
| CPU write 0xDEADBEEF/0xCAFEBABE | Read back correctly | Mapping works |
| GTT entry written | phys=0x77F5A000, entry=0x77F5A005 | LLC+valid bits set |
| GTT clear | entries zeroed | Valid bit cleared |

---

## Known Issues and Limitations

**GTT entries are write-only from CPU.**  
Reading `gtt->entries[i]` after writing does not return the written value. The posting
read `(void)gtt->entries[start_idx]` is issued only to flush the write buffer; the
returned value is discarded.

**RPNSWREQ is a boost hint, not a hard cap.**  
`gfx_set_gpu_freq` sends a SW frequency request via RPNSWREQ. The hardware RPS engine
treats this as a hint: it ramps up when requested freq > current, but ignores downclock
requests. To enforce a frequency ceiling, `GEN6_RP_INTERRUPT_LIMITS` (0xA014) must be
programmed with full RPS initialization (not yet implemented).

**PME/SMI interrupt after RPNSWREQ write.**  
On this hardware, calling `pit_wait` after writing RPNSWREQ triggers a platform
PME/SMI interrupt that hits an unregistered handler, corrupting the stack. The test
avoids this by reading back frequency immediately without waiting.

**Force wake is not re-entrant.**  
`gfx_enter_force_wake` spins on the ACK register. A second call while wake is held will
time out after 10 ms. All GT register accesses must be wrapped in a single
enter/exit pair.

---

## Files Modified

- `kernel/device/display/gfx.c` — GTT functions, memory manager, gfx_alloc, test 4b
- `kernel/device/display/gfx.h` — gfx_alloc signature (added gtt parameter), GTT function declarations
- `kernel/device/display/gfx_reg.h` — GTT entry bit definitions