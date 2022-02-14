# Init

```c
// *** INIT ***  
    TRISE = 0x00; // 0 = output, 1 = input
    ANSELE = 0x00; // 0 = digital, 1 = analog
    
    TRISB = 0xFF; // 0 = output, 1 = input
    ANSELB = 0x00; // 0 = digital, 1 = analog
    
    TRISD = 0x00; // 0 = output, 1 = input
    ANSELD = 0x00; // 0 = digital, 1 = analog
    
    PORTD = 0x00; // clear PORT D

    // ONLY THE FOLLOWING LINE IS IMPORTANT FOR YOU
    ADC_init(10); // init ADC @ Resolution: 10 Bit

    DP_init(); // Display init

    /* endlosloop */
    while(1)
    {   […]   }
```

# Polling

```c
/* endlessloop */
while (1)
{
   int result = ADC_poll_read(0); // read result
   printf(“%i”, result); // write result
}
```

# Interrupt

## Init

```c
// *** INIT ***  
    TRISE = 0x00; // 0 = output, 1 = input
    ANSELE = 0x00; // 0 = digital, 1 = analog
    
    TRISB = 0xFF; // 0 = output, 1 = input
    ANSELB = 0x00; // 0 = digital, 1 = analog
    
    TRISD = 0x00; // 0 = output, 1 = input
    ANSELD = 0x00; // 0 = digital, 1 = analog
    
    PORTD = 0x00; // clear PORT D

    // ONLY THE FOLLOWING TWO LINES ARE IMPORTANT FOR YOU
    ADC_init(10); // init ADC @ Resolution: 10 Bit
    ADC_int_init(); // init ADC Interrupt

    DP_init(); // Display init

    /* endlosloop */
    while(1)
    {   […]   }
```

## Start

```c
/* endlessloop */
while (1)
{
   if (!ADCON0bits.ADGO) // adc finished or is not converting
         ADC_int_start(0); // start
}
```

## Read

```c
/**
 * @brief: interrupt sub routine
 */
void __interrupt() isr(void)
{
  if (ADIF) // ADC flag bit
    {
        result = ADC_int_read(); // read result into global variable
        
        ADIF = 0; // clear adc flag bit
    }
}
```

# Calculate

```c
/* endlessloop */
while (1)
{
   float hours = ADC_calc(ADC_int_read(0), 10, 0.0, 100.0); // adc result from Channel 0, as 10 bit value, calc on a scale from 0.0 to 100.0
}
```