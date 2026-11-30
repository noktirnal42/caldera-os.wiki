# Writing a program
User programs are single C files in `user/` using the small libc (`user/libc.h`) and the system-call wrappers in `user/caldera.h` (`sys_open`, `sys_read`, `sys_write`, `sys_spawn`, `sys_socket`, ...). The ABI (syscall numbers, error codes, flags) is `kernel/abi.h`.

```c
#include "libc.h"
int main(int argc, char **argv) {
    printf("hello %s\n", argc > 1 ? argv[1] : "world");
    return 0;
}
```
Add the program name to the lists in `tools/build-user.sh`, `tools/make-virtio-fs-disk.sh` and `tools/build-arm64.sh`, rebuild, and run it from the shell as `hello`. Programs get only the rights their parent passes down (`CALDERA_CAP_*`); the shell passes `NET` and `SPAWN`.
