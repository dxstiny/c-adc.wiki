# General

To use all other functions, you must first initialize the ADC. You can do this with the function

```
/**
 * @brief               Init
 * @param resolution    10 for 10 bit value, 12 for 12 bit value, default is 12 bit value
 */
void ADC_init(char resolution);
```

you can simplify the conversion of the result by converting the read-out value to a user-defined scale using the following function:

```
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

to use the ADC you can either use the polling or the interrupt method

# Polling

with polling the code stays on a line until the readout is finished, so time and some flexibility are lost. On the other hand, it is possible to combine start & read in one line, using the following function

```
/**
 * @brief           read ADC, after starting the conversion, return result as a number
 * @param input:    input channel select as binary number
 * @return          digital value, either 10 bits or 12 bits, depending on the resolution defined during initialization
 */
int ADC_poll_read(char input);
```

# Interrupt

with the interrupt your code runs continuously, but for this the interrupt sub routine must be completed.

## Init

Also the interrupt has to be initialized first. This is done by the following function:

```
/**
 * @brief Initialize the interrupt for the adc
 */
void ADC_int_init(void);
```

**Important note: The bits ADIE, PEIE and GIE are set to 1, this only interests you if you use other interrupts**

As soon as the conversion is completed, the ADIF bit is set to 1. If the ADIF bit is set to 1, no further ADC interrupt can be triggered, which means that you must manually reset this bit in your interrupt subroutine (ISR).

```
ADIF = 0; // clear flag bit
```

## Start

you may start the adc before entering your endlessloop, right after the initialization with the following function:

```
/**
 * @brief:          start conversion
 * @param input:    select channel to convert from
 */
void ADC_int_start(char input);
```

## Read

calling the following function like [this](https://github.com/dxstiny/adc/wiki/Examples#read) will read the adc result

```
/**
 * @brief           read ADC, after starting the conversion, return result as a number
 * @return          digital value, either 10 bits or 12 bits, depending on the resolution defined during initialization
 */
int ADC_int_read(void);
```

# Conclusion

You can either use the polling method

1. initialize
2. read

or the interrupt method

1. initialize (2 functions!)
2. start
3. read (from ISR!)
4. reset flag bit

for examples, visit the page [Examples](https://github.com/dxstiny/adc/wiki/Examples)