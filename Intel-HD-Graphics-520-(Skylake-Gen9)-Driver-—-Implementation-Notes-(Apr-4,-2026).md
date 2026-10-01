# Intel HD Graphics 520 (Skylake Gen9) Driver — Implementation Notes

**Date:** 2026-04-04  
**Hardware:** Intel HD Graphics 520, PCI 8086:1916, Skylake GT2  
**Verified on real hardware**

---

## Register Corrections vs. Earlier Gen6/Gen7 Documentation

Most open-source references for Intel GPU registers target Gen6 (Sandy Bridge) or Gen7
(Ivy Bridge/Haswell). Skylake Gen9 uses different bit layouts for several key registers.
These were determined empirically from hardware register dumps.

### GEN6_RPSTAT1 (0x0A01C) — GPU Frequency Status

| Field | Gen6/7 (documented) | Skylake Gen9 (actual) |
|-------|---------------------|-----------------------|
| Current freq (CAGF) | bits 14:8, 7-bit, 50 MHz units | bits 31:24, 8-bit, 50 MHz units |

Hardware evidence: at idle the register reads `0x03000000`. Bits 31:24 = 0x03 → 3 × 50 = **150 MHz**,
which matches the expected Skylake GT2 idle frequency. All other bit ranges read zero.

After a SW boost request the register read `0x1C800006`. Bits 31:24 = 0x1C = 28 → 28 × 50 = **1400 MHz**,
consistent with the GPU ramping up under a boost hint.

```c
#define GEN6_CAGF_SHIFT   24
#define GEN6_CAGF_MASK    (0xFFu << 24)

uint32_t gfx_get_gpu_freq(gfx_pci_t *pci)
{
    uint32_t rpstat1 = gfx_ind(pci, GEN6_RPSTAT1);
    return ((rpstat1 & GEN6_CAGF_MASK) >> GEN6_CAGF_SHIFT) * 50;
}
```

### GEN6_RPNSWREQ (0x0A008) — SW Frequency Request

| Field | Description |
|-------|-------------|
| Bit 31 | SW request enable (1 = active) |
| Bits 23:16 | Requested frequency in 50 MHz units |

BIOS reset value observed: `0x03018000`. Bits 23:16 = 0x01 → 50 MHz SW floor request.
Bits 31:24 = 0x03 are BIOS-specific turbo control bits, not part of the freq field.

Writing `0x80070000` (bit31=1, bits23:16=7 → 350 MHz) is confirmed to land correctly
(register reads back the written value). However, `RPNSWREQ` is a **boost hint**, not a
hard frequency cap. The hardware RPS (Render P-State) engine will satisfy the request
up to the hardware maximum but will not downclock below its own idle floor.

```c
#define GEN6_TURBO_DISABLE  (1u << 31)
#define GEN6_FREQ_SHIFT     16
#define GEN6_FREQ_MASK      (0xFFu << 16)

bool gfx_set_gpu_freq(gfx_pci_t *pci, uint32_t freq_mhz)
{
    uint32_t freq_units = freq_mhz / 50;
    gfx_outd(pci, GEN6_RPNSWREQ, GEN6_TURBO_DISABLE | (freq_units << GEN6_FREQ_SHIFT));
    return true;
}
```

To release the SW request and return control to hardware RPS, write 0 to RPNSWREQ.

### GT_PERF_STATUS (0x0A000) — Performance Status

Bits 7:0 on Skylake read as 0x20 = 32 → 32 × 50 = **1600 MHz**. This is the **RP0 cap
frequency** (maximum turbo frequency the platform allows), not a render busy percentage.
Render engine utilization is not available from a single register read on Skylake; it
requires a sampling window using the RC6 residency counters.

The `gfx_perf_status_t` struct field is named `rp0_freq_units` accordingly.

---

## Force Wake Protocol

Force wake must be held for any MMIO register access to the GT power domain. The
`FORCE_WAKE_MT` / `FORCE_WAKE_MT_ACK` mechanism (multi-threaded force wake) is used.

**Critical constraint:** Force wake is not re-entrant. The ACK register stays set (=1)
while wake is held. A second call to `gfx_enter_force_wake()` while wake is already
active will spin waiting for ACK to clear and time out after 10 ms.

**Solution:** All functions that access GT registers (`gfx_get_perf_status`,
`gfx_set_gpu_freq`, `gfx_configure_rc6`) require the caller to hold force wake. They do
not acquire it internally. The demo in `gfx_init()` wraps all 10 tests in a single
`gfx_enter_force_wake` / `gfx_exit_force_wake` pair.

```c
/* Correct usage */
if (gfx_enter_force_wake(pci)) {
    gfx_get_gpu_freq(pci);       /* safe — wake held */
    gfx_get_perf_status(pci, &s); /* safe — wake held */
    gfx_set_gpu_freq(pci, 750);  /* safe — wake held */
    gfx_exit_force_wake(pci);
}
```

---

## gfx_ind / gfx_outd Macro Fix

The original macros lacked parentheses around the `pci` parameter:

```c
/* Before — broken when called with &gfx_pci */
#define gfx_ind(pci, reg)  mmio_ind((uint8_t*)pci->mmio_bar + reg)
/* (uint8_t*)pci expands to ((uint8_t*)(&gfx_pci))->mmio_bar — wrong */

/* After — correct */
#define gfx_ind(pci, reg)  mmio_ind((uint8_t*)(pci)->mmio_bar + (reg))
```

---

## Verified Hardware Observations (2026-04-04)

| Measurement | Value | Notes |
|-------------|-------|-------|
| Idle GPU frequency | 150 MHz | RPSTAT1 bits 31:24 = 0x03 |
| RP0 cap frequency | 1600 MHz | GT_PERF_STATUS bits 7:0 = 0x20 |
| After 750 MHz boost request | 1400 MHz | GPU ramps to near-max |
| After clearing RPNSWREQ | 150 MHz | Returns to idle |
| DIMM CH0 / CH1 | 0x00000110 / 0x00000110 | Matched → swizzle enabled |
| ARB_CTL after swizzle | 0x0E663056 | Bit 13 set (tiled swizzle) |
| TILE_CTL after swizzle | 0x00000001 | Bit 0 set |
| Interrupt status (DEIIR) | 0x0 | No pending interrupts at boot |
| All display pipes | DISABLED | Expected — no display init yet |
| VGA mode | Disabled | Cleared by gfx_disable_vga() |
| Stolen memory size | 0 MB | BIOS configured; GTT still functional |
| GTT size | 1 MB | 262144 total entries, 65536 mappable |

---

## Frequency Scaling Behavior

`RPNSWREQ` is a **request**, not a hard limit. The hardware RPS engine interprets it as:
- A boost hint when the requested freq > current freq → GPU ramps up
- A downclock request when requested freq < current freq → **ignored** by hardware RPS

To enforce a frequency ceiling, `GEN6_RP_INTERRUPT_LIMITS` (0xA014) must also be
programmed with min/max bounds. This requires full RPS initialization (RP0/RP1/RPn
frequency programming, evaluation interval, idle hysteresis) which is not yet
implemented. The current `gfx_set_gpu_freq` is suitable for boost requests only.

---

## Files Modified

- `kernel/device/display/gfx.c` — frequency read/write functions, force wake protocol,
  demo test sequence
- `kernel/device/display/gfx.h` — `gfx_perf_status_t` field rename, macro parentheses
- `kernel/device/display/gfx_reg.h` — corrected `GEN6_CAGF_SHIFT/MASK` (24, not 8),
  corrected `GEN6_FREQ_MASK` (8-bit at bits 23:16, not 9-bit), removed incorrect
  `GEN6_TURBO_DISABLE_MASK`/`MIN_SHIFT`/`MAX_SHIFT` constants
