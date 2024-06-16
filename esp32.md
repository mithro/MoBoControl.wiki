# Setup

 * https://micropython.org/download/ESP32_GENERIC/
 * https://pypi.org/project/adafruit-ampy/
 * https://github.com/espressif/esptool

``` 
python3 -m venv ~/.virtualenvs/moboco --system-site-packages --upgrade-deps
. ~/.virtualenvs/moboco/bin/activate
pip install esptool adafruit-ampy

mkdir cache
cd cache
wget -N https://micropython.org/resources/firmware/ESP32_GENERIC-20240602-v1.23.0.bin
cd ..
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 460800 write_flash -z 0x1000 cache/ESP32_GENERIC-20240602-v1.23.0.bin

from machine import UART
uart = UART(1, baudrate=115200, tx=13, rx=35, bits=8, parity=None, stop=1, invert=UART.INV_RX )
while True: uart.read()
uart.write(b'ghi')







```