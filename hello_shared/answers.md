# Questions

❓ Which compiler option produces position-independent code, and why is it used for shared-library objects?

**`fPIC` compiler option is used to generate machine code that is not dependant to be located at a specific address to work. This is suitable
to be used for creating shared libraries since they are loaded in different memory locations in different processes.**

❓ Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

**Because it depends on the target against the toolchain builds. A cross-compilation toolchain will compile a executable against a target different than the host. In that case the program can´t
run on the host**

- Which `NEEDED` entry in `hello` records its dependency on your library?

**The NEEDED entry for libmessage.so records that hello depends 
on the shared library on runtime.**

```bash

root@4b6baba562c1:/workspace# export CROSS_COMPILE=aarch64-linux-
root@4b6baba562c1:/workspace# echo $CROSS_COMPILE
aarch64-linux-
root@4b6baba562c1:/workspace# ${CROSS_COMPILE}readelf -d hello

Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
 0x000000000000000c (INIT)               0x5f8

```

- Where is `print_message` undefined, and where is it defined?

**It is undefined on `hello` and defined on `libmessage.so`**

```bash
root@4b6baba562c1:/workspace# ${CROSS_COMPILE}readelf --dyn-syms --wide hello libmessage.so

File: hello

Symbol table '.dynsym' contains 10 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

File: libmessage.so

Symbol table '.dynsym' contains 9 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     7: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND printf@GLIBC_2.17 (2)
     8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message

```

- Which library supplies the C output routine used by `message.c`?

It is provided by `libc.so.6` shared library and is needed by `libmessage.so` which looks for it at runtime:

```bash
root@4b6baba562c1:/workspace# ${CROSS_COMPILE}readelf -d hello

Dynamic section at offset 0xda8 contains 28 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]

```

- How will the **runtime dynamic loader** find `libmessage.so` after the two files are copied to another machine?

This is resolved by setting the linker flags on the `$TARGET` rule:

```make
TARGET_LDFLAGS = $(LDFLAGS) -L. -Wl,-rpath,'$$ORIGIN'

$(TARGET): $(TARGET_OBJS) $(SHARED_LIB)
	$(CC) $(TARGET_LDFLAGS) -o $@ $(TARGET_OBJS) $(TARGET_LDLIBS)

```

The dynamic loader reads `NEEDED` to learn which library to load and
uses `RPATH` to see where to look.

The linker flags `-Wl,-rpath,'$ORIGIN'` tells gcc to pass:
`-rpath,$ORIGIN` to the linker, which adds the executable
path of `hello` to the dynamic loader's search path. This tells the loader to
search  for libraries in the path were the executable is. Since
`$ORIGIN` is resolved at runtime both the executable and the library
can be moved together and the dependencies will be resolved.




