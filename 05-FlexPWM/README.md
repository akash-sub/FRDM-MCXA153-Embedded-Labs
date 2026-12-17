# FlexPWM – Six Complementary PWM Outputs

## Objective
Generate three complementary PWM pairs using the
FRDM-MCXA153 development board and verify them
using a USB logic analyzer.

## Tools Used
- NXP FRDM-MCXA153
- MCUXpresso IDE
- MCUXpresso SDK
- PulseView
- 24 MHz, 8-channel logic analyzer

## PWM Configuration

| Submodule | PWM A | PWM B |
|-----------|-------|-------|
| SM0 | 25% | ~75% |
| SM1 | 50% | ~50% |
| SM2 | 75% | ~25% |

PWM frequency: Approximately 1 kHz

## Results
Successfully captured all six PWM signals and observed
complementary switching across three submodules.

## Concepts Learned
- PWM frequency and duty cycle
- Complementary PWM generation
- Logic analyzer operation
- Three-phase inverter control fundamentals

## Limitations
Dead-time measurement is pending.
Testing was performed without a motor or inverter.
