The 'M355_ECSns_EIS' project demonstrates how to perform Electrochemical
Impedance Spectroscopy (EIS) on an electrochemical sensor using the ADuCM355
microcontroller and the Analog Devices EVAL-ADuCM355QSPZ evaluation board.

Example functionality:

Clock Settings:

CPU     = 26.00 MHz (HFOSC)
HCLK    = PCLK = 26 MHz

Configures the AFE to sweep AC excitation frequency across a defined range
Measures impedance magnitude and phase at each frequency point
Produces a Bode plot dataset (frequency, magnitude, phase) via UART
UART settings: 230400 baud, 8 data bits, no parity, 1 stop bit

Dummy electrochemical cell test steps:
1. Open the M355_ECSns_EIS example project.
2. With the board powered off, connect three 1 kOhm resistors in a star:
   join one end of each resistor at a common junction, then connect the
   three free ends to CE0, RE0, and SE0 on connector P5 of the
   EVAL-ADuCM355QSPZ, one resistor per pin.
3. In AD5940Main.c, review the parameters in AD5940ImpedanceStructInit()
   Set SensorCh0.SensorBias to the required DC bias in mV to superimpose the AC excitation on that bias.
   The current setting is 0 mV.
4. Configure SweepCfg to select the frequency sweep. The current settings
   enable a linear sweep from 1000 Hz to 10000 Hz with 10 points:
   SweepEn = bTRUE, SweepStart = 1000.0f, SweepStop = 10000.0f and
   SweepPoints = 10.
5. Build the project successfully, program the board, and run the firmware.
6. Open the board's COM port in Tera Term at 230400 baud, 8 data bits,
   no parity, 1 stop bit, and no flow control.
7. Wait for "Press button S2 to start test", then press S2.
8. Observe the Freq, RzMag (Ohm), and RzPhase (degrees) output. Confirm
   that the frequencies run from 1000 Hz to 10000 Hz in 1000 Hz steps.
