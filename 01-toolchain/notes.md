### 2. Describe the build in a Makefile

❓ Which compiler option produces position-independent code, and why is it used for shared-library objects?


```bash
-fPIC is used for the position-independent code,
-shared is used to create the shared library
```

---

### 3. Cross-compile and verify the architecture

```bash
file hello

hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
```

```bash
file libmessage.so

libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

❓ Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

```text
the host machine architecture is x86_64 processor, while the executable is compiled for aarch64 architecture
```
---

### 4. Inspect the dynamic linkage

- Which NEEDED entry in hello records its dependency on your library?
```bash
aarch64-linux-readelf -d hello | grep NEEDED

0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

- Where is `print_message` undefined, and where is it defined?
```text
It is defined inside libmessage.so

It is undefined inside the executable (hello) and will be resolved at runtime by the dynamic linker from libmessage.so
```
```bash
aarch64-linux-readelf -s hello | grep -E "print_message"

 6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message


aarch64-linux-readelf -s libmessage.so | grep -E "print_message"

 8: 00000000000005b4    32 FUNC    GLOBAL DEFAULT   11 print_message
63: 00000000000005b4    32 FUNC    GLOBAL DEFAULT   11 print_message
```

- Which library supplies the C output routine used by `message.c`?
```text
It is libc
```
```bash
aarch64-linux-nm -u message.o

                 U puts


aarch64-linux-readelf -d libmessage.so | grep NEEDED

0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

- How will the **runtime dynamic loader** find `libmessage.so` after the two files are copied to another machine?

```text
In Makefile:

hello: libmessage.so main.o
    $(CC) libmessage.so main.o -Wl,-rpath,'$$ORIGIN' -o $@

The build recipe for the executable embeds $ORIGIN (a token representing the executable's own directory) into its runtime search path (-rpath). At runtime, the dynamic loader expands $ORIGIN to the folder where hello lives on the new machine and finds libmessage.so right next to it.
```

---

## Emulate execution on QEMU (User-Mode emulation)

QEMU emulation command:

```bash
qemu-aarch64 -L "$(aarch64-linux-gcc -print-sysroot)" ./hello
```

---
