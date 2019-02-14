## Running daq on bmxdaq1 and bmxdaq2

We start DAQ separately, on both machines inside the screen environment.

To get there, type the following as the user `bmx`:

```
[bmx@bmxdaq1 ~]$ screen -r
```
From this screen `C-A d` will take you back to the normal terminal. If no screen is running, please start one with just `screen`. If `daq.out` is not running you start it with:
```
[bmx@bmxdaq1 daq]$ ./daq.out default.ini

```

### Basic system health.
Running `daq.out` will display a continous stream of health messages.
The most important to look for is `gpu_fail`:

```
 Sample number=8272850, gpu_fail=5, Cycle 0.008518s (< 0.030504s), KeyPass: 0
```

`gpu_fail` counts how many time the GPU couldn't cope with the hose of data and gave up by dropping a sample. This number will usually rise from zero to anything like 0 to 20 on the startup, as the things settle but it *should not be increasing in time*. If it is, something is not right.

The second number to look at is rate number:
```
Measured dt for card 11511: 30.456681 ms, rate=1101.710080 MHz
Measured dt for card 11510: 30.448928 ms, rate=1101.990528 MHz
```
This shows the effective sampling rate as measured by the onboard clock. Again, it will jump around a little, but shouldn't be radically different from 1.1GSs which we are running our digitizer on.

The third number is the ringbuffer fill:
```
Ringbuffer:  Card 1: 028   Card 2:  028 Fill: 100 
```
The full ringbuffer (Fill number is 100%) means we can dump the past 2 second of data. This is less crucial, but the system has been designed that this should be possible and number dropping below 100 indicates that something is not quite right, although less fatal then `gpu_fail` parameter.


### Commanding input

Different keys do different things. 

On the captain node (bmxdaq1) you can enable Key passing, by pressing ~ sufficient number of times. This is as dumb as it sounds, any keypass pressed on bmxdaq1 will be passed to bmxdaq2 as if pressed on that computer at exactly the same time. The display will show this as enabled in the first line:
```
Sample number=8287290, gpu_fail=5, Cycle 0.010519s (< 0.030504s), KeyPass: 1
```
You should open the bmxdaq2 and check out the magic that happens if you press keys like W or X. Note that keypass need to be enabled (and will show as enabled) only on bmxdaq1. 

To start data saving, press W, to stop it, press X. Enabling keypass will synchronize this to withing on 30ms sample between two machines.

Pressing D will dump the full ring buffer. This will be a massive file containing full two seconds of all data.

Pressing C will start the calibration loop. You don't want to be saving data for that.  Calibration will run for 200 samples and if successful, the display will change to something like:
```
DCal: OK: 200/200  Val -0.008565 +- 0.000086ms Applied delay: 0B+0S 0B+9421S
```
This means we are delaying the card #2 for 0 blocks and 9421 samples. This looks good, because value has a very small error, ie.. each of the 200 calibrations was consistent. Press C again to recalibrate based with this as a first guess.
Now you we get something like:
```
DCal: OK: 200/200  Val 0.000006 +- 0.000093ms Applied delay: 0B+0S 0B+9414S
```
It has changed minimally but 10 samples. This is good, pretty stable. Up to 100 samples each way is good.

### The total start up procedure

The total procedure is this as follows:
 * start daq on bmxdaq1 and bmxdaq2
 * On bmxdaq1 press ~ until keypass is enabled (for the first time it seems you need two presses for reasons I don't understand0
 * On bmxdaq1 press C to calibrate both (keypass will pass it to bmxdaq2 and you should see calibration happening there). In most cases you will see a delay of some 8000-10000 samples on card #2.
 * On bmxdaq1 press C again to confirm calibration. Numbers should be stable.
 * On bmxdaq1 press W to enable writing. You should see both machines starting to dump data.

### The fiddle with something procedure

When you just want to fiddle with something on the system:
 * Use `screen -r` to open screen of daq1.
 * Make sure keypassing is enabled.
 * Use X to stop writing
 * Do whatever you wanted to do.
 * Re-enable writing when leaving by pressing W.
 * Exit screen
