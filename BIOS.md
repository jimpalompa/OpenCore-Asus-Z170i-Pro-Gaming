# BIOS settings · Asus Z170i Pro Gaming

**BIOS version 3805**

Start with **Exit > Load Optimized Defaults**, then change the rows where the **Used** value is in bold. Every other setting keeps its default.

- ✅ = Dortania recommendation, from the OpenCore Install Guide, [Skylake: Intel BIOS settings](https://dortania.github.io/OpenCore-Install-Guide/config.plist/skylake.html#intel-bios-settings), plus the iGPU and dGPU settings.
- 🟠 = Personal preference: my own choice for this build, not needed to boot macOS.
- **Bold** = Used value changed from the default.
- Info-only lines (versions, temperatures, voltages, clock) are left out or summarized in one line per page. Device names (drives, USB sticks) are the ones in this build.

## Contents
- [Main](#main)
- [Ai Tweaker](#ai-tweaker)
- [Advanced](#advanced)
- [Monitor](#monitor)
- [Boot](#boot)
- [Tool](#tool)
- [Exit](#exit)

## EZ Mode
The BIOS opens in EZ Mode by default (see **Boot > Boot Configuration > Setup Mode**). Its X.M.P. (Disabled), Intel Rapid Storage Technology (Off), EZ System Tuning (Normal) and Boot Priority controls mirror the Advanced Mode settings below; press F7 for Advanced Mode.

## Main
_Info: BIOS Version 3805 x64, Build Date 05/16/2018, EC Version MBEC-GMB-0110, ME Firmware Version 11.8.50.3470, PCH Stepping D1, Intel(R) Core(TM) i5-6600K CPU @ 3.50GHz, Total Memory 16384 MB, Memory Frequency 2133 MHz, Access Level Administrator._

| Setting         | Default        | Used           | Why | Comment |
| --------------- | -------------- | -------------- | :-: | ------- |
| System Language | English        | English        |     |         |
| System Date     | (current date) | (current date) |     |         |
| System Time     | (current time) | (current time) |     |         |

### Security
_Info: password rules (Minimum length 3, Maximum length 20), Administrator Password Not Installed, User Password Not Installed._

| Setting                | Default   | Used      | Why | Comment |
| ---------------------- | --------- | --------- | :-: | ------- |
| Administrator Password | (not set) | (not set) |     |         |
| User Password          | (not set) | (not set) |     |         |

## Ai Tweaker
_Info: Target CPU Turbo-Mode Frequency 3900MHz, Target DRAM Frequency 2133MHz, Target Cache Frequency 3900MHz; with iGPU Multi-Monitor Enabled also Target CPU Graphics Frequency 1150MHz. The voltage rows show the live voltage next to the setting._

| Setting                               | Default                         | Used                            | Why | Comment                                                                                        |
| ------------------------------------- | ------------------------------- | ------------------------------- | :-: | ---------------------------------------------------------------------------------------------- |
| Ai Overclock Tuner                    | Auto                            | **XMP**                         | 🟠  | Better performance (XMP profile: DDR4-3000, 1.35 V). Options: Auto, Manual, XMP                |
| XMP                                   | XMP DDR4-3000 15-17-17-35-1.35V | XMP DDR4-3000 15-17-17-35-1.35V |     | Shown when Ai Overclock Tuner is XMP. The memory's XMP profile (the name is cut off on screen) |
| BCLK Frequency                        | 100.0000                        | 100.0000                        |     | Shown when Ai Overclock Tuner is XMP or Manual                                                 |
| ASUS MultiCore Enhancement            | Auto                            | Auto                            |     |                                                                                                |
| CPU Core Ratio                        | Auto                            | Auto                            |     | XMP sets it to Sync All Cores                                                                  |
| 1-Core Ratio Limit                    | Auto                            | Auto                            |     | Shown when CPU Core Ratio is Sync All Cores (as XMP sets it)                                   |
| 2-Core Ratio Limit                    | Auto                            | Auto                            |     | Shown when CPU Core Ratio is Sync All Cores; greyed out                                        |
| 3-Core Ratio Limit                    | Auto                            | Auto                            |     | Shown when CPU Core Ratio is Sync All Cores; greyed out                                        |
| 4-Core Ratio Limit                    | Auto                            | Auto                            |     | Shown when CPU Core Ratio is Sync All Cores; greyed out                                        |
| BCLK Frequency : DRAM Frequency Ratio | Auto                            | Auto                            |     |                                                                                                |
| DRAM Odd Ratio Mode                   | Enabled                         | Enabled                         |     |                                                                                                |
| DRAM Frequency                        | Auto                            | Auto                            |     | XMP sets it to DDR4-3000MHz                                                                    |
| TPU                                   | Keep Current Settings           | Keep Current Settings           |     |                                                                                                |
| EPU Power Saving Mode                 | Disabled                        | Disabled                        |     |                                                                                                |
| CPU SVID Support                      | Auto                            | Auto                            |     |                                                                                                |
| CPU Core/Cache Current Limit Max.     | Auto                            | Auto                            |     |                                                                                                |
| Min. CPU Cache Ratio                  | Auto                            | Auto                            |     |                                                                                                |
| Max CPU Cache Ratio                   | Auto                            | Auto                            |     |                                                                                                |
| CPU Over-voltage Restrictor           | On                              | On                              |     |                                                                                                |
| CPU Core/Cache Voltage                | Auto                            | Auto                            |     |                                                                                                |
| DRAM Voltage                          | Auto                            | Auto                            |     | XMP sets it to 1.3500                                                                          |
| CPU VCCIO Voltage                     | Auto                            | Auto                            |     |                                                                                                |
| CPU System Agent Voltage              | Auto                            | Auto                            |     |                                                                                                |
| PCH Core Voltage                      | Auto                            | Auto                            |     |                                                                                                |
| CPU Standby Voltage                   | Auto                            | Auto                            |     |                                                                                                |

Submenus on this page, in BIOS order: DRAM Timing Control, DIGI+ Power control, Internal CPU Power Management, Tweaker's Paradise (between CPU SVID Support and CPU Core/Cache Current Limit Max.) and DRAM REF Voltage Control (last).

### DRAM Timing Control
_Info: the CHA and CHB boxes show the timing in use per channel._

| Setting                      | Default           | Used              | Why | Comment           |
| ---------------------------- | ----------------- | ----------------- | :-: | ----------------- |
| **Primary Timings**          |                   |                   |     |                   |
| DRAM CAS# Latency            | Auto              | Auto              |     | XMP sets it to 15 |
| DRAM RAS# to CAS# Delay      | Auto              | Auto              |     | XMP sets it to 17 |
| DRAM RAS# ACT Time           | Auto              | Auto              |     | XMP sets it to 35 |
| DRAM Command Rate            | Auto              | Auto              |     |                   |
| **Secondary Timings**        |                   |                   |     |                   |
| DRAM RAS# to RAS# Delay L    | Auto              | Auto              |     |                   |
| DRAM RAS# to RAS# Delay S    | Auto              | Auto              |     |                   |
| DRAM REF Cycle Time          | Auto              | Auto              |     |                   |
| DRAM Refresh Interval        | Auto              | Auto              |     |                   |
| DRAM WRITE Recovery Time     | Auto              | Auto              |     |                   |
| DRAM READ to PRE Time        | Auto              | Auto              |     |                   |
| DRAM FOUR ACT WIN Time       | Auto              | Auto              |     |                   |
| DRAM WRITE to READ Delay     | Auto              | Auto              |     |                   |
| DRAM WRITE to READ Delay L   | Auto              | Auto              |     |                   |
| DRAM WRITE to READ Delay S   | Auto              | Auto              |     |                   |
| DRAM CKE Minimum Pulse Width | Auto              | Auto              |     |                   |
| DRAM Write Latency           | Auto              | Auto              |     |                   |
| **Third Timings**            |                   |                   |     |                   |
| tRDRD_sg                     | Auto              | Auto              |     |                   |
| tRDRD_dg                     | Auto              | Auto              |     |                   |
| tRDWR_sg                     | Auto              | Auto              |     |                   |
| tRDWR_dg                     | Auto              | Auto              |     |                   |
| tWRWR_sg                     | Auto              | Auto              |     |                   |
| tWRWR_dg                     | Auto              | Auto              |     |                   |
| tWRRD_sg                     | Auto              | Auto              |     |                   |
| tWRRD_dg                     | Auto              | Auto              |     |                   |
| tRDRD_dr                     | Auto              | Auto              |     |                   |
| tRDRD_dd                     | Auto              | Auto              |     |                   |
| tRDWR_dr                     | Auto              | Auto              |     |                   |
| tRDWR_dd                     | Auto              | Auto              |     |                   |
| tWRWR_dr                     | Auto              | Auto              |     |                   |
| tWRWR_dd                     | Auto              | Auto              |     |                   |
| tWRRD_dr                     | Auto              | Auto              |     |                   |
| tWRRD_dd                     | Auto              | Auto              |     |                   |
| TWRPRE                       | Auto              | Auto              |     |                   |
| TRDPRE                       | Auto              | Auto              |     |                   |
| tREFIX9                      | Auto              | Auto              |     |                   |
| OREF_RI                      | Auto              | Auto              |     |                   |
| **Misc.**                    |                   |                   |     |                   |
| MRC Fast Boot                | Auto              | Auto              |     |                   |
| DRAM CLK Period              | Auto              | Auto              |     |                   |
| Memory Scrambler             | Enabled           | Enabled           |     |                   |
| Channel A DIMM Control       | Enable both DIMMs | Enable both DIMMs |     |                   |
| Channel B DIMM Control       | Enable both DIMMs | Enable both DIMMs |     |                   |
| MCH Full Check               | Auto              | Auto              |     |                   |
| DLLBwEn                      | Auto              | Auto              |     |                   |
| DRAM SPD Write               | Disabled          | Disabled          |     |                   |

The submenus Skew Control and RTL IOL Control sit between DRAM Write Latency and Third Timings.

#### Skew Control

| Setting                   | Default | Used | Why | Comment |
| ------------------------- | ------- | ---- | :-: | ------- |
| ODT RTT WR (CHA)          | Auto    | Auto |     |         |
| ODT RTT PARK (CHA)        | Auto    | Auto |     |         |
| ODT RTT NOM (CHA)         | Auto    | Auto |     |         |
| ODT RTT WR (CHB)          | Auto    | Auto |     |         |
| ODT RTT PARK (CHB)        | Auto    | Auto |     |         |
| ODT RTT NOM (CHB)         | Auto    | Auto |     |         |
| ODT_READ_DURATION         | Auto    | Auto |     |         |
| ODT_READ_DELAY            | Auto    | Auto |     |         |
| ODT_WRITE_DURATION        | Auto    | Auto |     |         |
| ODT_WRITE_DELAY           | Auto    | Auto |     |         |
| Data Rising Slope         | Auto    | Auto |     |         |
| Data Rising Slope Offset  | Auto    | Auto |     |         |
| Cmd Rising Slope          | Auto    | Auto |     |         |
| Cmd Rising Slope Offset   | Auto    | Auto |     |         |
| Ctl Rising Slope          | Auto    | Auto |     |         |
| Ctl Rising Slope Offset   | Auto    | Auto |     |         |
| Clk Rising Slope          | Auto    | Auto |     |         |
| Clk Rising Slope Offset   | Auto    | Auto |     |         |
| Data Falling Slope        | Auto    | Auto |     |         |
| Data Falling Slope Offset | Auto    | Auto |     |         |
| Cmd Falling Slope         | Auto    | Auto |     |         |
| Cmd Falling Slope Offset  | Auto    | Auto |     |         |
| Ctl Falling Slope         | Auto    | Auto |     |         |
| Ctl Falling Slope Offset  | Auto    | Auto |     |         |
| Clk Falling Slope         | Auto    | Auto |     |         |
| Clk Falling Slope Offset  | Auto    | Auto |     |         |

#### RTL IOL Control
_Info: the box next to each setting shows the value in use._

| Setting                          | Default | Used | Why | Comment |
| -------------------------------- | ------- | ---- | :-: | ------- |
| DRAM RTL INIT value              | Auto    | Auto |     |         |
| DRAM RTL (CHA DIMM0 Rank0)       | Auto    | Auto |     |         |
| DRAM RTL (CHA DIMM0 Rank1)       | Auto    | Auto |     |         |
| DRAM RTL (CHA DIMM1 Rank0)       | Auto    | Auto |     |         |
| DRAM RTL (CHA DIMM1 Rank1)       | Auto    | Auto |     |         |
| DRAM RTL (CHB DIMM0 Rank0)       | Auto    | Auto |     |         |
| DRAM RTL (CHB DIMM0 Rank1)       | Auto    | Auto |     |         |
| DRAM RTL (CHB DIMM1 Rank0)       | Auto    | Auto |     |         |
| DRAM RTL (CHB DIMM1 Rank1)       | Auto    | Auto |     |         |
| DRAM IOL (CHA DIMM0 Rank0)       | Auto    | Auto |     |         |
| DRAM IOL (CHA DIMM0 Rank1)       | Auto    | Auto |     |         |
| DRAM IOL (CHA DIMM1 Rank0)       | Auto    | Auto |     |         |
| DRAM IOL (CHA DIMM1 Rank1)       | Auto    | Auto |     |         |
| DRAM IOL (CHB DIMM0 Rank0)       | Auto    | Auto |     |         |
| DRAM IOL (CHB DIMM0 Rank1)       | Auto    | Auto |     |         |
| DRAM IOL (CHB DIMM1 Rank0)       | Auto    | Auto |     |         |
| DRAM IOL (CHB DIMM1 Rank1)       | Auto    | Auto |     |         |
| **=== IO Latency offset ===**    |         |      |     |         |
| CHA IO_Latency_offset            | Auto    | Auto |     |         |
| CHB IO_Latency_offset            | Auto    | Auto |     |         |
| **=== IO Latency RFR delay ===** |         |      |     |         |
| CHA RFR delay                    | Auto    | Auto |     |         |
| CHB RFR delay                    | Auto    | Auto |     |         |

### DIGI+ Power control

| Setting                             | Default  | Used     | Why | Comment |
| ----------------------------------- | -------- | -------- | :-: | ------- |
| CPU Load-line Calibration           | Auto     | Auto     |     |         |
| CPU Current Capability              | Auto     | Auto     |     |         |
| CPU VRM Switching Frequency         | Auto     | Auto     |     |         |
| VRM Spread Spectrum                 | Disabled | Disabled |     |         |
| CPU Power Duty Control              | T.Probe  | T.Probe  |     |         |
| CPU Power Phase Control             | Auto     | Auto     |     |         |
| DRAM Current Capability             | 100%     | 100%     |     |         |
| DRAM Power Phase Control            | Extreme  | Extreme  |     |         |
| Fixed DRAM Switching Frequency(KHz) | 300      | 300      |     |         |

### Internal CPU Power Management

| Setting                            | Default | Used    | Why | Comment |
| ---------------------------------- | ------- | ------- | :-: | ------- |
| Intel(R) SpeedStep(tm)             | Auto    | Auto    |     |         |
| Turbo Mode                         | Enabled | Enabled |     |         |
| **Turbo Mode Parameters**          |         |         |     |         |
| Long Duration Package Power Limit  | Auto    | Auto    |     |         |
| Package Power Time Window          | Auto    | Auto    |     |         |
| Short Duration Package Power Limit | Auto    | Auto    |     |         |
| IA AC Load Line                    | Auto    | Auto    |     |         |
| IA DC Load Line                    | Auto    | Auto    |     |         |

### Tweaker's Paradise

| Setting              | Default | Used | Why | Comment |
| -------------------- | ------- | ---- | :-: | ------- |
| FCLK Frequency       | Auto    | Auto |     |         |
| Internal PLL Voltage | Auto    | Auto |     |         |

### DRAM REF Voltage Control

| Setting                                            | Default | Used | Why | Comment                |
| -------------------------------------------------- | ------- | ---- | :-: | ---------------------- |
| DRAM CTRL REF Voltage                              | Auto    | Auto |     |                        |
| DRAM DATA REF Voltage on CHB                       | Auto    | Auto |     |                        |
| DRAM DATA REF Voltage on CHA DIMM0 Rank0 BL0 … BL7 | Auto    | Auto |     | 8 settings, BL0 to BL7 |
| DRAM DATA REF Voltage on CHA DIMM0 Rank1 BL0 … BL7 | Auto    | Auto |     | 8 settings, BL0 to BL7 |
| DRAM DATA REF Voltage on CHB DIMM0 Rank0 BL0 … BL7 | Auto    | Auto |     | 8 settings, BL0 to BL7 |
| DRAM DATA REF Voltage on CHB DIMM0 Rank1 BL0 … BL7 | Auto    | Auto |     | 8 settings, BL0 to BL7 |

## Advanced
Submenus: Platform Misc Configuration, CPU Configuration, System Agent (SA) Configuration, PCH Configuration, PCH Storage Configuration, PCH-FW Configuration, Onboard Devices Configuration, APM Configuration, Network Stack Configuration, HDD/SSD SMART Information, USB Configuration.

### Platform Misc Configuration

| Setting                             | Default  | Used     | Why | Comment |
| ----------------------------------- | -------- | -------- | :-: | ------- |
| PCI Express Native Power Management | Disabled | Disabled |     |         |
| **PCH - PCI Express**               |          |          |     |         |
| PCH DMI ASPM                        | Disabled | Disabled |     |         |
| ASPM                                | Disabled | Disabled |     |         |
| **SA - PCI Express**                |          |          |     |         |
| DMI Link ASPM Control               | Disabled | Disabled |     |         |
| PEG - ASPM                          | Disabled | Disabled |     |         |

### CPU Configuration
_Info: CPU Signature 0x506E3, Microcode Patch C2, CPU speeds, 4Core(s) / 4Thread(s), Hyper Threading Technology Not Supported (i5), supported features, cache sizes._

| Setting                         | Default             | Used         | Why | Comment |
| ------------------------------- | ------------------- | ------------ | :-: | ------- |
| Active Processor Cores          | All                 | All          |     |         |
| Intel Virtualization Technology | Disabled            | **Enabled**  | ✅  |         |
| Hardware Prefetcher             | Enabled             | Enabled      |     |         |
| Adjacent Cache Line Prefetch    | Enabled             | Enabled      |     |         |
| SW Guard Extensions (SGX)       | Software Controlled | **Disabled** | ✅  |         |
| Tcc Offset Time Window          | Auto                | Auto         |     |         |

#### CPU - Power Management Control

| Setting                | Default  | Used     | Why | Comment                     |
| ---------------------- | -------- | -------- | :-: | --------------------------- |
| Intel(R) SpeedStep(tm) | Auto     | Auto     |     |                             |
| Turbo Mode             | Enabled  | Enabled  |     |                             |
| CPU C-states           | Auto     | Auto     |     |                             |
| CFG Lock               | Disabled | Disabled | ✅  | Lets macOS manage CPU power |

### System Agent (SA) Configuration
_Info: System Agent Bridge Name SkyLake, SA PCIe Code Version 1.0.5.0._

| Setting           | Default  | Used        | Why | Comment |
| ----------------- | -------- | ----------- | :-: | ------- |
| VT-d              | Disabled | Disabled    | ✅  |         |
| Above 4G Decoding | Disabled | **Enabled** | ✅  |         |

#### Graphics Configuration

| Setting             | Default  | Used        | Why | Comment                                                              |
| ------------------- | -------- | ----------- | :-: | -------------------------------------------------------------------- |
| Primary Display     | Auto     | **PCIE**    | ✅  | This build has a dGPU                                                |
| iGPU Multi-Monitor  | Disabled | **Enabled** | ✅  | This build has a dGPU (keeps the iGPU on, headless)                  |
| RC6(Render Standby) | Auto     | Auto        | ✅  | This build has a dGPU. Shown only when iGPU Multi-Monitor is Enabled |
| DVMT Pre-Allocated  | 64M      | 64M         | ✅  | Shown only when iGPU Multi-Monitor is Enabled                        |

#### DMI/OPI Configuration
_Info: DMI X4 Gen3._

| Setting            | Default | Used | Why | Comment |
| ------------------ | ------- | ---- | :-: | ------- |
| DMI Max Link Speed | Auto    | Auto |     |         |

#### PEG Port Configuration
_Info: PCIEX16_1 x16._

| Setting              | Default | Used | Why | Comment |
| -------------------- | ------- | ---- | :-: | ------- |
| PCIEX16_1 Link Speed | Auto    | Auto |     |         |

#### Memory Configuration

| Setting      | Default | Used    | Why | Comment |
| ------------ | ------- | ------- | :-: | ------- |
| Memory Remap | Enabled | Enabled |     |         |

### PCH Configuration
_Info: Name SKL PCH-H, Intel PCH SKU Name Z170, PCH Stepping D1, Hsio Revision 52._

| Setting               | Default | Used    | Why | Comment |
| --------------------- | ------- | ------- | :-: | ------- |
| IOAPIC 24-119 Entries | Enabled | Enabled |     |         |

#### PCI Express Configuration

| Setting    | Default | Used | Why | Comment |
| ---------- | ------- | ---- | :-: | ------- |
| PCIe Speed | Auto    | Auto |     |         |

### PCH Storage Configuration
_Info: the drive connected to each SATA port._

| Setting                | Default  | Used     | Why | Comment |
| ---------------------- | -------- | -------- | :-: | ------- |
| Hyper kit Mode         | Disabled | Disabled |     |         |
| SATA Controller(s)     | Enabled  | Enabled  |     |         |
| SATA Mode Selection    | AHCI     | AHCI     | ✅  |         |
| Aggressive LPM Support | Disabled | Disabled |     |         |
| SMART Self Test        | On       | On       |     |         |
| SATA6G_1(Gray)         | Enabled  | Enabled  |     |         |
| SATA6G_1 Hot Plug      | Disabled | Disabled |     |         |
| SATA6G_2(Gray)         | Enabled  | Enabled  |     |         |
| SATA6G_2 Hot Plug      | Disabled | Disabled |     |         |
| SATA6G_3(Gray)         | Enabled  | Enabled  |     |         |
| SATA6G_3 Hot Plug      | Disabled | Disabled |     |         |
| SATA6G_4(Gray)         | Enabled  | Enabled  |     |         |
| SATA6G_4 Hot Plug      | Disabled | Disabled |     |         |

The port lines with an arrow (SATA6G_1(Gray) to SATA6G_4(Gray) and M.2, last on the page) are not submenus: Enter opens a dialog to rename the port (default: its own name). M.2 shows Empty because the NVMe SSD is not a SATA device.

### PCH-FW Configuration

| Setting              | Default      | Used         | Why | Comment                        |
| -------------------- | ------------ | ------------ | :-: | ------------------------------ |
| TPM Device Selection | Discrete TPM | Discrete TPM | ✅  | Keeps Intel Platform Trust off |
| ME Operation Mode    | Normal       | Normal       |     |                                |

### Onboard Devices Configuration

| Setting                                  | Default        | Used         | Why | Comment       |
| ---------------------------------------- | -------------- | ------------ | :-: | ------------- |
| HD Audio Controller                      | Enabled        | Enabled      |     |               |
| Front Panel Type                         | HD Audio       | HD Audio     |     |               |
| SPDIF Out Type                           | SPDIF          | SPDIF        |     |               |
| Depop                                    | Enabled        | Enabled      |     |               |
| SupremeFX LED Lighting                   | Breathing Mode | **Disabled** | 🟠  |               |
| Asmedia USB 3.1 Controller               | Enabled        | Enabled      |     |               |
| Asmedia USB 3.1 Battery Charging Support | Disabled       | **Enabled**  | 🟠  |               |
| Wi-Fi Controller                         | Enabled        | Enabled      | 🟠  | Used by macOS |
| Bluetooth Controller                     | Enabled        | Enabled      | 🟠  | Used by macOS |
| Intel LAN Controller                     | Enabled        | Enabled      |     |               |
| Intel PXE Option ROM                     | Off            | Off          |     |               |

### APM Configuration

| Setting               | Default   | Used         | Why | Comment                  |
| --------------------- | --------- | ------------ | :-: | ------------------------ |
| ErP Ready             | Disabled  | Disabled     | 🟠  | Needed for Wake on LAN   |
| Restore AC Power Loss | Power Off | **Power On** | 🟠  | Starts after a power cut |
| Power On By PCI-E     | Disabled  | **Enabled**  | 🟠  | Wake on LAN              |
| Power On By RTC       | Disabled  | Disabled     |     |                          |

### Network Stack Configuration

| Setting       | Default  | Used     | Why | Comment |
| ------------- | -------- | -------- | :-: | ------- |
| Network Stack | Disabled | Disabled |     |         |

### HDD/SSD SMART Information
_Info: SMART values for the selected drive._

| Setting | Default            | Used               | Why | Comment                      |
| ------- | ------------------ | ------------------ | :-: | ---------------------------- |
| Device  | (first SATA drive) | (first SATA drive) |     | Only picks the drive to show |

### USB Configuration
_Info: USB Controllers 2 XHCIs, USB Devices (what is plugged in)._

| Setting                          | Default  | Used     | Why | Comment                          |
| -------------------------------- | -------- | -------- | :-: | -------------------------------- |
| Legacy USB Support               | Enabled  | Enabled  | ✅  | Stand-in for XHCI Hand-off       |
| USB Keyboard and Mouse Simulator | Disabled | Disabled |     |                                  |
| **Mass Storage Devices:**        |          |          |     |                                  |
| Samsung Flash Drive FIT 1100     | Auto     | Auto     |     | One row per USB drive plugged in |

#### USB Single Port Control

| Setting | Default | Used    | Why | Comment |
| ------- | ------- | ------- | :-: | ------- |
| USB3_1  | Enabled | Enabled |     |         |
| USB3_2  | Enabled | Enabled |     |         |
| USB3_5  | Enabled | Enabled |     |         |
| USB3_6  | Enabled | Enabled |     |         |
| USB3_7  | Enabled | Enabled |     |         |
| USB3_8  | Enabled | Enabled |     |         |
| USB9    | Enabled | Enabled |     |         |
| USB10   | Enabled | Enabled |     |         |
| USB11   | Enabled | Enabled |     |         |
| USB12   | Enabled | Enabled |     |         |

## Monitor
_Info: CPU Temperature, MotherBoard Temperature, CPU Fan Speed, Chassis Fan 1 Speed, Chassis Fan 2 Speed, CPU Core Voltage, CPU Graphics Voltage, 3.3V Voltage, 5V Voltage, 12V Voltage, CPU VCCIO Voltage, CPU Standby Voltage._

| Setting            | Default | Used | Why | Comment |
| ------------------ | ------- | ---- | :-: | ------- |
| Anti Surge Support | Off     | Off  |     |         |

### Q-Fan Configuration
Qfan Tuning (at the top) runs a fan calibration; it is an action, not a setting.

| Setting                   | Default  | Used     | Why | Comment |
| ------------------------- | -------- | -------- | :-: | ------- |
| CPU Q-Fan Control         | PWM Mode | PWM Mode |     |         |
| CPU Fan Speed Lower Limit | 200 RPM  | 200 RPM  |     |         |
| CPU Fan Profile           | Standard | Standard |     |         |

#### Chassis Fan(s) Configuration

| Setting                       | Default  | Used     | Why | Comment |
| ----------------------------- | -------- | -------- | :-: | ------- |
| Chassis Fan 1 Q-Fan Control   | DC Mode  | DC Mode  |     |         |
| Chassis Fan 1 Q-Fan Source    | CPU      | CPU      |     |         |
| Chassis Fan 1 Speed Low Limit | 200 RPM  | 200 RPM  |     |         |
| Chassis Fan 1 Profile         | Standard | Standard |     |         |
| Chassis Fan 2 Q-Fan Control   | DC Mode  | DC Mode  |     |         |
| Chassis Fan 2 Q-Fan Source    | CPU      | CPU      |     |         |
| Chassis Fan 2 Speed Low Limit | 200 RPM  | 200 RPM  |     |         |
| Chassis Fan 2 Profile         | Standard | Standard |     |         |

## Boot

| Setting                       | Default                                                   | Used                                                                  | Why | Comment                                                  |
| ----------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------- | :-: | -------------------------------------------------------- |
| Fast Boot                     | Enabled                                                   | **Disabled**                                                          | ✅  |                                                          |
| Next Boot after AC Power Loss | Normal Boot                                               | (hidden)                                                              |     | Shown only when Fast Boot is Enabled                     |
| **Boot Option Priorities**    |                                                           |                                                                       |     |                                                          |
| Boot Option #1                | OpenCore                                                  | OpenCore                                                              |     |                                                          |
| Boot Option #2                | UEFI OS (WD_BLACK SN850X 1000GB)                          | UEFI OS (WD_BLACK SN850X 1000GB)                                      |     |                                                          |
| Boot Option #3                | WD_BLACK SN850X 1000GB                                    | UEFI: Samsung Flash Drive FIT 1100 (USB stick, only while plugged in) |     | Legacy entries disappear with Launch CSM Disabled        |
| Boot Option #4                | UEFI: Samsung Flash Drive FIT 1100, Partition 1 (61188MB) | (none)                                                                |     |                                                          |
| Boot Option #5                | Samsung Flash Drive FIT 1100 (61188MB)                    | (none)                                                                |     |                                                          |
| Hard Drive BBS Priorities     | (submenu)                                                 | (hidden)                                                              |     | Legacy boot order, shown only when Launch CSM is Enabled |
| USB Device BBS Priorities     | (submenu)                                                 | (hidden)                                                              |     | Legacy boot order, shown only when Launch CSM is Enabled |

Boot Override lists every bootable device for a one-time boot; it is an action, not a setting.

#### Hard Drive BBS Priorities
Legacy (non-UEFI) boot order of the internal drives, shown only when Launch CSM is Enabled, so hidden with the settings used here. The page title is Boot\Boot.

| Setting        | Default                        | Used                           | Why | Comment |
| -------------- | ------------------------------ | ------------------------------ | :-: | ------- |
| Boot Option #1 | WD_BLACK SN850X 1000GB         | WD_BLACK SN850X 1000GB         |     |         |
| Boot Option #2 | SATA6G_1: WDC WD30EFRX-68EUZN0 | SATA6G_1: WDC WD30EFRX-68EUZN0 |     |         |
| Boot Option #3 | SATA6G_2: WDC WD40EFRX-68N32N0 | SATA6G_2: WDC WD40EFRX-68N32N0 |     |         |
| Boot Option #4 | SATA6G_3: WDC WD40EFRX-68N32N0 | SATA6G_3: WDC WD40EFRX-68N32N0 |     |         |
| Boot Option #5 | SATA6G_4: WDC WD40EFAX-68JH4N0 | SATA6G_4: WDC WD40EFAX-68JH4N0 |     |         |

#### USB Device BBS Priorities
Legacy (non-UEFI) boot order of USB drives, shown only when Launch CSM is Enabled, so hidden with the settings used here. The page title is Boot\Boot.

| Setting        | Default                                | Used                               | Why | Comment |
| -------------- | -------------------------------------- | ---------------------------------- | :-: | ------- |
| Boot Option #1 | Samsung Flash Drive FIT 1100 (61188MB) | (USB stick, only while plugged in) |     |         |

### Boot Configuration

| Setting                | Default    | Used              | Why | Comment |
| ---------------------- | ---------- | ----------------- | :-: | ------- |
| Boot Logo Display      | Auto       | Auto              |     |         |
| POST Delay Time        | 3 sec      | **0 sec**         | 🟠  |         |
| Boot up NumLock State  | Enabled    | Enabled           |     |         |
| Wait For 'F1' If Error | Enabled    | **Disabled**      | 🟠  |         |
| Option ROM Messages    | Force BIOS | Force BIOS        |     |         |
| Interrupt 19 Capture   | Disabled   | Disabled          |     |         |
| Setup Mode             | EZ Mode    | **Advanced Mode** | 🟠  |         |

### CSM (Compatibility Support Module)

| Setting                           | Default               | Used         | Why | Comment                            |
| --------------------------------- | --------------------- | ------------ | :-: | ---------------------------------- |
| Launch CSM                        | Enabled               | **Disabled** | ✅  |                                    |
| Boot Device Control               | UEFI and Legacy OPROM | (hidden)     |     | Hidden when Launch CSM is Disabled |
| Boot from Network Devices         | Legacy only           | (hidden)     |     | Hidden when Launch CSM is Disabled |
| Boot from Storage Devices         | Legacy only           | (hidden)     |     | Hidden when Launch CSM is Disabled |
| Boot from PCI-E Expansion Devices | Legacy only           | (hidden)     |     | Hidden when Launch CSM is Disabled |

### Secure Boot
_Info: Secure Boot state Disabled, Platform Key (PK) state Unloaded._

| Setting | Default  | Used                  | Why | Comment               |
| ------- | -------- | --------------------- | :-: | --------------------- |
| OS Type | Other OS | **Windows UEFI mode** | ✅  | Keeps Secure Boot off |

#### Key Management
Install Default Secure Boot Keys, Save all Secure Boot variables (greyed out), and PK, KEK, DB and DBX Management (all 0 keys) are actions, not settings. Leave the keys uninstalled.

## Tool
ASUS EZ Flash 3 Utility (BIOS update), Secure Erase (SSD Secure Erase) and Graphics Card Information > GPU Post (slot info) are tools, not settings.

| Setting        | Default  | Used     | Why | Comment |
| -------------- | -------- | -------- | :-: | ------- |
| Setup Animator | Disabled | Disabled |     |         |

### ASUS Overclocking Profile
_Info: Profile 1–8 status Not assigned, The last loaded profile N/A._

| Setting           | Default | Used    | Why | Comment                       |
| ----------------- | ------- | ------- | :-: | ----------------------------- |
| Load from Profile | 1       | 1       |     | Greyed out (no profile saved) |
| Profile Name      | (empty) | (empty) |     |                               |
| Save to Profile   | 1       | 1       |     |                               |

Load/Save Profile from/to USB Drive. is an action, not a setting.

### ASUS SPD Information
_Info: SPD data of the selected module (Corsair CMK16GX4M2B3000C15, 8192MB, JEDEC 2133 MHz 1.200 V, XMP #1 3000 MHz 1.350 V)._

| Setting          | Default | Used    | Why | Comment                       |
| ---------------- | ------- | ------- | :-: | ----------------------------- |
| DIMM Slot Number | DIMM_A1 | DIMM_A1 |     | Only picks the module to show |

### Graphics Card Information
_Info: GOP/VBIOS Status Select a valid GPU. GPU Post: Slot PCIEX16_1, AMD GPU, running at x16 Native._

| Setting       | Default   | Used      | Why | Comment |
| ------------- | --------- | --------- | :-: | ------- |
| Bus Interface | PCIEX16_1 | PCIEX16_1 |     |         |

## Exit

| Action                           | Used | Why | Comment                                 |
| -------------------------------- | ---- | :-: | --------------------------------------- |
| Load Optimized Defaults          | Ok   |     | First: begin with the default settings  |
| Save Changes & Reset             | Ok   |     | Last: save the settings above and reset |
| Discard Changes & Exit           |      |     |                                         |
| Launch EFI Shell from USB drives |      |     |                                         |
