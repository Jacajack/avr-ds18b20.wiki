The library contains a makefile. In order to run it, two values must be specified - µC type (`MCU`) and clock frequency (`F_CPU`).

```
make MCU=atmega328p F_CPU=16000000U
```

Makefile creates `obj` and `lib` directories - there you will find object files and static library files to add to your project.

