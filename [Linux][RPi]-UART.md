# Default mapping

/dev/ttyAMA0 -> Bluetooth

/dev/ttyS0 -> GPIO serial port.

ls -lh /dev/serial* 

# Enable UART

/boot/config.txt:

Make sure exists: enable_uart=1

remove: console=serial0,115200

sudo systemctl stop serial-getty@ttyS0.service

sudo systemctl disable serial-getty@ttyS0.service

# Enable HW UART

sudo nano /boot/config.txt

dtoverlay=pi3-disable-bt

# Set baud rate

stty -F /dev/serial0 9600
