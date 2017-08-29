Welcome to the lkl-linux SMP prototype wiki!

This is a try of enable SMP support in LKL and at early stage (buggy and similar performance with UP).

# Supported platform and features

1. x86_64 is only supported platform so far, ARM64 is planned.
2. I disabled file systems and NLS_* components for a while too.

# Build LKL/SMP prototype

    $ make -C tools/lkl hijack

It is same as standard LKL building process, but you need to execute below commands before using hijack shared library:

    ld -r -o tools/lkl/vmlinux-lkl.o init/built-in.o --start-group \
	usr/built-in.o arch/lkl/kernel/built-in.o arch/lkl/mm/built-in.o \
	kernel/built-in.o certs/built-in.o mm/built-in.o fs/built-in.o ipc/built-in.o \
	security/built-in.o crypto/built-in.o block/built-in.o lib/lib.a lib/built-in.o \
	drivers/built-in.o sound/built-in.o firmware/built-in.o net/built-in.o virt/built-in.o \
	--end-group .tmp_kallsyms2.o
    objcopy -R .eh_frame -R .syscall_defs \
	-Glkl_start_kernel -Glkl_sys_halt -Glkl_syscall -Glkl_trigger_irq -Glkl_get_free_irq\
	-Glkl_put_irq -Glkl_is_running -Gjiffies_64 \
	tools/lkl/vmlinux-lkl.o tools/lkl/vmlinux-lkl-X.o
    ld -T arch/lkl/kernel/lkl.lds -shared -z combreloc --build-id -o tools/lkl/libvmlinux.so tools/lkl/vmlinux-lkl-X.o