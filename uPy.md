MCP23017 Datasheet:  https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP23017-Data-Sheet-DS20001952.pdf

MoBoCo board: https://kicanvas.org/?github=https%3A%2F%2Fgithub.com%2Fanfroholic%2FMoBoControl%2Fblob%2Fmain%2Fcad%2FMoBoControl.kicad_sch

Pi Setup:
```
pig@raspberrypi:~ $ tail /boot/firmware/config.txt
[all]
dtoverlay=gpio-led,gpio=24,label=sshd
dtoverlay=i2c-gpio,i2c_gpio_sda=27,i2c_gpio_scl=17
```
```
sudo modprobe i2c-dev
```

GPIO the LED on when sshd is loaded (might not accept connections right away):

```
ExecStart=/bin/sh -c "/usr/bin/echo 1 > /sys/class/leds/sshd/brightness"
```

```
# pip install smbus

>>> from smbus import SMBus
>>> i2cbus = SMBus(11)

# write_byte_data(addr, cmd, val)

>>> i2cbus.read_byte_data(0x20, 0x12)
0
>>> i2cbus.write_byte_data(0x20, 0x12, 0x40)
>>> i2cbus.write_byte_data(0x20, 0x12, 0x0)
```
Set all 8 of bank B to output (0=output, 1=input)
```
i2cset -y 11 0x20 0x01 0x00 b
```
Set all 8 to On:
`i2cset -y 11 0x20 0x13 0xff b`

Set bit 1 On: `i2cset -y 11 0x20 0x13 0x01 b`
Set bit 2 On: `i2cset -y 11 0x20 0x13 0x02 b`

>>> i2cbus.write_byte_data(0x20, 0x1, 0x0)
>>> i2cbus.write_byte_data(0x20, 0x13, 0xFF)

>>> # write_byte_data(addr, cmd, val)
>>> i2cbus.write_byte_data(0x20, 0x12, 0x40)
>>> i2cbus.write_byte_data(0x20, 0x1, 0x0)
>>> i2cbus.write_byte_data(0x20, 0x13, 0xFF)
>>> i2cbus.write_byte_data(0x20, 0x0, 0x0)
>>> i2cbus.write_byte_data(0x20, 0x12, 0xFF)
