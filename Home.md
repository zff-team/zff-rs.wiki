zff-rs is the rust implementation for the zff file format.
The upcoming version 3 was released for testing purposes as the current version.

## Preliminary notes
The following instructions are primarily intended for Linux users. Basically, the steps below should also work under Windows, at least in large parts - but there may be some differences (e.g. as far as I know, there is no /dev/sda under Windows 😅).

## Install the toolsuite
First, we will take a look at three tools, to dump an example dd file into a zff container and analyze & mount this container.

You have several options to do this, but in this tutorial we’ll prefer the more generic option to install the tool via cargo.

### Installation via cargo

To install cargo (and an appropriate rust compiler) you should follow the instruction at https://rustup.rs (don’t forget to set your PATH variable at the end 😉).

After the installation of cargo / rust you can install the appropriate tools by using the following commands:
```cargo install zffacquire@2.0.0-rc.1 zffmount@2.0.0-rc.1 zffanalyze```

## Dump a physical drive
For this example we imagine that we have an usb drive inserted into our computer (assigned to /dev/sdb).

For our first dump, we’ll just use a minimal option set of zffacquire:

```zffacquire physical -i /dev/sdb -o /my_dumps/usb_stick```

 After zffacquire is finished, you can find the new zff-container at ```/my_dumps/usb_stick.z01```.

 ### Alternative: dump the disk with more options set

 Of course, you can use some more options to create a more meaningful and individualized container: 
 ```zffacquire physical -D "My first zff container" -c "Case_001" -x "ph0llux" -e "1.1.1" -d blake2b512 -l 1 -i /dev/sdb -o /my_dumps/usb_stick```

## Mount the container
To verify if the dumping was successful, we’ll mount the appropriate zff container. To do this, we should first create a directory to mount to: ```mkdir /tmp/my_mountpoint``` and then we can use zffmount to mount your container: ```zffmount -i /my_dumps/usb_stick.z01 -m /tmp/my_mountpoint```

You can simply close zffmount by using ```CTRL+C```.