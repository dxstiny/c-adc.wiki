# Init

```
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

```
/* endlessloop */
while (1)
{
   int result = ADC_poll_read(0); // read result
   printf(“%i”, result); // write result
}
```

# Interrupt

## Init

```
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

    ADC_int_init(); // init ADC Interrupt

    /* endlosloop */
    while(1)
    {   […]   }
```

## Start

## Read