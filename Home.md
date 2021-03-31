[Table of Contents](https://github.com/linux-3ds/arm9linuxfw/wiki/Table-of-Contents)

# How to build

### Install dependencies

```sh
$ sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi
```

### Fetch sources

```sh
$ git clone https://github.com/linux-3ds/arm9linuxfw.git
```

### Build

```sh
$ cd arm9linuxfw
$ make
```

### Put on SD Card

Place the `arm9linuxfw.bin` on the sdcard under `linux/`

example:
```sh
$ cp arm9linuxfw.bin /media/nick/6332-3234/linux/.
```