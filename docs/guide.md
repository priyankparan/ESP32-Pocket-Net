# PocketNet --- Complete Project Guide

> **Project:** PocketNet\
> **Type:** Portable network and electronics diagnostics tool\
> **Primary hardware:** ESP32-S3 development board\
> **Primary firmware language:** C/C++\
> **Optional desktop companion:** Python\
> **PCB design:** KiCad\
> **Target initial budget:** ₹3,000--₹5,000\
> **Repository:** `PocketNet`

------------------------------------------------------------------------

## 1. Project overview

PocketNet is a small, USB-powered, ESP32-S3-based tool for basic network
discovery and embedded-electronics diagnostics.

It is intended to be a practical engineering instrument and an
educational open-source project. It is **not** intended to replicate
Flipper Zero or become a general-purpose radio exploitation device.

### Main goals

1.  Discover nearby Wi-Fi access points and display their basic
    properties.
2.  Discover nearby Bluetooth Low Energy (BLE) advertisements.
3.  Run basic network checks, such as DNS lookups and ping tests where
    supported.
4.  Provide a UART serial terminal for communicating with development
    boards.
5.  Scan an I²C bus for connected devices.
6.  Provide basic GPIO input/output testing.
7.  Present results on a small display with physical navigation
    controls.
8.  Document the hardware, firmware, tests, and build process so others
    can reproduce it.

### Non-goals for the first version

Do not add these to the initial build:

-   NFC or 125 kHz RFID
-   Sub-GHz radio
-   iButton
-   Advanced packet capture or Wi-Fi monitor-mode analysis
-   Full Linux computer inside the device
-   Battery-powered operation before the USB-powered prototype is stable
-   Custom PCB before the breadboard/prototype wiring is tested

These can be considered as separate future expansions. They should not
delay the first working PocketNet.

------------------------------------------------------------------------

## 2. What PocketNet will do

  -----------------------------------------------------------------------
  Feature                 Description             Initial implementation
  ----------------------- ----------------------- -----------------------
  Wi-Fi scanner           Lists nearby access     ESP32-S3 Wi-Fi scan API
                          points, SSID, BSSID,    
                          channel, RSSI and       
                          advertised security     
                          mode                    

  BLE scanner             Lists BLE               ESP32-S3 BLE scan
                          advertisements and      
                          signal strength         

  Ping test               Tests reachability and  ESP-IDF/lwIP ping
                          reports response        support
                          time/loss where         
                          supported               

  DNS lookup              Resolves a hostname and ESP-IDF/lwIP DNS
                          reports the result/time resolver

  UART terminal           Sends and receives      UART driver and
                          serial data through a   suitable level-safe
                          UART port               connector

  I²C scanner             Checks addresses on a   I²C master driver
                          selected I²C bus        

  GPIO tester             Reads an input and      GPIO driver,
                          controls a safe output  current-limiting and
                                                  protection

  Display/UI              Shows menus, scan       Display driver and UI
                          results and test output module

  USB serial link         Connects the device to  USB CDC or USB-to-UART,
                          a computer for          depending on board
                          logs/configuration      
  -----------------------------------------------------------------------

**Important limitations:** Wi-Fi and BLE scanning are passive discovery
functions. Ping and DNS require a usable network connection, such as
joining a network you own or are authorized to test. ESP32-S3
capabilities depend on the exact development board and its firmware/SDK
configuration. A GPIO is not a voltage/current meter, and ESP32 pins are
not 5 V tolerant.

------------------------------------------------------------------------

## 3. System architecture

PocketNet has two parts:

### A. Device firmware

Runs on the ESP32-S3 and controls:

-   Wi-Fi and BLE scanning
-   Network diagnostic requests
-   UART, I²C and GPIO functions
-   Display and buttons
-   USB/serial communication

### B. Optional desktop companion

A Python application can be developed later. It may:

-   Connect to PocketNet over USB serial
-   Display scan and diagnostic results
-   Save logs
-   Export reports
-   Help with firmware development and debugging

The desktop application is optional. The first working milestone is the
ESP32-S3 communicating with the computer over USB serial.

### Data flow

``` text
              PocketNet device
┌────────────────────────────────────────────┐
│                  ESP32-S3                  │
│                                            │
│  Wi-Fi   BLE   Network tests   Hardware I/O│
│    │      │         │              │       │
│    └──────┴─────────┴──────────────┘       │
│                    │                       │
│             Application logic              │
│                    │                       │
│             Display and buttons            │
└────────────────────┬───────────────────────┘
                     │ USB serial
                     │
              Arch Linux laptop
                     │
             Optional Python app
             logs / charts / reports
```

------------------------------------------------------------------------

## 4. Hardware plan

### Recommended first prototype

Start with the fewest parts possible:

  ---------------------------------------------------------------------------
  Part                     Purpose                         Planning allowance
  ------------------------ --------------------- ----------------------------
  ESP32-S3 development     Main controller                       ₹500--₹1,000
  board                                          

  Small OLED display, if   User interface                          ₹250--₹450
  not integrated                                 

  Push buttons             Menu navigation                          ₹50--₹150

  Breadboard and jumper    Prototyping                             ₹150--₹300
  wires                                          

  USB cable                Power and serial                        ₹100--₹250
                           connection            

  Resistors and basic      Safe GPIO experiments                   ₹100--₹250
  protection parts                               

  Optional enclosure       Physical protection                     ₹300--₹600

  Miscellaneous/shipping   Unplanned items                         ₹300--₹700
  allowance                                      
  ---------------------------------------------------------------------------

Prices are estimates for budgeting, not live quotations. Check the exact
board pinout, USB capabilities, display voltage, and stock before
ordering.

### Board selection checklist

Before buying an ESP32-S3 board, confirm:

-   It is genuinely based on ESP32-S3.
-   It has a usable USB programming/serial connection.
-   It exposes enough GPIO pins for the planned peripherals.
-   Its display is either integrated or compatible with the chosen
    interface.
-   The board has adequate documentation and a supported
    PlatformIO/ESP-IDF target.
-   The board's regulator and USB power arrangement are documented.

An integrated-display ESP32-S3 board can reduce wiring, but verify the
display driver and pin assignments before purchase.

### Later optional hardware

Only add these after the basic device works:

-   IR LED and receiver module
-   External voltage/current measurement module (for example, an
    appropriately wired current/voltage sensor)
-   Logic-analyzer hardware
-   Battery and charging/power-management circuit
-   Custom PCB

Do not connect unknown voltages directly to ESP32 pins. Use suitable
level shifting, protection, and a common ground where appropriate. Never
connect 5 V logic directly to a 3.3 V-only ESP32 GPIO.

------------------------------------------------------------------------

## 5. Software and development tools

### On Arch Linux

Install the basic tools:

``` bash
sudo pacman -S --needed git github-cli python python-pip python-virtualenv
```

Useful optional tools:

``` bash
sudo pacman -S --needed kicad
```

Install PlatformIO Core in its own virtual environment:

``` bash
python -m venv ~/.venvs/platformio
source ~/.venvs/platformio/bin/activate
python -m pip install --upgrade pip
python -m pip install platformio
pio --version
```

Activate the environment whenever using the `pio` command:

``` bash
source ~/.venvs/platformio/bin/activate
```

Alternatively, use the PlatformIO extension in a supported editor. Do
not mix project dependencies with system Python packages.

### Tools used by the project

  Tool                        Use
  --------------------------- ------------------------------------------------
  Git                         Version control
  GitHub CLI (`gh`)           Create and manage GitHub repository
  PlatformIO                  Firmware project/build/upload workflow
  ESP-IDF                     Underlying Espressif SDK and advanced features
  Python                      Optional desktop application
  `pytest`                    Desktop application tests
  KiCad                       Schematics and PCB design
  Serial terminal             Inspect USB/UART output
  Logic analyzer (optional)   Inspect digital buses during debugging

Use one firmware framework consistently at first. PlatformIO with the
Arduino framework is a straightforward beginner path; ESP-IDF is a good
choice if you want lower-level control. Do not mix Arduino and ESP-IDF
project setups casually. Record the chosen framework and versions in the
repository.

------------------------------------------------------------------------

## 6. Repository folder structure

Use this structure. Add source files as the corresponding feature is
actually implemented; empty placeholder files are not required.

``` text
PocketNet/
├── README.md
├── LICENSE
├── .gitignore
│
├── firmware/
│   ├── README.md
│   ├── platformio.ini
│   ├── include/
│   │   └── (shared headers)
│   └── src/
│       ├── main.cpp
│       ├── app/
│       │   ├── app.cpp
│       │   └── app.h
│       ├── wifi/
│       │   ├── wifi_scanner.cpp
│       │   └── wifi_scanner.h
│       ├── ble/
│       │   ├── ble_scanner.cpp
│       │   └── ble_scanner.h
│       ├── diagnostics/
│       │   ├── ping.cpp
│       │   ├── ping.h
│       │   ├── dns.cpp
│       │   └── dns.h
│       ├── hardware/
│       │   ├── uart_terminal.cpp
│       │   ├── uart_terminal.h
│       │   ├── i2c_scanner.cpp
│       │   ├── i2c_scanner.h
│       │   ├── gpio_test.cpp
│       │   └── gpio_test.h
│       ├── ui/
│       │   ├── display.cpp
│       │   ├── display.h
│       │   ├── buttons.cpp
│       │   └── buttons.h
│       └── communication/
│           ├── serial_protocol.cpp
│           └── serial_protocol.h
│
├── desktop/
│   ├── README.md
│   ├── requirements.txt
│   ├── pyproject.toml
│   ├── src/
│   │   └── pocketnet/
│   │       ├── __init__.py
│   │       ├── main.py
│   │       ├── serial_link/
│   │       ├── network/
│   │       ├── diagnostics/
│   │       ├── logging/
│   │       └── ui/
│   └── tests/
│
├── hardware/
│   ├── README.md
│   ├── bom/
│   │   └── bill-of-materials.csv
│   ├── wiring/
│   │   └── pinout.md
│   └── kicad/
│       ├── README.md
│       ├── schematic/
│       ├── pcb/
│       └── libraries/
│
├── docs/
│   ├── architecture.md
│   ├── features.md
│   ├── communication-protocol.md
│   ├── hardware-design.md
│   ├── testing.md
│   ├── safety.md
│   └── roadmap.md
│
├── tests/
│   ├── firmware/
│   └── integration/
│
├── assets/
│   ├── images/
│   ├── diagrams/
│   └── screenshots/
│
└── scripts/
    ├── (development helper scripts)
    └── README.md
```

### Folder responsibilities

-   `firmware/src/`: firmware implementation, grouped by feature.
-   `firmware/include/`: shared configuration and headers, if needed.
-   `desktop/src/pocketnet/`: Python companion application.
-   `hardware/`: wiring, component list, schematics and PCB files.
-   `docs/`: design decisions, protocol documentation and instructions.
-   `tests/`: automated and integration tests.
-   `assets/`: project photographs, screenshots and diagrams.
-   `scripts/`: repeatable development tasks.

Keep the firmware and desktop application independent. They communicate
through a documented serial protocol rather than sharing implementation
details.

------------------------------------------------------------------------

## 7. Create the GitHub repository

If the repository has not been created yet:

``` bash
mkdir -p ~/Projects/PocketNet
cd ~/Projects/PocketNet

gh auth login
gh auth status

git init -b main
```

Create the directories:

``` bash
mkdir -p firmware/include firmware/src/{app,wifi,ble,diagnostics,hardware,ui,communication}
mkdir -p desktop/src/pocketnet/{serial_link,network,diagnostics,logging,ui}
mkdir -p desktop/tests
mkdir -p hardware/{bom,wiring,kicad/{schematic,pcb,libraries}}
mkdir -p docs tests/{firmware,integration}
mkdir -p assets/{images,diagrams,screenshots}
mkdir -p scripts
```

Create initial documentation files:

``` bash
touch README.md LICENSE .gitignore
touch firmware/README.md desktop/README.md hardware/README.md
touch docs/{architecture,features,communication-protocol,hardware-design,testing,safety,roadmap}.md
touch hardware/wiring/pinout.md
touch scripts/README.md
```

Create the repository remotely after writing the README and selecting a
license:

``` bash
git add .
git commit -m "Initial PocketNet project structure"
gh repo create PocketNet --public --source=. --remote=origin --push \
  --description "Portable network and electronics diagnostics tool built around ESP32-S3"
```

If the GitHub repository already exists, do not run the creation command
again. Add the existing remote instead:

``` bash
git remote add origin https://github.com/YOUR_USERNAME/PocketNet.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

------------------------------------------------------------------------

## 8. Firmware setup

### Step 1 --- Choose the exact ESP32-S3 board

Do not write board-specific configuration until you know the exact
development-board model. Pin assignments, USB behavior, display wiring
and PlatformIO board identifiers differ.

Record the board model and its documentation link in
`hardware/README.md`.

### Step 2 --- Create the PlatformIO project

From the repository root, create the firmware project in `firmware/`
using PlatformIO. You can use the PlatformIO project wizard in your
editor, or initialize it with the CLI after choosing the correct board
identifier:

``` bash
cd ~/Projects/PocketNet/firmware
source ~/.venvs/platformio/bin/activate
pio project init --board YOUR_PLATFORMIO_BOARD_ID
```

Replace `YOUR_PLATFORMIO_BOARD_ID` with the exact identifier for your
board. Do not guess it.

A typical `platformio.ini` contains the board, framework, monitor speed
and dependencies. Keep the actual settings generated for your selected
board.

### Step 3 --- First firmware test

The first firmware should do only three things:

1.  Initialize the ESP32-S3.
2.  Start USB/serial logging.
3.  Print a PocketNet startup message periodically or once at boot.

Build:

``` bash
pio run
```

Upload:

``` bash
pio run --target upload
```

Open the serial monitor:

``` bash
pio device monitor
```

If the board requires a specific upload or monitor port, identify it
first:

``` bash
pio device list
```

**Milestone:** The board builds, uploads, boots and communicates with
your laptop.

------------------------------------------------------------------------

## 9. Feature implementation order

Implement one feature at a time. Build and test after each change.

### Phase 1 --- Project foundation

-   [ ] Confirm the exact ESP32-S3 board.
-   [ ] Record board documentation and pinout.
-   [ ] Create the GitHub repository.
-   [ ] Set up PlatformIO.
-   [ ] Build and upload a minimal program.
-   [ ] Confirm serial output.
-   [ ] Record the toolchain and framework versions.

**Completion condition:** A reproducible firmware build runs on the
physical board.

### Phase 2 --- Basic user interface

-   [ ] Confirm the display model and interface.
-   [ ] Connect the display using its documented pinout.
-   [ ] Show a PocketNet startup screen.
-   [ ] Add physical navigation buttons.
-   [ ] Create a simple menu.
-   [ ] Add a status screen.

**Completion condition:** You can navigate a basic menu on the device.

### Phase 3 --- Wi-Fi scanner

-   [ ] Initialize Wi-Fi in station mode.
-   [ ] Scan nearby access points.
-   [ ] Display SSID.
-   [ ] Display BSSID.
-   [ ] Display channel.
-   [ ] Display RSSI/signal strength.
-   [ ] Display the advertised security type where available.
-   [ ] Handle empty results and scan errors.

**Completion condition:** The device can scan and display nearby Wi-Fi
access points without attempting to connect to them.

### Phase 4 --- BLE scanner

-   [ ] Initialize BLE scanning.
-   [ ] Discover nearby advertisements.
-   [ ] Display device name when advertised.
-   [ ] Display address/identifier as exposed by the stack.
-   [ ] Display RSSI.
-   [ ] Handle unnamed devices and duplicate advertisements.
-   [ ] Add a scan timeout and stop control.

**Completion condition:** The device lists nearby BLE advertisements
reliably.

### Phase 5 --- Network diagnostics

These features require a network connection. Add a clear network setup
flow and test only on networks you own or are authorized to use.

-   [ ] Add Wi-Fi connection configuration.
-   [ ] Show connection status and assigned IP address.
-   [ ] Implement DNS hostname lookup.
-   [ ] Implement ping/reachability tests using supported ESP-IDF/lwIP
    facilities.
-   [ ] Record response time and failures where available.
-   [ ] Add timeouts and clear error messages.
-   [ ] Avoid blocking the user interface during tests.

**Completion condition:** DNS and reachability checks work on a known
test network.

### Phase 6 --- Hardware diagnostics

-   [ ] Implement UART transmit/receive.
-   [ ] Add configurable baud rate and serial settings.
-   [ ] Implement an I²C bus scan.
-   [ ] Make SDA/SCL pins configurable for the selected board.
-   [ ] Add GPIO input testing.
-   [ ] Add safe GPIO output testing.
-   [ ] Document pin limitations and electrical safety.
-   [ ] Test with known peripherals.

**Completion condition:** Each interface is tested with a known,
correctly wired device.

### Phase 7 --- Desktop companion (optional)

Do this only after the device firmware and serial behavior are stable.

-   [ ] Create a Python virtual environment.
-   [ ] Add serial communication dependency.
-   [ ] Define a versioned serial message format.
-   [ ] Connect to PocketNet.
-   [ ] Display device status and results.
-   [ ] Save logs.
-   [ ] Add export functionality.
-   [ ] Add tests for message parsing and error handling.

Create and activate the environment:

``` bash
cd ~/Projects/PocketNet/desktop
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install only the dependencies the desktop application actually uses. Add
them to `requirements.txt` with tested versions.

When dependencies change, update the file:

``` bash
python -m pip freeze > requirements.txt
```

For a clean reinstall later:

``` bash
python -m pip install -r requirements.txt
```

The virtual environment itself should not be committed to Git.

### Phase 8 --- Hardware refinement

-   [ ] Finalize the pinout.
-   [ ] Prepare a complete bill of materials.
-   [ ] Draw the schematic in KiCad.
-   [ ] Review power and signal connections.
-   [ ] Prototype and test wiring.
-   [ ] Design a PCB only after the prototype works.
-   [ ] Check PCB clearances and connector placement.
-   [ ] Order and test the PCB.
-   [ ] Design an enclosure.
-   [ ] Consider battery operation only after USB-powered operation is
    reliable.

**Completion condition:** The integrated device works repeatedly and its
hardware can be reproduced from the repository documentation.

------------------------------------------------------------------------

## 10. Serial communication protocol

The desktop application and firmware need an agreed message format.

For the first version, use newline-delimited JSON over USB serial. Each
message is one JSON object followed by a newline.

Example device status message:

``` json
{"version":1,"type":"status","device":"PocketNet","state":"ready"}
```

Example Wi-Fi result:

``` json
{"version":1,"type":"wifi_result","ssid":"ExampleNetwork","rssi":-54,"channel":6}
```

Example command:

``` json
{"version":1,"type":"command","name":"wifi_scan"}
```

Protocol rules:

-   Every message must contain a protocol version.
-   Every message must contain a type.
-   End each JSON message with a newline.
-   Keep messages small enough for the device's buffers.
-   Validate incoming data before acting on it.
-   Return an error message for unknown commands.
-   Document any future breaking protocol change.

The examples are illustrative; implement and test the parser before
treating them as a finished protocol.

------------------------------------------------------------------------

## 11. Testing strategy

Test each module independently before combining it with the user
interface.

  Module       Basic test
  ------------ --------------------------------------------------
  Startup      Board boots and prints status
  USB serial   Laptop receives and sends a test message
  Display      Known text renders correctly
  Buttons      Each button produces the expected event
  Wi-Fi        Known nearby access point appears
  BLE          Known BLE beacon/device advertisement appears
  DNS          A known hostname resolves on a connected network
  Ping         A reachable test host responds where supported
  UART         Two compatible serial devices exchange text
  I²C          A known I²C peripheral is detected
  GPIO         Input and output tests pass with safe wiring
  Desktop      Valid and invalid serial messages are handled

For every feature, document:

1.  What is being tested.
2.  Required hardware and wiring.
3.  Steps to reproduce.
4.  Expected result.
5.  Actual result.
6.  Known limitations.

------------------------------------------------------------------------

## 12. Documentation requirements

Keep these documents updated as the project changes.

### `docs/architecture.md`

Describe the device, firmware modules, optional desktop application and
data flow. Update the diagram when the architecture changes.

### `docs/features.md`

List each feature and its status:

-   Planned
-   In progress
-   Implemented
-   Tested
-   Known limitations

### `docs/communication-protocol.md`

Document serial message formats, commands, responses, versioning and
error handling.

### `docs/hardware-design.md`

Record the exact board, pin assignments, power arrangement, display
wiring and expansion connections.

### `docs/testing.md`

Record test procedures, hardware used, results and unresolved issues.

### `docs/safety.md`

Document 3.3 V GPIO limits, current limits, safe wiring, USB/power
precautions and authorized network use.

### `docs/roadmap.md`

Maintain the milestone checklist and note major design decisions.

------------------------------------------------------------------------

## 13. Git workflow

Use small, descriptive commits. Examples:

``` bash
git add .
git commit -m "Initialize PlatformIO firmware project"

git add .
git commit -m "Add USB serial startup logging"

git add .
git commit -m "Implement Wi-Fi access point scanning"

git add .
git commit -m "Add BLE advertisement scanner"

git add .
git commit -m "Add I2C bus scanner"
```

Before pushing:

``` bash
git status
git diff --check
git diff
```

Push:

``` bash
git push
```

For a larger feature, create a branch:

``` bash
git switch -c feature/wifi-scanner
```

After testing and committing, push it:

``` bash
git push -u origin feature/wifi-scanner
```

Use a GitHub pull request to merge it into `main`, even if you are the
only developer. This gives you a review point and a clear feature
history.

Never commit:

-   API keys or passwords
-   Wi-Fi credentials
-   Private keys
-   Personal network scan logs
-   `.venv/`
-   `.pio/`
-   Build output
-   Temporary editor files

------------------------------------------------------------------------

## 14. README requirements

The root `README.md` is the public landing page. It should include:

1.  Project name and one-paragraph description.
2.  Project goals and non-goals.
3.  Feature list with honest implementation status.
4.  Hardware requirements.
5.  Software requirements.
6.  Architecture diagram.
7.  Repository structure.
8.  Setup and build instructions.
9.  Wiring and safety notes.
10. Screenshots or prototype photographs as they become available.
11. Roadmap.
12. License and contribution instructions.

Do not advertise a feature as working until it has been tested on the
actual hardware.

------------------------------------------------------------------------

## 15. Suggested GitHub project management

Create GitHub Issues for individual tasks. Suggested labels:

-   `firmware`
-   `desktop`
-   `hardware`
-   `documentation`
-   `testing`
-   `bug`
-   `enhancement`
-   `good first issue`

Suggested milestones:

1.  `M1 — Firmware Foundation`
2.  `M2 — Display and Controls`
3.  `M3 — Wireless Discovery`
4.  `M4 — Network Diagnostics`
5.  `M5 — Hardware Diagnostics`
6.  `M6 — Desktop Companion`
7.  `M7 — Prototype Integration`

Keep one issue focused on one feature or task. Close it only when its
completion condition is met.

------------------------------------------------------------------------

## 16. Definition of done: PocketNet v1.0

PocketNet v1.0 is ready when:

-   [ ] The firmware builds from a clean checkout using documented
    steps.
-   [ ] The device boots reliably.
-   [ ] The display and controls work.
-   [ ] Wi-Fi scanning works and presents useful results.
-   [ ] BLE scanning works and presents useful results.
-   [ ] DNS and reachability diagnostics work on a known network.
-   [ ] UART, I²C and GPIO tests work with documented wiring.
-   [ ] USB serial communication is stable.
-   [ ] No unsafe 5 V signals are connected directly to ESP32 GPIO.
-   [ ] The hardware bill of materials and pinout are documented.
-   [ ] The README explains how to reproduce the prototype.
-   [ ] Known limitations are clearly listed.

The desktop application, custom PCB, battery and enclosure can be later
releases if they are not necessary for the first reliable prototype.

------------------------------------------------------------------------

## 17. First session checklist

Do these in order. Do not start implementing every feature at once.

-   [ ] Create the GitHub repository.
-   [ ] Add the folder structure and root README.
-   [ ] Choose the exact ESP32-S3 development board.
-   [ ] Record its official documentation and pinout.
-   [ ] Install PlatformIO in its own Python virtual environment.
-   [ ] Initialize the firmware project for the exact board.
-   [ ] Build the minimal firmware.
-   [ ] Upload it to the board.
-   [ ] Verify serial output from Arch Linux.
-   [ ] Commit the working foundation.

**The first real milestone is not Wi-Fi scanning. It is a reproducible
firmware build that uploads to your ESP32-S3 and communicates with your
laptop.**

Once that works, add one feature, test it, document it and commit it
before moving to the next.

------------------------------------------------------------------------

## 18. Project principles

1.  Build the simplest working version first.
2.  Do not buy hardware before confirming compatibility.
3.  Do not add modules merely because they are possible.
4.  Keep firmware modular, but avoid unnecessary abstractions.
5.  Test physical hardware before claiming a feature works.
6.  Document exact wiring and pin assignments.
7.  Keep the desktop companion optional.
8.  Keep PocketNet focused on diagnostics and engineering.
9.  Use only networks and devices you own or have permission to test.
10. Prefer reliable, understandable engineering over a long feature
    list.

**PocketNet's identity:** A compact, open-source network and electronics
diagnostics tool built to help its developer understand networking,
embedded systems and practical electronics from the inside out.
