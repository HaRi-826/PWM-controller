**What is PWM?**

PWM is a technique through which we control the output of a certain device by controlling the width of a pulse (i.e how much time the signal remains high)

**How can we do that?**

When the signal is switched on and off at high speeds the average power delivered to the load will depend on how much time the device stays on in duty cycle (or a single period)`

![[Screenshot_2026-12-22_10-16-37.png]]

**What is a pwm controller and what are we trying to do here?**

Objective: Controlling the brightness of an LED using PWM where the duty cycle can be controlled by an 8-bit input (i.e 0 - 255).

| Specifications  | Value/behaviour                                                  |
| --------------- | ---------------------------------------------------------------- |
| Clock           | 100 MHz i.e 10 ns time period                                    |
| Counter         | 10 bit unsigned (0 - 1023)                                       |
| Duty input      | 8 bit                                                            |
| Reset           | Synchronous, active high (i.e when reset = 1 the counter resets) |
| Output          | One bit                                                          |
| Boundary Values | 0-low, 255 - high                                                |

**Value mapping and boundary handling**

The Counter we have is of 10 bits (0-1023 i.e 1024 values) but the duty cycle is controlled by 8 bits (0 - 255 i.e. 256 values)

Thus we need to map the control pins to the counter:

1024 / 256 = 4

Thus, 1 duty cycle unit = 4 counter units

Thus the value mapping will be as follows

| duty cycle input | No of cycles spend being high |
| ---------------- | ----------------------------- |
| 0                | 0                             |
| 64               | 64 * 4 = 256 (25%)            |
| 128              | 128 * 4 = 512 (50%)           |
| 192              | 192 * 4 = 768 (75%)           |
| 255              | 255 * 4 = 1020 (99.6%)        |

This causes a problem, 

**How will we access the maximum value? i.e. How will we get a state where the entire duty cycle remains high?**

For this we explicitly define a case where 

duty cycle input = 255 then o/p is continuously high

This is a trade off as we can no longer actually access a state where the o/p is high for 99.6% of the entire duty cycle



