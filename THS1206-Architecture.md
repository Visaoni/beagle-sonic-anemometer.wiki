This is sort of outdated. There is additional communication between PRU1 and ARM to deal with pinmux configuration changes, but it is implemented on top of the shown RPMsg interface.

# Architecture
The overall architecture is shown in the diagram below. The main focus is on the THS1206 ADC. Some of the details for the other sensors are omitted.

![](https://raw.githubusercontent.com/Visaoni/beagle-sonic-anemometer/gh-pages/images/beagle-sonic-anemometer.png)

## THS1206 Signals
+ Input
   * RD
      - Asserted to produce the next value in the FIFO on D0-D11
   * WR
      - Asserted to prepare the chip for a write to a control register
   * CH0/CH1
      - These are used in combination with the above signals to control reads and writes.
         Both need to be in their active state for reads or writes to be properly signaled.
         For this project they will just be tied to their active states.
   * Clock
      - Each pulse causes a single read to occur.
   * D0-D11
      - Used to configure the control registers.
+ Output
   * Data Available
      - Once the FIFO reaches a configured level, this will be set active.
         It may be configured as active low or high, and as a pulse or steady output.
   * D0-D11
      - Results available here as binary or twos complement.


## PRU0
+ Controls transmitters.
+ Controls the THS1206 clock.
   * The main control used for the THS1206 reads.
   * There will be a delay between the transmit and the start of the clock.
      This is due to limited space to store readings.
   * Only sends so many cycles
      - Total number of reads desired + pipeline delay
+ Waits for PRU1 to be ready before starting a transmission.


## PRU1
+ Configures the THS1206
   * Sets desired options, channel, and clears the FIFO
+ Signals PRU0 that it is ready
+ Reads from the THS1206 when it signals Data Available
+ Stores reads until the total number desired are acquired
+ Transfers stored reads to ARM using RPMsg
   - Uses the character device module at /dev/rpmsg_pru31


## Beagle Sonic Anemometer Program
+ Processes ADC data to find time of flight
+ Calculates expected speed of sound
   * Uses temperature, humidity, and pressure data
+ Finds wind speed in each axis
+ Combines with magnetometer data to find absolute wind velocity