###Function list

#### - OneWire functions

|Function name                 |Description                                                       |
|------------------------------|:----------------------------------------------------------------:|
|`onewireInit()`               |Initialize OneWire bus for data transmission                      |
|`onewireWrite()`              |Write single bit to OneWire bus                                   |
|`onewireRead()`               |Read single bit from OneWire bus                                  |
|`onewireWriteByte()`          |Write whole byte to OneWire bus                                   |
|`onewireReadByte()`           |Read whole byte from OneWire bus                                  |

#### - Dallas1820 functions

|Function name                 |Description                                                                  |
|------------------------------|:---------------------------------------------------------------------------:|
|`ds1820Request()`         |Start temperature conversion request                                         |
|`ds18b20Read()`           |Read temperature from DS18B20 on given pin (No ROM matching)                 | 
|`ds18b20MatchRead()`      |Read temperature from DS18B20 on given pin (With ROM matching<sup>1</sup>)   |
|`ds18b20ArrayMatchRead()` |Read temperature from DS18B20 on given pin (With ROM matching<sup>2</sup>)   |
|`ds1820ReadROM()`         |Read DS1820 ROM address to given configuration struct                        |
|`ds1820ReadROMArray()`    |Read DS1820 ROM address to given array pointer                               |
|`ds18b20ToCelcius()`      |Convert temperature from DS1820 integer to Celcius degrees                   |
|`ds1820Verify()`          |Verify if temperature was read correctly                                     |
|`ds1820Config()`          |Write DS1820 internal configuration, or thermostat trigger values            |
|`ds1820CRC8()`            |Calculate CRC8 from given data pointer                                       |

<sup>1</sup> - You need to write ROM to configuration struct before<br>
<sup>2</sup> - You need to specify pointer to ROM stored in array<br>

**Note: Some function names contain "18*B*20" instead of "1820". That means there is possibility they *won't* work with DS1820, and will only work with newer version - DS18B20**

<hr>

### OneWireConfiguration

`OneWireConfiguration` type is used to store information like pointers to I/O ports and ROM, here's definition:

```c
typedef struct OnewireConf
{
    volatile uint8_t *portDirection; //Pointer to DDR register
    volatile uint8_t *port; //Pointer to PORT register
    volatile uint8_t *portInput; //Pointer to PIN register
    unsigned char mask; //Port mask
    unsigned char flags; //Additional configuration flags for fututre use

    unsigned char rom[8]; //ROM address

} OnewireConf;
```

Later You can set values of this type variables like this:
```c
{ &DDRC, &PORTC, &PINC, ( 1 << 0 ), 0, { 0 } }
```

Members meaning:

|Member number|Byte function                                                                  |
|:-----------:|:-----------------------------------------------------------------------------:|
|0            |Port direction register pointer (`volatile uint8_t`)                           |
|1            |Port output register pointer (`volatile uint8_t`)                              |
|2            |Port input register pointer (`volatile uint8_t`)                               |
|3            |8-bit mask (1 means pin on which DS1820 is connected) (`unsigned char`)        |
|4            |Flags, not used yet (`unsigned char`)                                          |
|5            |8 bytes of ROM addres (`unsigned char [8]`)                                    |

<hr>

### Errors returned by function

|Error value|Error meaning                                                                    |
|:---------:|---------------------------------------------------------------------------------|
|0          |No error, everything is fine                                                     |
|1          |CRC8 error, check whether more DS1820 sensors are connected to the same pin      |
|2          |Communication error, no connection, check Your wiring                            |
|3          |Only zeros received, check pull-up resistor on OneWire bus                       |                          