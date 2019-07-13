Welcome to the msp430-experiments wiki!
### Burning your executable (.elf) from ubuntu machine on to MSP430
1. Check if the msp430 is connected to your PC.
```
lsusb
```
One of the output should have something like this _Texas Instruments, Inc. **eZ430** Development Tool_.

2. Open mspdebug (_debugger for msp430_) on your terminal 
```
sudo mspdebug rf2500
```

3. Burning the executable; Run the following inside the debugger
```
prog main.elf
```
Here my **.elf** file is present in the current directory, if not you may have to mention the relative path.

4. Running the executable; Run the following inside the debugger
```
run
```
![Example msp430 debug output](https://github.com/csbenk/msp430-experiments/blob/master/images/1.png)