###Function list

####OneWire functions

|Function name                 |Description                                                       |
|------------------------------|:----------------------------------------------------------------:|
|`OneWireInit( )`              |Initialize OneWire bus for data transmission                      |
|`OneWireWrite( )`             |Write single bit to OneWire bus                                   |
|`OneWiteRead( )`              |Read single bit from OneWire bus                                  |
|`OneWireWriteByte( )`         |Write whole byte to OneWire bus                                   |
|`OneWireReadByte( )`          |Read whole byte from OneWire bus                                  |

####Dallas1820 functions

|Function name                 |Description                                                       |
|------------------------------|:----------------------------------------------------------------:|
|`Dallas1820Request( )`        |Start temperature conversion request                              |
|`Dallas18B20Read( )`          |Read temperature from DS18B20 on given pin (No ROM matching)      | 
|`Dallas18B20MatchRead( )`     |Read temperature from DS18B20 on given pin (With ROM matching*)   |
|`Dallas18B20ArrayMatchRead( )`|Read temperature from DS18B20 on given pin (With ROM matching**)  |
|`Dallas1820ReadROM( )`        |Read DS1820 ROM address to given configuration struct             |
|`Dallas1820ReadROMArray( )`   |Read DS1820 ROM address to given array pointer                    |
|`Dallas18B20ToCelcius( )`     |Convert temperature from DS1820 integer to Celcius degrees        |
|`Dallas1820Config( )`         |Write DS1820 internal configuration, or thermostat trigger values |
|`Dallas1820CRC8( )`           |Calculate CRC8 from given data pointer                            |



###Types information
