##In-Memory Setup

To create a ramdisk execute the following commands:
~~~
sudo mkdir /media/ramdisk #or where you want to mount your ramdisk
sudo chown postgres /media/ramdisk
sudo mount -t tmpfs -o size=3000M none /media/ramdisk
~~~

#REST COMING SOON!!