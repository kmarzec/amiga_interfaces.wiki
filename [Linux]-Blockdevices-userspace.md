# Mount file as a blockdevice for testing

dd if=/dev/zero of=~/test.bin count=1000k ==> create an empty file size ~512Mb

losetup /dev/loop0 test.bin ===> connect 0 loopback device to the file

cfdisk or fdisk /dev/loop0 ==> create the partition, tired with only one, I don't know what if you like more than one...

mkfs.ext2 or whatever u like ==> create the fs on the partition

mount /dev/loop0 /mnt/test ==> mount to the test directory…


# Query blockdevice parameters

sudo blockdev --getsize64 /dev/sda -> returns size in bytes.

sudo blockdev --getsize /dev/sda -> returns size in sectors.

sudo fdisk -l /dev/sda
