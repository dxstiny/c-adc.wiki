# General

To use all other functions, one must first initialise the ADC. This can be done with the following function:

```c
/**
 * @brief               Init
 * @param resolution    10 for 10 bit value, 12 for 12 bit value, default is 12 bit value
 */
void ADC_init(char resolution);
```

one can simplify the conversion of the result by converting the read-out value to a user-defined scale using the following function:

```c
/**
 * @brief           convert the read-out value to a user-defined scale
 * @param read      result from adc
 * @param bitCount  resolution
 * @param val_min   minimum value of range
 * @param val_max   maximum value of range
 * @return          calculated value in range, returns 0xFF if function wasn't used properly
 */
float ADC_calc(int read, char bitCount, float val_min, float val_max);
```

to use the ADC one can either use the polling or the interrupt method

# Polling

with polling, the code stays on a line (blocking) until the readout is finished, thus time and flexibility are lost. On the other hand, start & read can be combined in one line, using the following function

```c
/**
 * @brief           read ADC, after starting the conversion, return result as a number
 * @param input:    input channel select as binary number
 * @return          digital value, either 10 bits or 12 bits, depending on the resolution defined during initialization
 */
int ADC_poll_read(char input);
```

# Interrupt

with interrupts, your code runs continuously (e.g. conversion and code run simultaneously)

## Init

Also the interrupt has to be initialised first. This is done by the following function:

```c
/**
 * @brief Initialize the interrupt for the adc
 */
void ADC_int_init(void);
```

**Important note: The bits ADIE, PEIE and GIE are set to 1, this is only of interest when using other interrupts as well**

As soon as the conversion is completes, the ADIF bit is set to 1. If the ADIF bit is set to 1, no further ADC interrupt can be triggered, which means that this bit has to be cleared manually in the interrupt subroutine (ISR).

```c
ADIF = 0; // clear flag bit
```

## Start

one may start the adc before entering the endless loop, right after the initialisation with the following function:

```c
/**
 * @brief:          start conversion
 * @param input:    select channel to convert from
 */
void ADC_int_start(char input);
```

## Read

calling the following function like [this](https://github.com/dxstiny/adc/wiki/Examples#read) will read the adc result

```c
/**
 * @brief           read ADC, after starting the conversion, return result as a number
 * @return          digital value, either 10 bits or 12 bits, depending on the resolution defined during initialization
 */
int ADC_int_read(void);
```

# Conclusion

You can either use the polling method

1. initialise
2. read

or the interrupt method

1. initialise (2 functions!)
2. start
3. read (from ISR!)
4. reset flag bit

for examples, visit the page [Examples](https://github.com/dxstiny/adc/wiki/Examples)