# SPIN PWM Test Software Documentation

## 1. Objective

This software package implements a hardware validation framework for PWM features on an OwnTech SPIN-based system. The objective is to configure a SPIN board under test, route its PWM outputs through a multiplexer board, measure the resulting electrical signals with a Rigol oscilloscope, and decide automatically whether each PWM feature passes or fails.

The complete framework has three main parts:

| Folder | Role | Main responsibility |
| --- | --- | --- |
| `Core-CUT` | CUT firmware | Runs on the Card Under Test. It exposes a ThingSet control interface and generates PWM signals on selected SPIN output pins. |
| `Core-MUX` | MUX firmware | Runs on the multiplexer SPIN card. It exposes a ThingSet routing interface and connects a selected CUT pin to one oscilloscope input path. |
| `SPOC_Test_Software` | Host test software | Runs on the laptop. It launches test scenarios, controls the CUT and MUX through serial ThingSet commands, controls the oscilloscope through VISA/SCPI, and reports PASS/FAIL results. |

The framework validates the PWM behavior end to end. The laptop does not simulate PWM. It commands the real CUT firmware, the CUT generates an electrical waveform, the MUX routes that waveform, and the oscilloscope measures it.

![Functional phases of the PWM validation workflow](images/functional_phases.png)

```text
Laptop test runner
    |
    | USB serial / ThingSet
    v
Core-CUT firmware
    |
    | physical PWM output
    v
Core-MUX firmware and external multiplexers
    |
    | routed measurement signal
    v
Rigol oscilloscope
    |
    | VISA / SCPI measurements
    v
Laptop PASS/FAIL decision
```

## 2. Software Architecture

### 2.1 Global Architecture

The project is split into embedded firmware and host-side automation.

![Software architecture of the CUT, MUX, host test software, and oscilloscope](images/Software_Architecture.png)

```mermaid
flowchart LR
    subgraph Host["Laptop / Test Host"]
        PIO["PlatformIO bench"]
        Runner["bench/runners/common.py"]
        Scripts["Test scripts"]
        CutLib["CutPwmController"]
        MuxLib["MuxController"]
        ScopeLib["Oscilloscope"]
        TS["ThingSetShell"]
    end

    subgraph CUT["Core-CUT"]
        CutMain["src/main.cpp"]
        CutControl["cut_pwm_control.h"]
        CutObjects["spin_data_objects.h"]
        SpinPWM["SpinAPI / HRTIM PWM HAL"]
    end

    subgraph MUX["Core-MUX"]
        MuxMain["src/main.cpp"]
        MuxControl["mux_control.h"]
        MuxObjects["spin_data_objects.h"]
        SpinGPIO["SpinAPI GPIO HAL"]
    end

    Scope["Rigol oscilloscope"]

    PIO --> Runner --> Scripts
    Scripts --> CutLib --> TS
    Scripts --> MuxLib --> TS
    Scripts --> ScopeLib
    TS --> CutObjects
    TS --> MuxObjects
    CutObjects --> CutControl --> CutMain --> SpinPWM
    MuxObjects --> MuxControl --> MuxMain --> SpinGPIO
    SpinPWM --> SpinGPIO --> Scope
    ScopeLib --> Scope
    Scope --> Scripts
```

### 2.2 Firmware Architecture: `Core-CUT`

`Core-CUT` is the firmware running on the SPIN board under test. Its job is to expose a compact ThingSet API and apply the requested PWM configuration to the SPIN PWM API.

Important files:

| File | Purpose |
| --- | --- |
| `Core-CUT/src/main.cpp` | Firmware entry point. Starts a background task, stores global PWM state, applies PWM configuration, and starts/stops outputs. |
| `Core-CUT/src/cut_pwm_control.h` | Shared declaration header for the CUT PWM state variables and `cut_pwm_apply()`. |
| `Core-CUT/src/spin_data_objects.h` | ThingSet data model. Exposes `/Cut/PwmOut` |
| `Core-CUT/platformio.ini` | PlatformIO build/upload configuration for the CUT board. |
| `Core-CUT/src/app.conf` | Zephyr/ThingSet shell configuration used by the firmware. |
| `Core-CUT/zephyr/modules/*` | OwnTech/Zephyr modules used by the application, including PWM/HRTIM, GPIO, communication, task, ADC, DAC, shield, and safety APIs. |

Execution flow:

1. The laptop writes ThingSet values under `/Cut/PwmOut`.
2. `spin_data_objects.h` stores those values in the global state declared by `cut_pwm_control.h`.
3. When `/Cut/PwmOut/xApply` is written, the callback calls `cut_pwm_apply()`.
4. `cut_pwm_apply()` deinitializes any previous PWM state, initializes fixed or variable frequency mode, configures enabled units A through F, applies duty cycle, phase, dead-time, modulation, and switch convention, then starts selected outputs if `/Cut/PwmOut/wEnable` is true.
5. The physical SPIN PWM outputs are generated through the OwnTech `SpinAPI` and HRTIM layer.

The CUT exposes these main ThingSet groups:

| ThingSet group | Main objects | Purpose |
| --- | --- | --- |
| `/Cut/PwmOut` | `wFreq_Hz`, `wMinFreq_Hz`, `wMod`, `wEnable`, `xApply` | Global PWM configuration and apply trigger. |
| `/Cut/PwmOut` | `wA1`, `wA2`, `wB1`, `wC1`, `wC2`, `wD1`, `wD2`, `wE1`, `wE2`, `wF1`, `wF2` | Enable flags for PWM timing-unit outputs. |
| `/Cut/PwmOut` | `wADuty` to `wFDuty` | Per-unit duty-cycle commands. |
| `/Cut/PwmOut` | `wAPhase_deg` to `wFPhase_deg` | Per-unit phase-shift commands. |
| `/Cut/PwmOut` | `wADeadRise` to `wFDeadRise`, `wADeadFall` to `wFDeadFall` | Per-unit dead-time configuration in ns. |
| `/Cut/PwmOut` | `wAMod` to `wFMod` | Per-unit modulation mode. `0` is left-aligned, `16` is up-down. |
| `/Cut/PwmOut` | `wASwitchConv` to `wFSwitchConv` | Per-unit switch convention. `0` is PWMx1, `1` is PWMx2. |
| `/Cut/PwmOut` | `rStatus`, `rAPeriod` to `rFPeriod` | Readback status and timer periods. |
| `/Spin/Pwm` | `wTU`, `wAction`, `wBurstCmp`, `wBurstPer`, `xExec` | Reduced burst-mode action interface used by burst tests. |

Supported PWM pins in the host-side mapping:

| CUT pin | PWM unit/output | Timing unit |
| --- | --- | --- |
| `PA8` | PWM A output 1 | 0 |
| `PA9` | PWM A output 2 | 0 |
| `PA10` | PWM B output 1 | 1 |
| `PB12` | PWM C output 1 | 2 |
| `PB13` | PWM C output 2 | 2 |
| `PB14` | PWM D output 1 | 3 |
| `PB15` | PWM D output 2 | 3 |
| `PC8` | PWM E output 1 | 4 |
| `PC9` | PWM E output 2 | 4 |
| `PC6` | PWM F output 1 | 5 |
| `PC7` | PWM F output 2 | 5 |

### 2.3 Firmware Architecture: `Core-MUX`

`Core-MUX` is the firmware running on a second SPIN card. Its job is to drive external multiplexer select and enable pins so one CUT signal can be routed to a selected oscilloscope channel.

Important files:

| File | Purpose |
| --- | --- |
| `Core-MUX/src/main.cpp` | Hardware routing implementation. Defines GPIO mapping, configures pins, stores route state, and applies routes. |
| `Core-MUX/src/mux_control.h` | Shared route-state contract between the hardware layer and ThingSet layer. |
| `Core-MUX/src/spin_data_objects.h` | ThingSet data model for `/Mux/Mux1..Mux3/Ch1..Ch4`. |
| `Core-MUX/platformio.ini` | PlatformIO build/upload configuration for the MUX board. |
| `Core-MUX/src/app.conf` | Zephyr/ThingSet shell configuration used by the firmware. |
| `Core-MUX/MUX_FILES_OVERVIEW.md` | Existing detailed explanation of the MUX source-file split. |

Each oscilloscope routing group `Ch1` to `Ch4` has its own select pins and three enable pins:

| Routing group | Select pins | Enable pins |
| --- | --- | --- |
| `Ch1` | `PA0`, `PA1`, `PA2`, `PA3` | `PC0`, `PC1`, `PC2` |
| `Ch2` | `PA4`, `PA5`, `PA6`, `PA7` | `PC3`, `PC4`, `PC5` |
| `Ch3` | `PB0`, `PB1`, `PB2`, `PB3` | `PC6`, `PC7`, `PC8` |
| `Ch4` | `PB4`, `PB5`, `PB6`, `PB7` | `PC9`, `PC10`, `PC11` |

Execution flow:

1. The laptop writes `/Mux/MuxX/ChY/wChannel` and `/Mux/MuxX/ChY/wEnable`.
2. The laptop writes `/Mux/MuxX/ChY/xApply`.
3. `spin_data_objects.h` updates the corresponding `mux_routes[mux_index][channel_index]` entry.
4. It calls `mux_apply(mux_index, channel_index)`.
5. `main.cpp` masks the input channel to 4 bits, disables all mux outputs for the selected routing group, sets `S0..S3`, and enables the selected mux output.

The host-side routing map used by the tests includes:

| CUT pin range | MUX | Input index examples |
| --- | --- | --- |
| `PA0..PA15` subset | `mux1` | `PA8 -> 8`, `PA9 -> 9`, `PA10 -> 10` |
| `PB0..PB15` | `mux2` | `PB12 -> 12`, `PB13 -> 13`, `PB14 -> 14`, `PB15 -> 15` |
| `PC0..PC13`, `PD2` | `mux3` | `PC6 -> 6`, `PC7 -> 7`, `PC8 -> 8`, `PC9 -> 9` |

### 2.4 Host Software Architecture: `SPOC_Test_Software`

`SPOC_Test_Software` contains the Python test framework and the PlatformIO native bench integration.

Important files and folders:

| Path | Purpose |
| --- | --- |
| `SPOC_Test_Software/requirements.txt` | Python dependencies: `platformio`, `pyserial`, `pyvisa`, `pyvisa-py`. |
| `SPOC_Test_Software/.env.example` | Example bench environment variables. |
| `SPOC_Test_Software/PWM/Test_SPIN_API/lib/` | Reusable Python libraries for CUT, MUX, ThingSet, and oscilloscope control. |
| `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/` | Directly executable PWM validation scripts. |
| `SPOC_Test_Software/PWM/bench/platformio.ini` | Native PlatformIO test environment. |
| `SPOC_Test_Software/PWM/bench/test/pwm/*/bench_config.json` | Mapping between bench environment variables and direct Python script arguments. |

Host execution flow:

![Host, CUT, MUX, and oscilloscope sequence diagram](images/sequence_diagram.png)

1. The user starts either a direct Python script or a PlatformIO bench command.
2. For bench execution, PlatformIO loads `test_custom_runner.py`.
3. `test_custom_runner.py` calls `run_script_suite()` from `bench/runners/common.py`.
4. `common.py` reads the suite `bench_config.json`, resolves the Python interpreter, installs missing Python dependencies if possible, converts environment variables into command-line arguments, and launches the real script.
5. The script connects to the CUT serial port, MUX serial port, and Rigol oscilloscope.
6. The script configures CUT PWM, routes the signal through MUX, configures the oscilloscope, performs measurements, prints detailed results, and exits with code `0` for PASS or `1` for FAIL. Argument/configuration errors exit with code `2`.
7. PlatformIO records the custom test as PASSED, FAILED, or ERRORED.

The same host-side relationships can also be viewed at the controller level:

![PWM test script interaction with controllers, boards, and oscilloscope](images/PWM.drawio.png)

## 3. Class Roles

The test scripts use four shared Python classes so that hardware communication stays centralized.

### 3.1 `CutPwmController`

File: `SPOC_Test_Software/PWM/Test_SPIN_API/lib/cut_pwm.py`

Controls PWM generation on the CUT SPIN. It maps real pin names such as `PA8` to PWM units and outputs through `PWM_SOURCES`, then writes the required `/Cut/PwmOut/...` ThingSet objects.

- `connect()` opens the serial connection and enters ThingSet mode.
- `set_pwm(pin, freq_hz, duty, ...)` configures one PWM output.
- `set_pwm_pair(pin_a, pin_b, freq_hz, duty, ...)` configures two PWM outputs for two-channel tests.
- `disable(...)` and `disable_pair(...)` stop outputs during cleanup.
- `read_state()` reads diagnostic state from the firmware.

Important ThingSet objects include:

- `/Cut/PwmOut/wFreq_Hz`
- `/Cut/PwmOut/wMinFreq_Hz`
- `/Cut/PwmOut/wMod`
- `/Cut/PwmOut/wA1` to `/Cut/PwmOut/wF2`
- `/Cut/PwmOut/wADuty` to `/Cut/PwmOut/wFDuty`
- `/Cut/PwmOut/wAPhase_deg` to `/Cut/PwmOut/wFPhase_deg`
- `/Cut/PwmOut/wADeadRise` to `/Cut/PwmOut/wFDeadRise`
- `/Cut/PwmOut/wADeadFall` to `/Cut/PwmOut/wFDeadFall`
- `/Cut/PwmOut/wAMod` to `/Cut/PwmOut/wFMod`
- `/Cut/PwmOut/wASwitchConv` to `/Cut/PwmOut/wFSwitchConv`
- `/Cut/PwmOut/wEnable`
- `/Cut/PwmOut/xApply`

Example: `set_pwm("PA8", 1000, 0.50)` maps `PA8` to PWM unit `A`, output `1`, then applies the firmware configuration.

### 3.2 `MuxController`

File: `SPOC_Test_Software/PWM/Test_SPIN_API/lib/mux_controller.py`

Routes a CUT signal to a selected oscilloscope channel. It maps pins to MUX number and input index through `PIN_TO_ROUTE`.

- `connect()` opens the serial connection and enters ThingSet mode.
- `route(channel, cut_pin)` routes one CUT pin to one scope channel.
- `route_pair(channel_a, cut_pin_a, channel_b, cut_pin_b)` routes two CUT pins for two-channel measurements.
- `route_fast(channel, cut_pin, previous_channel, previous_cut_pin)` switches routes efficiently during repeated measurements.
- `disable_all()` and `disable_route(channel, cut_pin)` clear routes.
- `read_route(channel, cut_pin)` reads diagnostic route state.

Important ThingSet objects include:

- `/Mux/MuxX/ChY/wChannel`
- `/Mux/MuxX/ChY/wEnable`
- `/Mux/MuxX/ChY/xApply`
- `/Mux/MuxX/ChY/rChannel`
- `/Mux/MuxX/ChY/rEnable`

Example: `route("ch1", "PA8")` maps `PA8` to `mux1 / I8` and enables the matching `CH1` route.

### 3.3 `Oscilloscope` and `OscilloscopeClient`

File: `SPOC_Test_Software/PWM/Test_SPIN_API/lib/oscilloscope.py`

Control the Rigol oscilloscope through VISA/SCPI.

- `OscilloscopeClient` manages the connected VISA session and sends raw SCPI commands.
- `Oscilloscope` discovers the instrument, configures channels, and exposes measurement helpers.

Main methods used by the PWM tests:

- `connect()` opens the oscilloscope connection.
- `configure_calibrated_channel(...)` applies probe ratio `9.8`, scale `1 V/div`, and related channel settings.
- `set_timebase(...)` configures the horizontal scale.
- `configure_edge_trigger(...)` configures edge triggering.
- `run()` starts acquisition.
- `read_frequency()`, `read_duty_cycle()`, `read_rise_time()`, `read_fall_time()`, `read_delay()`, and `read_negative_width_max()` collect PWM measurements.

### 3.4 `ThingSetShell`

File: `SPOC_Test_Software/PWM/Test_SPIN_API/lib/thingset.py`

Provides the shared serial ThingSet layer used by `CutPwmController` and `MuxController`. Test scripts normally do not call it directly.

- `enter_thingset()` prepares the serial shell for ThingSet commands.
- `get_value(path)` reads a ThingSet object.
- `set_value(path, value)` writes a ThingSet object.
- `exec_node(path)` executes an action node.

## 4. Implemented Tests

### 4.1 Test List

The project currently implements nine PWM test suites: duty cycle, frequency, rise/fall time, dead time, phase shift, burst mode, modulation modes, switch convention, and resolution.

Example:

PWM duty cycle uses the direct script `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_duty_cycle.py` and can be selected from the bench runner with the filter `pwm/test_duty_cycle`.

### 4.2 Common Test Behavior

The common execution flow is already described in section 2.4, and the controller responsibilities are described in section 3. The shared defaults used by most PWM tests are:

- Scope channels: `ch1`, `ch2`, `ch3`, and `ch4`.
- Probe ratio: `9.8`.
- Vertical scale: `1.0 V/div`.
- All-pin test set:

```text
PA8, PA9, PA10, PB12, PB13, PB14, PB15, PC6, PC7, PC8, PC9
```

### 4.3 PWM Duty Cycle Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_duty_cycle.py`

This test checks whether the PWM output keeps the duty cycle requested by the host script. The CUT is configured with one or more duty values, the MUX routes the selected pin to the oscilloscope, and the Rigol measures positive duty cycle on the selected channel.

The measured duty cycle must match the expected value within the configured tolerance. For complementary outputs, the expected measurement is inverted, so a command of `30%` can be expected as `70%` on the complementary pin. The test fails if the scope returns an invalid measurement, the duty error is too large, or the hardware connection/configuration fails.

### 4.4 PWM Frequency Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_frequency.py`

This test checks whether the CUT generates the requested PWM carrier frequency. The script applies one or more frequency commands while keeping a fixed duty cycle, then reads the real signal frequency from the oscilloscope.

Each measured frequency is compared with the commanded value using a percentage tolerance. This confirms the end-to-end behavior of the CUT frequency configuration, physical output, MUX route, and scope measurement path.

### 4.5 PWM Rise/Fall Time Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_rise_fall.py`

This test checks the electrical transition speed of the PWM output. After generating a PWM waveform, the oscilloscope measures rise time with `RTIMe` and fall time with `FTIMe`.

Both values must stay below the configured limits. Direct scripts default to `500 ns`; bench defaults are stricter at `200 ns`. The test is useful for detecting slow edges, incorrect routing, weak drive behavior, or unsuitable measurement scaling.

### 4.6 PWM Dead-Time Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_dead_time.py`

This test checks the delay inserted between complementary PWM outputs. The script configures a complementary pair, routes both pins to two oscilloscope channels, and measures the delay between opposite switching edges using Rigol `RFDelay` and `FRDelay`.

The measured delay magnitudes must match the configured rise and fall dead times within tolerance. This verifies that complementary outputs are not switching at the same instant and that the firmware dead-time settings are applied correctly.

Complementary pairs:

```text
PA8/PA9, PB12/PB13, PB14/PB15, PC8/PC9, PC6/PC7
```

### 4.7 PWM Phase-Shift Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_phase_shift.py`

This test checks phase offset between two main PWM outputs. The script configures two outputs with the same carrier frequency, applies a target phase shift, routes both signals to the oscilloscope, and measures the timing delay between them.

The measured delay is converted to degrees using the PWM period and compared with `--phase-deg`. The test passes only when the measured phase stays within `--phase-tol-deg`.

Main PWM phase pairs:

```text
PA8/PB12, PA8/PB14, PA8/PC8, PA8/PC6,
PB12/PB14, PB12/PC8, PB12/PC6,
PB14/PC8, PB14/PC6,
PC8/PC6
```

### 4.8 PWM Burst-Mode Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_burst_mode.py`

This test checks the reduced burst-mode interface exposed under `/Spin/Pwm`. It first verifies the normal carrier PWM frequency and duty cycle, then applies burst parameters such as off cycles and total burst cycles.

After burst mode is active, the oscilloscope measures burst timing using carrier measurements and negative-width statistics. The measured burst period and active/off timing must agree with the configured cycle counts. Bench uses a looser burst-period tolerance than the direct script because burst timing is more sensitive to measurement stability.

### 4.9 PWM Modulation-Modes Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_modulation_modes.py`

This test checks that the CUT can generate PWM in the supported modulation modes. It runs the waveform in left-aligned mode and up-down mode, using CUT command values `0` and `16`.

For each mode, the oscilloscope verifies that frequency and duty cycle remain within tolerance. This confirms that changing the modulation mode does not break the basic timing behavior of the PWM output.

### 4.10 PWM Switch-Convention Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_switch_convention.py`

This test checks PWMx1/PWMx2 switch convention behavior on two-output PWM units. The script selects a PWM unit, applies the requested switch convention, and measures duty cycle on both physical outputs.

The expected duty depends on the convention and output pin. The test verifies that each output follows the selected convention, including inverted/complementary behavior where applicable.

Supported units:

```text
A: PA8/PA9
C: PB12/PB13
D: PB14/PB15
E: PC8/PC9
F: PC6/PC7
```

### 4.11 PWM Resolution Test

Script: `SPOC_Test_Software/PWM/Test_SPIN_API/scripts/test_pwm_resolution.py`

This test checks the PWM timer resolution selected during variable-frequency initialization. The script chooses a minimum frequency, infers the expected prescaler and resolution, then verifies that the generated frequency is correct on the oscilloscope.

If firmware resolution readback is available, the script also compares that value with the expected resolution in picoseconds. The bench README notes that only one `initVariableFrequency` minimum-frequency value should be checked per CUT initialization, because the minimum frequency selects the prescaler at initialization.

Resolution prescaler table used by the script:

| Minimum frequency threshold | Prescaler | Expected resolution |
| --- | --- | --- |
| `83000` | `0` | `184 ps` |
| `41500` | `1` | `368 ps` |
| `20800` | `2` | `735 ps` |
| `10400` | `3` | `1470 ps` |
| `5200` | `4` | `2940 ps` |
| `2600` | `5` | `5880 ps` |
| `1300` | `6` | `11760 ps` |
| `650` | `7` | `23530 ps` |

Direct-script default frequency is `6000 Hz`. Bench default frequency is `57000 Hz`.

## 5. How to Use the Test Software

### 5.1 Prerequisites

Hardware:

| Item | Requirement |
| --- | --- |
| CUT board | SPIN board flashed with `Core-CUT` firmware. |
| MUX board | SPIN board flashed with `Core-MUX` firmware. |
| Oscilloscope | Rigol oscilloscope accessible from the laptop through VISA. |
| USB connections | Separate serial ports for CUT and MUX. |

Software:

| Tool | Purpose |
| --- | --- |
| Python 3 | Runs host test scripts. |
| PlatformIO | Builds/uploads firmware and runs bench tests. |
| PySerial | Serial communication with CUT and MUX. |
| PyVISA and PyVISA-Py | VISA/SCPI communication with the Rigol oscilloscope. |

Install host dependencies:

```powershell
cd ".\SPOC_Test_Software"
python -m pip install -r requirements.txt
```

### 5.2 Build and Flash Firmware

Build and upload CUT:

```powershell
cd ".\Core-CUT"
pio run
pio run -t upload
```

Build and upload MUX:

```powershell
cd ".\Core-MUX"
pio run
pio run -t upload
```

Notes:

| Item | Detail |
| --- | --- |
| Default environment | Both firmware projects use `default_envs = USB`. |
| Board | `spin`, `board_version = 1_2_0`. |
| CUT board ID | `Core-CUT/platformio.ini` currently sets `board_id = 5843500300470041`. |
| MUX board ID | `Core-MUX/platformio.ini` leaves `board_id` commented. Configure it if multiple boards are connected. |
| Serial speed | `115200`. |

After flashing, wait for USB serial ports to reappear:

```powershell
Start-Sleep -Seconds 5
pio device list
```

If ports do not reappear, press the board reset button or unplug/replug USB, then run `pio device list` again.

### 5.3 Configure Ports and Environment

The default bench ports are:

```text
CUT: COM22
MUX: COM20
```

Override them in PowerShell:

```powershell
$env:BENCH_CUT_PORT = "COM22"
$env:BENCH_MUX_PORT = "COM20"
```

Optional: choose a specific Python interpreter for bench execution:

```powershell
$env:BENCH_PYTHON = "python"
```

The example environment file is:

```text
SPOC_Test_Software/.env.example
```

PowerShell does not automatically load `.env` files. Copy needed values into the shell session manually, or use your preferred environment loader.

### 5.4 Run Tests Through PlatformIO Bench

Run bench commands from:

```powershell
cd ".\SPOC_Test_Software\PWM\bench"
```

Available commands:

```powershell
pio test -e bench -f pwm/test_duty_cycle
pio test -e bench -f pwm/test_frequency
pio test -e bench -f pwm/test_rise_fall
pio test -e bench -f pwm/test_dead_time
pio test -e bench -f pwm/test_phase_shift
pio test -e bench -f pwm/test_burst_mode
pio test -e bench -f pwm/test_modulation_modes
pio test -e bench -f pwm/test_switch_convention
pio test -e bench -f pwm/test_resolution
```

If PowerShell does not recognize the `pio` command, run PlatformIO through Python instead:

```powershell
py -m platformio test -e bench -f pwm/test_frequency
```

### 5.5 Run Direct Python Scripts

Run direct scripts from:

```powershell
cd ".\SPOC_Test_Software\PWM\Test_SPIN_API"
```

Example:

```powershell
python .\scripts\test_pwm_duty_cycle.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch1 --freq 1000 --duty-values 0.20 0.70
```

Each script supports `--help` for its full argument list.

### 5.6 Select One Pin, All Pins, or Pair Matrices

Most scripts can run either one target or a built-in matrix:

- Single-pin tests: `--cut-pin PA8` or `--all-pwm-pins true`.
- Dead time: `--cut-pin-a PA8 --cut-pin-b PA9` or `--all-complementary-pairs true`.
- Phase shift: `--cut-pin-a PA8 --cut-pin-b PB12` or `--all-main-pairs true`.
- Switch convention: `--unit A` or `--all-pwm-units true`.

### 5.7 Typical Workflow

1. Connect CUT, MUX, and Rigol oscilloscope to the laptop.
2. Build and upload `Core-CUT`.
3. Build and upload `Core-MUX`.
4. Wait for serial ports to reappear.
5. Run `pio device list` and note CUT/MUX COM ports.
6. Set `BENCH_CUT_PORT` and `BENCH_MUX_PORT`.
7. Start with one simple direct script, for example frequency on `PA8`.
8. If the simple check passes, run the corresponding bench suite.
9. Run broader all-pin or all-pair suites.
10. Keep the console output for validation reporting.

## 6. Command Summary

All paths below are relative to the project root folder, not to one specific laptop path.

### 6.1 Setup Commands

Install host dependencies:

```powershell
cd ".\SPOC_Test_Software"
python -m pip install -r requirements.txt
```

List connected serial devices:

```powershell
pio device list
```

Set bench serial ports:

```powershell
$env:BENCH_CUT_PORT = "COM22"
$env:BENCH_MUX_PORT = "COM20"
```

Optional Python selection for bench:

```powershell
$env:BENCH_PYTHON = "python"
```

### 6.2 Firmware Commands

Build and upload CUT firmware:

```powershell
cd ".\Core-CUT"
pio run
pio run -t upload
```

Build and upload MUX firmware:

```powershell
cd ".\Core-MUX"
pio run
pio run -t upload
```

The same upload can be launched from VS Code with the PlatformIO extension by opening `Core-CUT` or `Core-MUX`, selecting the `USB` environment, and clicking `Upload`. VS Code runs the equivalent command:

```powershell
platformio.exe run --target upload
```

During USB upload, one SPIN board can appear as two COM ports. In the upload log, PlatformIO may detect the same board ID on two ports, for example:

- `COM22`: normal firmware port used for ThingSet communication and test read/write commands.
- `COM21`: bootloader/upload-related port used while flashing the firmware.

PlatformIO selects the board using the configured `board_id`, forces a reset on the upload/bootloader port, uploads `firmware.mcuboot.bin`, then resets the board again.

If the first upload attempt says `No valid USB port found`, reconnect or reset the board and try `Upload` again. After a successful upload, run `pio device list` to identify the application COM port to use in `BENCH_CUT_PORT`, `BENCH_MUX_PORT`, or direct script arguments.

### 6.3 PlatformIO Bench Commands

Run bench commands from:

```powershell
cd ".\SPOC_Test_Software\PWM\bench"
```

Available bench suites:

```powershell
pio test -e bench -f pwm/test_duty_cycle
pio test -e bench -f pwm/test_frequency
pio test -e bench -f pwm/test_rise_fall
pio test -e bench -f pwm/test_dead_time
pio test -e bench -f pwm/test_phase_shift
pio test -e bench -f pwm/test_burst_mode
pio test -e bench -f pwm/test_modulation_modes
pio test -e bench -f pwm/test_switch_convention
pio test -e bench -f pwm/test_resolution
```

Fallback if `pio` is not recognized:

```powershell
py -m platformio test -e bench -f pwm/test_frequency
```

### 6.4 Direct Python Commands

Run direct scripts from:

```powershell
cd ".\SPOC_Test_Software\PWM\Test_SPIN_API"
```

Duty cycle:

```powershell
python .\scripts\test_pwm_duty_cycle.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch1 --freq 1000 --duty-values 0.20 0.70
```

Frequency:

```powershell
python .\scripts\test_pwm_frequency.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch1 --freq-values 1000 5000 10000 --duty 0.50
```

Rise/fall:

```powershell
python .\scripts\test_pwm_rise_fall.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch1 --freq 1000 --duty 0.50 --rise-max-ns 200 --fall-max-ns 200
```

Dead time:

```powershell
python .\scripts\test_pwm_dead_time.py --cut-port COM22 --mux-port COM20 --cut-pin-a PA8 --cut-pin-b PA9 --channel-a ch1 --channel-b ch2 --freq 1000 --duty 0.50 --dead-time-pct 1.0
```

Phase shift:

```powershell
python .\scripts\test_pwm_phase_shift.py --cut-port COM22 --mux-port COM20 --cut-pin-a PA8 --cut-pin-b PB12 --channel-a ch1 --channel-b ch2 --freq 1000 --duty 0.50 --phase-deg 45
```

Burst mode:

```powershell
python .\scripts\test_pwm_burst_mode.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch2 --freq 1000 --duty 0.50 --burst-off-cycles 7 --burst-total-cycles 10
```

Modulation modes:

```powershell
python .\scripts\test_pwm_modulation_modes.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch2 --freq 1000 --duty 0.50
```

Switch convention:

```powershell
python .\scripts\test_pwm_switch_convention.py --cut-port COM22 --mux-port COM20 --unit A --channel ch1 --freq 1000 --duty 0.30 --convention PWMx1
```

Resolution:

```powershell
python .\scripts\test_pwm_resolution.py --cut-port COM22 --mux-port COM20 --cut-pin PA8 --channel ch1 --min-freq 57000 --freq-values 57000 --duty 0.50
```
