# Welcome to the wiki! 
**Note: Work is still in progress, wiki is incomplete**

`Avr-dallas1820` is a **C** library for AVR microcontrollers to control DS1820 temperature sensors.
It's pretty simple to use and should work with most of AVR family devices.
Below you'll find description of functions and code snippets, have fun!

![DS1820](http://i00.i.aliimg.com/wsphoto/v0/559087866/10PCS-X-100-New-DALLAS-DS18S20-font-b-DS1820-b-font-font-b-Temperature-b-font.jpg)<br>*DS1820 temperature sensor*

## Adding to project
Whole library contains 4 files:
 - `OneWire.c` - contains OneWire communication protocol related things
 - `OneWire.h` - OneWire function prototypes etc.
 - `Dallas1820.c` - contains stuff for using DS1820 sensor
 - `Dallas1820.h` - Dallas1820 function prototypes and other boring things

You need to add `*.c` files to project and include `*.h` files in your main file using `#include` directive.
It should look like this:
```c
#include "Dallas1820/Dallas1820.h"
```

## Wiring
Basic wiring is really, really simple: <br><br>
![Basic wiring](http://i.imgur.com/40N8lFl.png)
For testing you can use breadboard, AVR, two resistors, and couple of wires.

## Sample code
Using this library shouldn't be a problem for anyone, because of its simplicity.
Below you can find code example for reading ROM and Temperature from sensor.
```c
#include <avr/io.h>
#include <util/delay.h>
#include <stdio.h>

#include "uart.h"
#include "../include/ds1820.h"

char txt[80];
OnewireConf thermo = { &DDRB, &PORTB, &PINB, ( 1 << 0 ), 0, { 0 } };

int main( )
{
	uartInit( 9600 );

	while ( 1 )
	{
		//Read temperature
		ds1820request( &thermo );
		sprintf( txt, "raw: %d\n", ds18b20read( &thermo ) );
		uartSend( txt );

		//Delay
		_delay_ms( 1000 );
	}

	return 0;
}
```
Above code step by step:
 - Create variable with sensor configuration (Direction register, output register, input register, mask, etc.)
 - In loop:
  - Begin temperature conversion.
  - Use data
  - Wait 1s


###Specification
For more technical specification visit [this wiki page](https://github.com/Jacajack/avr-dallas1820/wiki/Specification).
