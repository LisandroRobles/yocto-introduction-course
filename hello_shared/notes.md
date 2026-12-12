# Toolchain

- Docker environment
- Bootlin cross compile toolchain:`aarch64--glibc--stable-2024.05-1`
- Compiler: `aarch64-linux-gcc`
- Readelf: `aarch64-linux-readelf`

# Docker environment

The docker container resolve the `CROOS_COMPILE` parameter and
adds the toolchain to `PATH`

```bash
ENV PATH="/opt/${BOOTLIN_TOOLCHAIN}/bin:${PATH}"
ENV CROSS_COMPILE=aarch64-linux-
```

All the tasks of this homework are executed inside the docker environment.

# Build commands

To run the container:

```bash
cd hello-shared/
docker compose up -d
docker compose exec bash
```

From inside the container:

```bash
{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
   "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make inspect
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

# Test on target 

Since I have a Raspberry Pi 5 I tested the code in that platform.

From outside the host side:

```bash
cd hello-shared/
scp libmessage.so lrobles@rpi5-lr.local:/home/lrobles
scp hello lrobles@rpi5-lr.local:/home/lrobles
ssh lrobles@rpi5-lr.local

lrobles@rpi5-lr.local's password: 
Linux rpi5-lr 6.18.65+rpt-rpi-2712 #1 SMP PREEMPT Debian 1:6.18.65-1+rpt1 (2026-11-27) aarch64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Fri Dec 11 23:04:24 2026 from 192.168.1.13

```

When running from the target:

```bash
lrobles@rpi5-lr:~ $ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  hello  libmessage.so
lrobles@rpi5-lr:~ $ ./hello
Segmentation fault
```

## Solution

Solution: The Raspberry Pi 5 kernel has a page size/memory alignment
of 16KB where the generated binaries have 4KB alignment

On the Raspberry Pi 5:

```bash
lrobles@rpi5-lr:~ $ getconf PAGESIZE
16384
```

From inside the container:

```bash
$ aarch64-linux-readelf -lW hello libmessage.so | grep LOAD
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x0008d4 0x0008d4 R E 0x1000
  LOAD           0x000d60 0x0000000000001d60 0x0000000000001d60 0x0002b0 0x0002b8 RW  0x1000
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x0006d8 0x0006d8 R E 0x1000
  LOAD           0x000d98 0x0000000000001d98 0x0000000000001d98 0x000270 0x000278 RW  0x1000
```

The segments are 4KB aligned.

The solution is to modify the linker flags included in the
makefile:

```bash
LDFLAGS += -Wl,-z,max-page-size=0x4000
```

This flags instruct the linker that each loadable segment of the
generated ELF files has offset and virtual address that are 16KB
aligned

```bash

$ aarch64-linux-readelf -lW hello libmessage.so | grep LOAD
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x0008d4 0x0008d4 R E 0x4000
  LOAD           0x003d60 0x0000000000007d60 0x0000000000007d60 0x0002b0 0x0002b8 RW  0x4000
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x0006d8 0x0006d8 R E 0x4000
  LOAD           0x003d98 0x0000000000007d98 0x0000000000007d98 0x000270 0x000278 RW  0x4000
```

With this change it runs succesfully on the target:

```bash
lrobles@rpi5-lr:~ $ ./hello
Hello from a shared library!
```









