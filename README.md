# temperature_compensated_fpga_clock
A digital clock on FPGA which is compensated with the drift of clock frequency with varying temperature 



# Adaptive Digital Clock - README

## Temperature-Compensated FPGA Clock for Nexys A7-100T

This project implements a digital clock that automatically corrects for crystal oscillator drift caused by temperature changes. The clock reads the FPGA's internal die temperature via XADC, looks up a pre-computed correction value, and adjusts the second generation accordingly.

### How It Works

The 100 MHz MEMS oscillator on the Nexys A7 drifts with temperature according to:
> **Δf/f₀ = β × (T − T₀)² where β = −0.035 ppm/°C², T₀ = 25°C**

At 70°C, the crystal runs ~7,088 cycles/sec slower. This clock compensates by counting to 99,992,912 instead of 100,000,000 at that temperature.

### System Architecture

```
CLK100MHZ → XADC (temp reader) → LUT (61-entry) → seconds_generator → time_counter → 7-seg display
                    ↑                              │
                    └────── temperature ──────────┘
```

### Key Modules

| Module | Function |
|--------|----------|
| `adaptive_clock_top` | Top-level integration |
| `xadc_temp_reader` | Reads FPGA die temp every 100ms |
| `drift_lut_table` | 61-entry lookup table (20-80°C) |
| `seconds_generator` | Counts to corrected value with fractional precision |
| `time_counter` | HH:MM:SS counter with time setting |
| `button_debounce` | 20ms debounce for mechanical buttons |
| `seven_seg_mux` | 8-digit multiplexed 7-segment driver |

### Button Controls

| Button | Function |
|--------|----------|
| BTNC | Toggle between clock and temperature display |
| BTNU | Cycle: NORMAL → SET_HOURS → SET_MINUTES → NORMAL |
| BTNR | Increment selected field (hours or minutes) |

### Display Format

- **Clock mode:** `HH.MM.SS` (dots act as colon separators)
- **Temp mode:** `  TT   ` (temperature centered, DP after value)

### LED Indicators

- `LED[7:0]` - Current temperature (binary)
- `LED[9:8]` - Set mode state (00=normal, 01=hours, 10=minutes)
- `LED[14]` - 1-second heartbeat
- `LED[15]` - Set mode active

### Drift Correction Results

| Temperature | Correction | Daily Improvement |
|-------------|------------|-------------------|
| 25°C | None (nominal) | Baseline |
| 40°C | -7.9 ppm | ~0.68 sec/day |
| 55°C | -31.5 ppm | ~2.72 sec/day |
| 70°C | -70.9 ppm | ~6.12 sec/day |

### Pin Assignments (Nexys A7-100T)

| Signal | Pin | Signal | Pin |
|--------|-----|--------|-----|
| CLK100MHZ | E3 | SEG[6:0] | T10,R10,K16,K13,P15,T11,L18 |
| CPU_RESETN | C12 | DP | H15 |
| BTNC | N17 | AN[7:0] | J17,J18,T9,J14,P14,T14,K2,U13 |
| BTNU | M18 | | |
| BTNR | M17 | | |

### Requirements

- **Board:** Nexys A7-100T (Artix-7 XC7A100T)
- **Tools:** Vivado (any version with XADC support)
- **Clock:** 100 MHz (on-board DSC1033CC1)

### Usage

1. Synthesize and implement the design in Vivado
2. Load the bitstream onto the Nexys A7
3. Press CPU_RESETN to initialize (clock starts at 12:00:00)
4. Use BTNU/R to set time, BTNC to view temperature

### Accuracy

The clock maintains ±1% accuracy across the 20-80°C operating range through active temperature compensation.






