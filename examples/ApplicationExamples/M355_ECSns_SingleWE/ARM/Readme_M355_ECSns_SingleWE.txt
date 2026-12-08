The 'M355_ECSns_SingleWE' project demonstrates how to measure a standard
3-lead electrochemical sensor (Working Electrode, Reference Electrode, Counter
Electrode) using the ADuCM355 microcontroller and the Analog Devices
EVAL-ADuCM355QSPZ evaluation board.

Example functionality:

Clock Settings:

CPU     = 26.00 MHz (HFOSC)
HCLK    = PCLK = 26 MHz

Configures the AFE potentiostat with a single working electrode
Applies a bias voltage between the working and reference electrodes
Measures the amperometric current response
Results output via the serial port (UART)
UART settings: 230400 baud, 8 data bits, no parity, 1 stop bit

DC CURRENT EXAMPLE

DC current is a standard electrochemical measurement. Depending on the sensor
type, a bias voltage is applied between the reference and sense electrodes,
and the current at the sense electrode is measured.

The M355_ECSns_SingleWE project measures dc current from an electrochemical
cell connected to CH0. Measurement parameters can be configured in the
AD5940AMPStructInit() function in AD5940Main.c.

For testing, connect the 1 kOhm resistor star network to P5. In
AD5940AMPStructInit(), set Vzero to 1100 mV, SensorBias to 500 mV, and
LptiaRtiaSel to LPTIARTIA_1K. This applies a 500 mV bias
across the resistor network and selects the 1 kOhm LPTIA feedback resistor.

Power on the EVAL-ADuCM355QSPZ board and connect the debugger to the PC. Open
the project in your preferred IDE, then compile and run the example. Open a
terminal program with the configured UART settings to view the results. The
output shows the current measured through the SE0 pin on P5 of the
EVAL-ADuCM355QSPZ.

Expected result:

Freq:32368.916016
Calibrated Rtia = 1089.340088
Index 0: 503.172 uA
Index 1: 503.172 uA
Index 2: 503.207 uA
Index 3: 503.172 uA
Index 4: 503.172 uA
Index 5: 503.172 uA
Index 6: 503.207 uA
Index 7: 503.207 uA
Index 8: 503.172 uA
Index 9: 503.172 uA
