# itunes-windows-vm

QEMU/KVM Windows VM for iTunes on Linux, with Apple USB passthrough.

## Use
```
./windows-vm.sh path/to/windows.iso   # first install
./windows-vm.sh                       # boot installed VM
```
Creates a 60G `windows.qcow2` next to the script. Shares `~/Music` (or `$SHARE`) as `\\\\10.0.2.4\\qemu` in Windows. Needs KVM and QEMU with Samba.
