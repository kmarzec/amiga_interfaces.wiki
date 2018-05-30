# Enable:

raspi-config -> enable SPI

# Test program:

wget https://casper.berkeley.edu/svn/trunk/roach/sw/linux/Documentation/spi/spidev_test.c

gcc spidev_test.c -o spidev_test

./spidev_test -D /dev/spidev0.0 -s 2000000

# Chip select

The CE0 pin on the RPi is mapped to the "/dev/spidev0.0" entry in the "/dev" directory. So to access that particular device simply open() "/dev/spidev0.0" , initialize it and start reading and writing.
