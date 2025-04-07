MCP23017 Datasheet:  https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP23017-Data-Sheet-DS20001952.pdf

MoBoCo board: https://kicanvas.org/?github=https%3A%2F%2Fgithub.com%2Fanfroholic%2FMoBoControl%2Fblob%2Fmain%2Fcad%2FMoBoControl.kicad_sch

Pi Setup: 
 * gpio-led is for switching things on/off, like an LED.
 * i2c-gpio is for bit banging i2c protocol (because we are using the pi's hardware i2c for something else)
```
pig@raspberrypi:~ $ tail /boot/firmware/config.txt
[all]
dtoverlay=gpio-led,gpio=24,label=sshd
dtoverlay=i2c-gpio,i2c_gpio_sda=27,i2c_gpio_scl=17
```
```
sudo modprobe i2c-dev
```
(now added to /etc/modules) 

systemd ... GPIO the LED on when sshd is loaded (might not accept connections right away):

```
ExecStart=/bin/sh -c "/usr/bin/echo 1 > /sys/class/leds/sshd/brightness"
```

# Close the power switch
(don't forget to open it or the PS will turn off after 5 seconds.)

 * E_GPA6 (0 index) is the IO Expander pin, bank A (of A and B).
 * bit 7 (1 index): 0b01000000 = 0x40 = 64

```
# pip install smbus # (maybe?) apt-get install python3-smbus
>>> from smbus import SMBus
>>> i2cbus = SMBus(11)

# write_byte_data(addr, cmd, val)

>>> i2cbus.read_byte_data(0x20, 0x12)
0
>>> i2cbus.write_byte_data(0x20, 0x12, 0x40)  # PWR switch closed 
>>> i2cbus.write_byte_data(0x20, 0x12, 0x0)   # PWR switch open 
```

Same thing using i2cset command:

Set all 8 of bank B to output (0=output, 1=input)

Usage: i2cset [-f] [-y] [-m MASK] [-r] [-a] I2CBUS CHIP-ADDRESS DATA-ADDRESS [VALUE] ... [MODE]

```
I2CBUS: 11
CHIP-ADDRESS: 0x20
DATA-ADDRESS: 0x01 (1 for B. bank 0:A, 1:B)
VALUE: 0b00000000  (each of the 8 lines is output)
```
```
i2cset -y 11 0x20 0x01 0x00 b
```
Set all 8 to On:
`i2cset -y 11 0x20 0x13 0xff b`

Set bit 1 On: `i2cset -y 11 0x20 0x13 0x01 b`
Set bit 2 On: `i2cset -y 11 0x20 0x13 0x02 b`

Python stuff I felt like saving, not sure why.

```
>>> i2cbus.write_byte_data(0x20, 0x1, 0x0)
>>> i2cbus.write_byte_data(0x20, 0x13, 0xFF)

>>> # write_byte_data(addr, cmd, val)
>>> i2cbus.write_byte_data(0x20, 0x12, 0x40)
>>> i2cbus.write_byte_data(0x20, 0x1, 0x0)
>>> i2cbus.write_byte_data(0x20, 0x13, 0xFF)
>>> i2cbus.write_byte_data(0x20, 0x0, 0x0)
>>> i2cbus.write_byte_data(0x20, 0x12, 0xFF)
```