pig@raspberrypi:~ $ tail /boot/firmware/config.txt
[all]
dtoverlay=gpio-led,gpio=24,label=sshd
dtoverlay=i2c-gpio,i2c_gpio_sda=27,i2c_gpio_scl=17

ExecStart=/bin/sh -c "/usr/bin/echo 1 > /sys/class/leds/sshd/brightness"


$ pip install smbus

```
# pip install smbus

>>> i2cbus.read_byte_data(0x20, 0x12)
0
>>> i2cbus.write_byte_data(0x20, 0x12, 0x40)
>>> i2cbus.write_byte_data(0x20, 0x12, 0x0)
```

