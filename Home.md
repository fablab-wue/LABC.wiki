# Welcome to the LABC wiki!

> UNDER CONSTRUCTION

![X](image/designstudy1.jpeg)

## Low-cost - Anolog - Breadboard - Computer (LABC)

Analog computers have a history of over 80 years and are still fascination in this modern times. Starting with 100000 DM in the past, the price drops to under 1000 €. The goal is to offer a starter set about 100 €.

The "Low-cost Anolog Breadboard Computer" - short __LABC__ [ˈlæbˈsi] - is a __open source / open hardware__ project to offer __breadboard__ based development that hobbyists, pupils, FabLabs and hacker-spaces for education and fun.

The breadboard is populated with singe purpose (adder, integrator, ...) tiny electronic boards (PCB) - the so called __compute-modules__. Each module is powered via its pin-headers and provides the inputs and outputs to the breadboard. The connection between the modules is done by jumper-wires on the breadboard.

By positioning the compute modules in __data flow order__ (__graphic layout__) it is easier to follow the schematics and for most connections shorter cables (jumper-wires) can be used.

The __control module__ provides all necessary voltages and hosts a Raspberry Pi Pico (W) for control, ADC and DAC. An USB-connection can provide a connected PC with measured data. This builds the bridge to simple hybrid computing.

## Breadboards

Most standard breadboards come with two power-rails - one on top, one on bottom. This boards have clips to connect them together. For this project two (or more) standard breadboards are clipped together to get two power-rails (4 lines) in direct neighborhood. This rails supply the compute modules with +15 volt, -15 volt and a set-input for initial condition (SIC).

> Note: Ready mounted breadboards on a base sheet/plate often have no two middle-rails and can not be used for this project.

> Note: The standard breadboards are based on a 2.54 mm grid but the power-rails are displaced by 1/2 grid horizontally and 1/4 grid vertically.

## Power Concept

The hole thing is powered by 5 volts over an USB connector on the control module. The USB cable can be plugged in a phone-charger, a PC or a power bank.

### Control Module as Voltage Source

The control module hosts a filtered DC/DC-converter to get ±15 volts to feed the breadboards middle-rails.

Additional linear regulators provides ±10 volts for coefficients source and integrator start condition.

### Double-Middle-Rails

The middle-rails of the breadboard provides the ±15 volts for the operation-modules. All modules have 4 pins (pin-header) on the side to get the +15, -15 and 2x ground without additional wiring.

(or 1x ground and SIC ???)

## Operations

The OpAmps are connected to ±15 volts (with ground) from the power supply (control module).
The operation voltage is ±10 volts which represents ±1 in equation. This voltage is also supported by the control module.

All operations are normalized to ±10 volts. E.g. the multiplier get ±10 volts as input and the result is also ±10 volts -> out = (a * b) / 10

All active Modules (adder, integrator, ...) provides an 'normal' output and an inverted output. So additional adder-modules as inverter can be saved/spared.

## Modules and Adapters

Each Module is a tiny electronic board (PCB) which has only one purpose (e.g. adder, multiplier, integrator, ...).

Modules which needs voltage from power supply (±15 volts) are designed to fit in the 2.54mm-grid (1/10") as well as the displacement of the middle-rails.

Typically the inputs are placed on the lower side and the outputs and control pins are placed on the upper side. Additional ground pins can be added to plug in resistors as voltage dividers.

TODO

### Control Module

![X](image/designstudy3.jpeg)

TODO

DAC
ADC
Arbitrary function generator
Saw-tooth-generator
Control signals:
  Repetitive calculation
  (halt)
  triggers
hybrid
maybe functions over ADC table DAC

#### Components
DC/DC-converter (5V -> ±18V)
Linear regulators (±15)
TL071
R 0.1%
PRi Pico (ADC, DAC, timing-generator, ...)

### Calculation Modules

![X](image/designstudy2.jpeg)
![X](image/LABC_Meas.svg)

TODO

maybe overshot Duo-LED in each module...

> Note: Not all listed modules have to be implemented in 1st version

---

#### Adder/Summer-Module

| Pin | Description |
| - | - |
| A | Add x1
| B | Add x1
| C | Add x1
| D | Add x10
| E | Sub x1 (or Add x10 ???)
| | |
| G | GND
| nc | nc (or SJ)
| nc
| nY | Normal Out x1
| iY | Inverted Out x1

##### Components
| Component | Description |
| - | - |
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power flltering
| LED | 3mm red for overshot

---

#### Integrator-Module

| Pin | Description |
| - | - |
| A | In x1
| B | In x1
| C | In x10
| IC | Initial Condition In
| | |
| G | GND
| SIC | Set Initial Condition
| nY | Normal Out x1
| iY | Inverted Out x1

With a jumper/switch the user can select the integrating capacitor.

##### Components
##### Components
| Component | Description |
| - | - |
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power flltering
| LED | 3mm red for overshot

---

#### Multiplier-Module

| Pin | Description |
| - | - |
| A | In x1
| B | In x1
| nc
| | |
| G | GND
| nY | Normal Out x1
| iY | Inverted Out x1

The result is normalized to ±10 volts:
```
Y = (A * B) / 10
```

##### Components
| Component | Description |
| - | - |
| AD633 | Multiplier (>10€)
| TL071 | OpAmp
| R | 0.1% for feedback
| C | for power flltering
| LED | 3mm red for overshot

---

#### Divider-Module ???

??? TODO

| Pin | Description |
| - | - |
| A | In x1
| B | In x1
| nc
| | |
| G | GND
| nY | Normal Out x1
| iY | Inverted Out x1

The result is normalized to ±10 volts:
```
Y = (A / B) * 10
```

##### Components
| Component | Description |
| - | - |
| Mul-IC | ???
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power flltering
| LED | 3mm red for overshot


---

#### Comparator/Switch-Module

| Pin | Description |
| - | - |
| A | Switched In x1 for C < D (or D < 0 ???)
| B | Switched In x1 for C > D (or D > 0 ???)
| C | Comparator In ??? (or nc ???)
| D | Comparator In ??? 
| | |
| G | GND
| nc
| nY | Normal Out x1
| iY | Inverted Out x1

##### Components
| Component | Description |
| - | - |
| LM338 | Comperator
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power flltering
| LED | 3mm red for overshot

---

#### Buffer/Inverter-Module

| Pin | Description |
| - | - |
| A | In x1
| G | GND
| | |
| nY | Normal Out x1
| iY | Inverted Out x1

or

| Pin | Description |
| - | - |
| A | In x1
| B | In x1 (or x10 ???)
| | |
| nY | Normal Out x1
| iY | Inverted Out x1

or

| Pin | Description |
| - | - |
| A1 | In x1
| A2 | In x1
| A3 | In x1
| A4 | In x1
| | |
| nY1 | Normal Out x1
| nY2 | Normal Out x1
| nY3 | Normal Out x1
| nY4 | Normal Out x1

###### Components
| Component | Description |
| - | - |
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power flltering
| LED | 3mm red for overshot

---

#### Absolute/Rectifier-Module

| Pin | Description |
| - | - |
| A | In x1
| G | GND
| | |
| nY | Normal Out x1
| iY | Inverted Out x1

##### Components
| Component | Description |
| - | - |
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power flltering
| LED | 3mm red for overshot

---

### Passive Modules

Passive means not calculating function but helpful to support the program.

#### Overshot-LED

May be part of each active module

| Pin | Description |
| - | - |
| LED | In
| nc
| nc
| G | GND

Duo-LED with 2 anti-serial Zener-diodes and a resistor to begin lighting at about >(+10) volts and <(-10) volts.

#### Audio-Jack Adapter (TRS)

TRS Mic
TRS Speaker
with amplifier...

TODO

##### Components
| Component | Description |
| - | - |
| TRS-connector | 


#### Oscilloscope Adapter

Cable to BNC
Maybe with driver for 50Ohm adaption

TODO

---

### Coefficients

For a analog program many coefficients are needed. Some are constant, some need only a precision of ±5%, other need a very high precision.
Using 10-turn-potentiometers for all coefficients is an overkill in cost and space.

The idea is to have individual/different tiny solutions for each individual coefficient. This coefficient-modules or -components can be placed near the compute-modules on the breadboard to get a graphical layout and minimal cable length.

#### Simple Potentiometers 

A normal potentiometer with 10kOhm lin. - as is - is used.

With no buffer the error in middle position is about 0.1% for following 'normal' inputs (x1) and about 1% or following 'scaled' inputs (x10). If a higher precision is needed, a buffer-module can be added to the breadboard.

The advantage is, that the poti can be placed at any position on the breadboard with only an additional cable to GND.

If the poti has a thread, a scale panel can be added to get a rough feeling of the coefficient.

#### Constant R-Cascade-Module 5 / 10

Two tiny PCB with 5 / 10 resistors of same value to divide the input in 20% / 10% steps. 

| Pin | Description |
| - | - |
| G | GND
| 2 | 20% of A
| 4 | 40% of A
| 6 | 60% of A
| 8 | 80% of A
| A | In

##### Components
| Component | Description |
| - | - |
| R | 0.1% or r-arrays or selected from same lot

Same error as potis...

With their small footprint the constant coefficient-modules can reduce setup and programming time if a rasterized coefficient is applicable.

#### Simple Resistors

The user can use normal wired resistors (THD) to build any constant divider. The Rs can be plugged nearby the compute modules at their inputs or outputs on the breadboard.

#### Precision variable Coefficients (Future Option)

10-turn-potentiometers with 1% scale display...
measurement mode with display (like THAT) ...

TODO



## Project Design Concept/Rules

- The project is open source under GPL3 license.
- If possible all development tools should be done in open source
- PCB layout is designed in KiCad.
- PCBs should be solderable by hand
- All design files are published on GitHub.
- All documentation files are published on GitHub-wiki.
- Additional developers and push-requests are welcome.

## Links

Program Examples / Application Notes:

- https://analogparadigm.com/documentation.html

Other Analog Computers Projects:

- https://analogparadigm.com
- https://the-analog-thing.org/

Books

- https://www.amazon.de/dp/3110787598/