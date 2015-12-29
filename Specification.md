###Function list

#### - OneWire functions

|Function name                 |Description                                                       |
|------------------------------|:----------------------------------------------------------------:|
|`OneWireInit()`               |Initialize OneWire bus for data transmission                      |
|`OneWireWrite()`              |Write single bit to OneWire bus                                   |
|`OneWiteRead()`               |Read single bit from OneWire bus                                  |
|`OneWireWriteByte()`          |Write whole byte to OneWire bus                                   |
|`OneWireReadByte()`           |Read whole byte from OneWire bus                                  |

#### - Dallas1820 functions

|Function name                 |Description                                                                  |
|------------------------------|:---------------------------------------------------------------------------:|
|`Dallas1820Request()`         |Start temperature conversion request                                         |
|`Dallas18B20Read()`           |Read temperature from DS18B20 on given pin (No ROM matching)                 | 
|`Dallas18B20MatchRead()`      |Read temperature from DS18B20 on given pin (With ROM matching<sup>1</sup>)   |
|`Dallas18B20ArrayMatchRead()` |Read temperature from DS18B20 on given pin (With ROM matching<sup>2</sup>)   |
|`Dallas1820ReadROM()`         |Read DS1820 ROM address to given configuration struct                        |
|`Dallas1820ReadROMArray()`    |Read DS1820 ROM address to given array pointer                               |
|`Dallas18B20ToCelcius()`      |Convert temperature from DS1820 integer to Celcius degrees                   |
|`Dallas1820VerifyResponse()`  |Verify if temperature was read correctly                                     |
|`Dallas1820Config()`          |Write DS1820 internal configuration, or thermostat trigger values            |
|`Dallas1820CRC8()`            |Calculate CRC8 from given data pointer                                       |

<sup>1</sup> - You need to write ROM to configuration struct before<br>
<sup>2</sup> - You need to specify pointer to ROM stored in array<br>

**Note: Some function names contain "18*B*20" instead of "1820". That means there is possibility they *won't* work with DS1820, and will only work with newer version - DS18B20**

###Types information

#### - OneWireConfiguration
`OneWireConfiguration` type is used to store information like pointers to I/O ports and ROM, here's definition:

```c
typedef struct OneWireConfiguration
{
    volatile uint8_t *PortDirection; //Pointer to DDR register
    volatile uint8_t *Port; //Pointer to PORT register
    volatile uint8_t *PortInput; //Pointer to PIN register
    unsigned char Mask; //Port mask
    unsigned char Flags; //Additional configuration flags for fututre use

    unsigned char ROM[8]; //ROM address

} OneWireConfiguration;
```

Later You can set values of this type variables like this:
```c
{ &DDRC, &PORTC, &PINC, ( 1 << 0 ), 0, { 0, 0, 0, 0, 0, 0, 0, 0 } }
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

### Errors returned by function

|Error value|Error meaning                                                                    |
|:---------:|---------------------------------------------------------------------------------|
|0          |No error, everything is fine                                                     |
|1          |CRC8 error, check whether more DS1820 sensors are connected to the same pin      |
|2          |Communication error, no connection, check Your wiring                            |
|3          |Only zeros received, check pull-up resistor on OneWire bus                       |                          