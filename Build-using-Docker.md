1. Clone repository

```
git clone https://github.com/linux-3ds/arm9linuxfw && cd arm9linuxfw
```

2. Build image

```
docker build -t linux-3ds/arm9linuxfw .
```

3. Start build

```
docker run -it -v "$PWD":/arm9linuxfw linux-3ds/arm9linuxfw make
```

4. Copy `arm9linuxfw.bin` to /linux/

5. Clean and pull updates

```
docker run -it -v "$PWD":/arm9linuxfw linux-3ds/arm9linuxfw make clean && git pull
```