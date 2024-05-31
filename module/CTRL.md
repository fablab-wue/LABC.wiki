### Control Module

![X](../image/designstudy3.jpeg)

TODO

- DAC
- ADC
- Arbitrary function generator
- Saw-tooth-generator
- Control signals:
  - Repetitive calculation
  - (halt)
  - triggers
- hybrid
- maybe functions over ADC table DAC

#### Components
| Component | Description |
| - | - |
| DC/DC-converter | 3W-module for 5V -> ±18V
| Linear regulators | for ±15V
| TL071 | OpAmp
| R | 0.1% for adding, feedback
| C | for power filtering
| PRi Pico | Micro controller for ADC, DAC, timing-generator, ...

