<h1>Test Case Design</h1>
<h2>Case List</h2>
<figure class='table-figure'><table>
<thead>
<tr><th>Case ID</th><th>Domain</th><th>Case Name</th><th>Test Purpose</th></tr></thead>
<tbody><tr><td>1</td><td>sanity</td><td>tdx_enabled</td><td>Check if TDX is enabled in host and guest</td></tr><tr><td>2</td><td>sanity</td><td>tdx_VMX_coexist</td><td>Check whether TDX and VMX guests can co-exist.</td></tr><tr><td>3</td><td>sanity</td><td>tdx_NOEPT</td><td>Check when EPT=no, TDX guest should not be created.</td></tr><tr><td>4</td><td>sanity</td><td>tdx_tsc_config</td><td>Check TSC function in TDX guest</td></tr><tr><td>5</td><td>sanity</td><td>tdx_debugon_nmi</td><td>Check whether TDX guest can boot up with debug=on, and run  &quot;nmi&quot; in qemu monitor.</td></tr><tr><td>6</td><td>sanity</td><td>tdx_debugoff_nmi</td><td>Check whether TDX guest can boot up with debug=off, and run  &quot;nmi&quot; in qemu monitor.</td></tr><tr><td>7</td><td>sanity</td><td>tdx_huge_resource_VM</td><td>Check whether one TDX guest with half cpu and half memory of the platform</td></tr><tr><td>8</td><td>sanity</td><td>tdx_1vcpus_10times</td><td>Check whether 1 vcpu TDX guest can be created 10 times continuously</td></tr><tr><td>9</td><td>sanity</td><td>tdx_4vcpus_1socket_10times</td><td>Check whether 4 vcpu and 1 socket TDX guest can be created 10 times  continuously</td></tr><tr><td>10</td><td>sanity</td><td>tdx_4vcpus_2sockets_5times</td><td>Check whether 4 vcpu and 2 socks TDX guest can be created 5 times  continuously</td></tr><tr><td>11</td><td>sanity</td><td>tdx_2TD_VM</td><td>Check whether 2 TDX guest can be created together</td></tr><tr><td>12</td><td>tdx</td><td>tdx_disabled</td><td>Check if TDX can be disabled on host and guest</td></tr><tr><td>13</td><td>tdx</td><td>tdx_8vcpus</td><td>Check if TDX guest can boot up with 8 vcpus</td></tr><tr><td>14</td><td>tdx</td><td>tdx_NO_TDVF</td><td>Check if TDX guest can boot up with no TDVF</td></tr><tr><td>15</td><td>tdx</td><td>tdx_build_kernel</td><td>Build kernel on TDX guest</td></tr><tr><td>16</td><td>tdx</td><td>tdx_debug_on</td><td>Check whether TDX guest can boot up with debug=on</td></tr><tr><td>17</td><td>tdx</td><td>tdx_debug_off</td><td>Check whether TDX guest can boot up with debug=off</td></tr><tr><td>18</td><td>tdx</td><td>tdx_debugoff_earlyprink</td><td>Check whether TDX guest can boot up with debug=off and  &quot;earlyprintk&quot; appended in guest kernel command line</td></tr><tr><td>19</td><td>tdx</td><td>tdx_hdevents_in5sec</td><td>Collect hardware events via perf during 5 seconds and check  &quot;Performance counter stats&quot;</td></tr><tr><td>20</td><td>tdx</td><td>tdx_VMP_cpu_onoff</td><td>Check TDX guest works when some host cpu off/on</td></tr><tr><td>21</td><td>tdx</td><td>tdx_31guests</td><td>Check whether 31 TD guests can bootup together</td></tr><tr><td>22</td><td>tdx</td><td>tdx_16G_4guests_20times</td><td>Check whether 4 TDX guests with 16G memory can be created, repeat 20  times</td></tr><tr><td>23</td><td>tdx</td><td>tdx_uefi</td><td>Check whether TDX SEAM modules are loaded by UEFI</td></tr><tr><td>24</td><td>tdx</td><td>tdx_cpuoff_pinedVMdown</td><td>Boot TD guest with 64 vcpu, pin the qemu process to a host cpu, offline  the host cpu, no crash on guest and host, kill the VM, repeat 20 times.</td></tr><tr><td>25</td><td>tdx</td><td>tdx_tsc_deadline_enable</td><td>Check if TSC deadline are enabled on TD guests by default</td></tr><tr><td>26</td><td>tdx</td><td>tdx_tsc_deadline_disable</td><td>Check if TSC deadline can be disabled on TD guests by qemu command</td></tr><tr><td>27</td><td>tdx</td><td>tdx_vsock_vm_server</td><td>Check iperf works with vsock: guest as server and host as client</td></tr><tr><td>28</td><td>tdx</td><td>tdx_vsock_vm_client</td><td>Check iperf works with vsock: guest as client and host as server</td></tr></tbody>
</table></figure>
<h2>Qemu Command Reference</h2>
<p><strong>Guest network interface</strong></p>
<ul>
<li>For host without bridge, we use qemu hostfwd(default in test case) </li>
<p></ul></p>
<blockquote><p>-device virtio-net-pci,netdev=nic0
-netdev user,id=nic0,hostfwd=tcp::10022-:22</p>
</blockquote>
</p>Login to VM: ssh -p 10022 user@localhost</p>
<ul>
<br>
<li>For host with bridge(need to setup bridge first)</li>
<p></ul></p>
<blockquote><p>-device virtio-net-pci,netdev=nic0,mac=00:b8:8b:f1:04:56
-netdev tap,id=nic0,br=virbr0,helper=/usr/local/libexec/qemu-bridge-helper,vhost=on</p>
</blockquote>
<p>Don't use the same MAC address for multiple VMs, which will cause MAC/IP conflict</p>
<p>VM can get a normal IP address by cridge, you can check the ip in VM via GUI(vnc) or stdio</p>
<p>Or get IP by mac using arp-scan: arp-scan -l -I virbr0|grep "00:b8:8b:f1:04:56"</p>
<p>Login to VM: ssh $guest_ip<p>
<br>
<p><strong>Guest console in stdio</strong></p>
<blockquote><p>-chardev stdio,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux
-serial chardev:mux </p>
</blockquote>
<p>Login to VM directly in stdio</p>
<br>
<p><strong>Run guest in daemonize(default in test cases)</strong></p>
<blockquote><p>-chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux
-serial chardev:mux
-daemonize</p>
</blockquote>
<h2>Case Details</h2>
<p>Note: Use qemu hostfwd for guest network interface, run guest in daemonize</p>
<h3>TDX Sanity Test</h3>
<h4><strong>Case ID:</strong> 001 tdx_enabled</h4>
<p><strong>Test Purpose:</strong> Check if TDX is enabled in host and guest.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and do the following check.
<br>(1) rdmsr 0xfe --bitfield 15:15    → to check platform supports TDX-SEAM
<br>The expected calue is 1
<br>Note： If get the following error, run &quot;modprobe msr&quot;
<br>rdmsr: open: No such file or directory
<br>(2) grep Y /sys/module/kvm_intel/parameters/tdx    --------- to check if TDX is supported in KVM
<br>Note: If the value is &quot;N&quot;, do &quot;rmmod kvm_intel; modprobe kvm_intel tdx=1&quot; and check again
<br>(3) Check TDX in dmesg
<br>[root@spr-2s5 ~]# dmesg | grep -E &quot;tdx: TDX module|tdx: SEAMRR enabled&quot;
<br>[  97.578273] tdx: TDX module: atributes 0x0, vendor_id 0x8086, major_version 1, minor_version 0, build_date 20230206, build_num 457
<br>[  98.522910] tdx: TDX module initialized.
<br>[root@spr-2s5 ~]# dmesg |grep -E &quot;tdx: Successfully initialized TDX module|tdx: TDX module initialized|tdx: module initialized&quot;
<br>[  98.522910] tdx: TDX module initialized.</li>
<li>Create VM
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>After VM boots up, check tdx_guest on VM.
<br>(1) cat /proc/cpuinfo |grep tdx_guest
<br>(2) ls /dev/tdx_guest</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX feature is enabled in host and guest</p>
<h4><strong>Case ID:</strong> 002 TDX_VMX_coexit</h4>
<p><strong>Test Purpose:</strong> Check whether TDX and VMX guests can co-exist.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>[root@spr-2s5 ~]# dmesg | grep -E &quot;tdx: TDX module|tdx: SEAMRR enabled&quot;
<br>[  97.578273] tdx: TDX module: atributes 0x0, vendor_id 0x8086, major_version 1, minor_version 0, build_date 20230206, build_num 457
<br>[  98.522910] tdx: TDX module initialized.
<br>[root@spr-2s5 ~]# dmesg |grep -E &quot;tdx: Successfully initialized TDX module|tdx: TDX module initialized|tdx: module initialized&quot;
<br>[  98.522910] tdx: TDX module initialized.</li>
<li>Create TDX guest.
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10023-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Create legacy guest.
<br>qemu-system-x86_64  -accel kvm -cpu host  -drive file=centos-9-embargo_intel_next_2.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0,bootindex=0 -m 4096 -monitor pty -smp 1  -cpu host -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<p></ol></p>
<p><strong>Expected Result:</strong> These two guests can boot up successfully.</p>
<h4><strong>Case ID:</strong> 003 TDX_VMX_NOEPT </h4>
<p><strong>Test Purpose:</strong> Check when EPT=no, TDX guest should not be created.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
## dmesg | grep -i tdx
[  3.169957] tdx: TDX initialized.</li>
<li>Disable EPT in KVM.
<br>(1) rmmod kvm_intel
<br>(2) modprobe kvm_intel tdx=1 pt_mode=1 ept=0</li>
<li>Create TDX guest.
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Get the error information.
<br>(1) We get the following qemu output.
<br>qemu-system-x86_64: -accel kvm: vm-type X86_TDX_VM not supported by KVM
<br>(2) We can get more detailed information in dmesg.
<br>dmesg | grep TDX
<br>...
<br>[ 2992.482851] TDX requires mmio caching.  Please enable mmio caching for TDX.</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Fail to create TDX guest when EPT is disabled</p>
<h4><strong>Case ID:</strong> 004 tdx_tsc_config</h4>
<p><strong>Test Purpose:</strong> Check TSC function in TDX guest</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li><p>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</p>
</li>
<li><p>Check TSC value on host
<br>## dmesg | grep -i tsc
<br>[ 0.000000] tsc: Detected 1000.000 MHz processor</p>
</li>
<li><p>Check TSC value on host</p>
<p>(1) Check leaf 0x15 (which is related to TSC)</p>
<p># cpuid -rl 0x15 -1</p>
<p>CPU 0:</p>
<p>  0x00000015 0x00: eax=0x00000001 ebx=0x00000028 ecx=0x017d7840 edx=0x00000000</p>
<p>EAX Fixed 0x1 → 1; EDX Fixed 0x0 → 0x0; ECX Fixed 0x017D7840 → 0x017D7840;
EBX As Configured: This MSR is set by TSC_FREQUENCY in TD-param and can be modified by QEMU tsc-frequency= value.
(2) Calculate TSC value
execute &quot;cpuid | less&quot; and search &quot;Time Stamp Counter&quot; to get below information
Time Stamp Counter/Core Crystal Clock Information (0x15):</p>
<p>   TSC/clock ratio = 40/1                     (40/1 ↔ cpuid EBX/EAX)</p>
<p>   nominal core crystal clock = 25000000 Hz    (25000000Hz ↔ ecx: 0x017d7840)
Host tsc frequency = ECX * EBX / EAX</p>
</li>
<li><p>Create TDX guest
<br>qemu-system-x86_64 -accel kvm -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux  -nodefaults -daemonize -cpu host -smp 1  -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0  -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -bios /usr/local/share/qemu/OVMF.fd</p>
</li>
<li><p>Check TSC value on guest</p>
<p>(1) Check leaf 0x15 (which is related to TSC)</p>
<p># cpuid -rl 0x15 -1</p>
<p>CPU 0:</p>
<p>  0x00000015 0x00: eax=0x00000001 ebx=0x00000028 ecx=0x017d7840 edx=0x00000000</p>
<p>EAX Fixed 0x1 → 1; EDX Fixed 0x0 → 0x0; ECX Fixed 0x017D7840 → 0x017D7840;
Guest tsc frequency = ECX * EBX / EAX
Guest should have the same Guest tsc frequency as the host.</p>
</li>
<li><p>Re-create TDX guest with tsc-frequency=3000000000
<br>qemu-system-x86_64 -accel kvm -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux  -nodefaults -daemonize -cpu host,tsc-freq=3000000000 -smp 1  -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0  -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10023-:22 -bios /usr/local/share/qemu/OVMF.fd</p>
</li>
<li><p>Check TSC value on guest
<br># dmesg | grep -i tsc
<br>[  0.000000] tsc: Detected 3000.000 MHz processor
<br># cpuid | grep -i TSC
<br>   TSC: time stamp counter        = true
<br>   IA32_TSC_ADJUST MSR supported      = false
<br>   TSC/clock ratio = 120/1
<br>   TSC frequency (Hz) = 3000000
<br>   RDTSCP                 = true
<br>   TscInvariant              = false
<br># cpuid -rl 0x15 -1
<br>CPU:
<br>  0x00000015 0x00: eax=0x00000001 ebx=0x00000078 ecx=0x017d7840 edx=0x00000000
<br>Guest tsc frequency = ECX * EBX / EAX
<br>Guest tsc frequency should equal to the configured value 3000000000</p>
</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Without tsc-frequency set, guest should have the same TSC value as the host; when set tsc-frequency, TSC value can be configured successfully for TDX guest.</p>
<h4><strong>Case ID:</strong> 005 tdx_debugon_nmi</h4>
<p><strong>Test Purpose:</strong> Check whether TDX guest can boot up with debug=on, and run &quot;nmi&quot; in qemu monitor.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with -object,tdx-guest,debug=on
<br>qemu-system-x86_64 -accel kvm -monitor pty  -nodefaults -daemonize -cpu host -smp 1  -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0  -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -bios /usr/local/share/qemu/OVMF.fd -monitor telnet:127.0.0.1:45454,nowait,server</li>
<li>Login qemu monitor, and run &quot;nmi&quot;</li>
<br>[root@emr-120485 ~]# telnet 127.0.0.1
<br>Trying 127.0.0.1...
<br>telnet: connect to address 127.0.0.1: Connection refused
<br>[root@emr-120485 ~]# telnet 127.0.0.1 45454
<br>Trying 127.0.0.1...
<br>Connected to 127.0.0.1.
<br>Escape character is '^]'.
<br>QEMU 8.0.0 monitor - type 'help' for more information
<br>(qemu) nmi
<br>Note: ctrl+] to quit qemu monitor, enter "quit" in qemu monitor is to kill qemu process(kill vm)
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest works with &quot;nmi&quot; in qemu monitor with debug=on</p>
<h4><strong>Case ID:</strong> 006 tdx_debugoff_nmi</h4>
<p><strong>Test Purpose:</strong> Check whether TDX guest can boot up with debug=off, and run &quot;nmi&quot; in qemu monitor.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with -object,tdx-guest,debug=off.
<br>qemu-system-x86_64 -accel kvm -monitor pty  -nodefaults -daemonize -cpu host -smp 1  -m 4096 -object tdx-guest,id=tdx,debug=off -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on  -nographic -vga none -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0  -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -bios /usr/local/share/qemu/OVMF.fd -monitor telnet:127.0.0.1:45454,nowait,server</li>
<li>Login qemu monitor, and run &quot;nmi&quot;</li>
<br>[root@emr-120485 ~]# telnet 127.0.0.1
<br>Trying 127.0.0.1...
<br>telnet: connect to address 127.0.0.1: Connection refused
<br>[root@emr-120485 ~]# telnet 127.0.0.1 45454
<br>Trying 127.0.0.1...
<br>Connected to 127.0.0.1.
<br>Escape character is '^]'.
<br>QEMU 8.0.0 monitor - type 'help' for more information
<br>(qemu) nmi
<br>Note: ctrl+] to quit qemu monitor, enter "quit" in qemu monitor is to kill qemu process(kill vm)
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest works with &quot;nmi&quot; in qemu monitor with debug=off</p>
<h4><strong>Case ID:</strong> 007 tdx_huge_resource_VM</h4>
<p><strong>Test Purpose:</strong> Check whether one TDX guest with half cpu and half memory of the platform</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Check cpu number and memory of the platfrom
<br>grep -c processor /proc/cpuinfo
<br>free -h | grep Mem | awk &#39;{print $4}&#39; | awk -FG &#39;{print $1}&#39;</li>
<li>Create TDX guest with half memory and half cpu numbers of the platform.
<br>qemu-system-x86_64 -accel kvm -cpu host -smp 112 -m 121G -object tdx-guest,id=tdx,debug=on -machine q35,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=121G  -nographic -vga none -drive file=/share/xvs/var/tmp-img_tdx_huge_resource_VM_1690940795,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -bios /usr/local/share/qemu/OVMF.fd -chardev stdio,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -monitor chardev:mux</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guests can be created and destroyed successfully. No host kernel oops.</p>
<h4><strong>Case ID:</strong> 008 tdx_1vcpus_10times</h4>
<p><strong>Test Purpose:</strong> Check whether 1 vcpu TDX guest can be created 10 times continuously</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with 1 vcpu.
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Destroy guest</li>
<li>Repeat step1 and step2 10 times</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guests can be created and destroyed successfully. No host kernel oops.</p>
<h4><strong>Case ID:</strong> 009 tdx_4vcpus_1socket_10times</h4>
<p><strong>Test Purpose:</strong> Check whether 4 vcpu and 1 socket TDX guest can be created 10 times continuously</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with 4 vcpu 1 socket
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 4,sockets=1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Destroy guest</li>
<li>Repeat step1 and step2 10 times</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guests can be created and destroyed successfully. No host kernel oops.</p>
<h4><strong>Case ID:</strong> 010 tdx_4vcpus_2sockets_5times</h4>
<p><strong>Test Purpose:</strong> Check whether 4 vcpu and 2 socks TDX guest can be created 5 times continuously</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with 4 vcpu and 2 socks
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 4,sockets=2 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Destroy guest</li>
<li>Repeat step1 and step2 5 times</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guests can be created and destroyed successfully. No host kernel oops.</p>
<h4><strong>Case ID:</strong> 011 tdx_2TD_VM</h4>
<p><strong>Test Purpose:</strong> Check whether 2 TDX guest can be created together</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li><p>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</p>
</li>
<li><p>Create 2 TDX guests on one host
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</p>
<p>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next_2.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10023-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</p>
</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guests can be created and destroyed successfully. No host kernel oops.</p>
<h3>TDX Functional Test</h3>
<p><strong>Case ID:</strong> 012 tdx_disabled</p>
<p><strong>Test Purpose:</strong> Check if TDX can be disabled on host and guest.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and do the following operations.
<br>(1) reload kvm_intel with tdx=0
<br>rmmod kvm_intel
<br>modprobe kvm_intel tdx=0
<br>(2) rdmsr 0xfe --bitfield 15:15   → to check platform supports TDX-SEAM, it doesn’t ensure TDX-SEAM is not loaded and configured
<br>1
<br>(3) cat /sys/module/kvm_intel/parameters/tdx
N</li>
<li>Create TDX guest
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Get error information</li>
<p></ol></p>
<p><strong>Expected Result:</strong> When TDX is disabled in host, we will fail to create td guest</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 013 tdx_8vcpus</p>
<p><strong>Test Purpose:</strong> Check if TDX guest can boot up with 8 vcpus.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with 8 vcpus.
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 8 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest with 8 vcpus can boot up successfully.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 014 tdx_NO_TDVF</p>
<p><strong>Test Purpose:</strong> Check if TDX guest can boot up with no TDVF.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest without OVMF.fd
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 8 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize</li>
<li>Get error: memory_region_init_ram_gmem: error creating gmem: Invalid argument</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest cannot boot up without TDVF</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 015 TDX_build_kernel</p>
<p><strong>Test Purpose:</strong> Build kernel on TDX guest</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  0.240761] tdx: using preloaded SEAM module
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest.
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 8 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Login guest and build kernel</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Kernel can be built successfully.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 016 TDX_debug_on</p>
<p><strong>Test Purpose:</strong> Check whether TDX guest can boot up with debug=on</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br># dmesg | grep -i tdx
<br>[  0.240761] tdx: using preloaded SEAM module
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with -object,tdx-guest,debug=on
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 8 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest can boot up successfully.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 017 TDX_debug_off</p>
<p><strong>Test Purpose:</strong> Check whether TDX guest can boot up with debug=off</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br># dmesg | grep -i tdx
<br>[  0.240761] tdx: using preloaded SEAM module
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with -object,tdx-guest,debug=off
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 8 -m 4096 -object tdx-guest,id=tdx,debug=off -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest can boot up successfully.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 018 TDX_debugoff_earlyprink</p>
<p><strong>Test Purpose:</strong> Check whether TDX guest can boot up with debug=off and &quot;earlyprintk&quot; appended in guest kernel command line.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br># dmesg | grep -i tdx
<br>[  0.240761] tdx: using preloaded SEAM module
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TDX guest with -object,tdx-guest,debug=off, and &quot;earlyprintk&quot; appended in guest kernel command line, for example &quot;earlyprintk=ttyS0,115200&quot;
<br>qemu-system-x86_64 -accel kvm -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -nodefaults -daemonize -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -kernel /boot/kvm-vmlinuz -initrd /boot/initramfs-kvm.img -append &#39;root=UUID=5cf6ccb0-3db3-42d2-921e-35cdd67a69bb ro console=hvc0 intel_iommu=on earlyprintk=ttyS0,115200 &#39;  -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -bios /usr/share/qemu/OVMF.fd</li>
<li>TDX guest boot up successfully.</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guest can boot up successfully with debug=off and &quot;earlyprintk&quot;.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 019 tdx_hdevents_in5sec</p>
<p><strong>Test Purpose:</strong> Collect hardware events via perf during 5 seconds and check &quot;Performance counter stats&quot;.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li><p>Boot host and check TDX flag.
<br># dmesg | grep -i tdx
<br>[  0.240761] tdx: using preloaded SEAM module
<br>[  3.169957] tdx: TDX initialized.</p>
</li>
<li><p>Create TDX guest with pmu=on
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host,pmu=on -smp 8 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd </p>
</li>
<li><p>After TDX guest boots up successfully, run the following command line to collect some hardware events during last 5 second.</p>
<p>perf stat -e cache-misses -e instructions -e branch-misses -e bus-cycles -e branch-instructions -e L1-dcache-loads -a -- sleep 5</p>
</li>
<li><p>Check the hardware events data, if some values are too large (say, &gt; 1000 billions), there may be a bug.</p>
<p>Performance counter stats for &#39;system wide&#39;:</p>
<p>2,299 cache-misses
11,276,844,014 instructions
78,534 branch-misses # 0.00% of all branches
52,993,975,500 bus-cycles
2,818,253,634 branch-instructions
4,227,460,587 L1-dcache-loads</p>
<p>5.336306380 seconds time elapsed</p>
</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Hardware events are generated correctly while TDX guest is running.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 020 tdx_VMP_cpu_onoff</p>
<p><strong>Test Purpose:</strong> To check TDX guest works when some cpu is on/off.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br># dmesg | grep -i tdx
<br>[  0.240761] tdx: using preloaded SEAM module
<br>[  3.169957] tdx: TDX initialized.</li>
<li>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Offline some cpu on host
echo 0 &gt; /sys/devices/system/cpu/cpu17/online
echo 0 &gt; /sys/devices/system/cpu/cpu60/online
echo 0 &gt; /sys/devices/system/cpu/cpu109/online</li>
<li>Check TD guest, ping TD guest</li>
<li>Restore the offline cpu
echo 1 &gt; /sys/devices/system/cpu/cpu17/online
echo 1 &gt; /sys/devices/system/cpu/cpu60/online
echo 1 &gt; /sys/devices/system/cpu/cpu109/online</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX works correctly with host cpu off/on</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 021 tdx_31guests</p>
<p><strong>Test Purpose:</strong> Check whether 31 TD guests can bootup together.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create 1 TDX guest
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Repeat step 2, create 31 td guest in total</li>
<p></ol></p>
<p><strong>Expected Result:</strong> 31 TD guests can bootup together. No host kernel oops.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 022 TDX_16G_4guests_20times</p>
<p><strong>Test Purpose:</strong> Check whether 4 TD guests with 16G memory, repeat 20 times.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create 4 TDX guests with 16G memory.
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>When TDX guests boots up successfully, kill all the TD guests.</li>
<li>Repeat 20 times.</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX guests can be created and destroyed successfully. No host kernel oops.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 023 tdx_uefi</p>
<p><strong>Test Purpose:</strong> Check whether TDX SEAM modules are loaded by UEFI</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX module in dmesg.
<br>dmesg | grep -E &quot;tdx: TDX module&quot;
<br>[  270.134879] tdx: TDX module: attributes 0x0, vendor_id 0x8086, major_version 1, minor_version 5, build_date 20230420, build_num 507</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TDX SEAM modules are loaded by UEFI successfully.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 024 tdx_cpuoff_pinedVMdown</p>
<p><strong>Test Purpose:</strong> Boot TD guest and pin the qemu process to a host cpu, offline the host cpu, check if host can work well.</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Create TD guest with 64 vcpu
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 64 -m 4096M -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>Pin Qemu to host cpu
<br>pid=<code>ps -edf | grep qemu | grep -v grep | awk &#39;{print $2}&#39;</code>
<br>taskset -pc 18 $pid</li>
<li>Make cpu 18 offline 
echo 0 &gt; /sys/devices/system/cpu/cpu18/online</li>
<li>Execute &quot;init 0 &amp;&quot; in TD guest</li>
<li>Check host dmesg
<br>dmesg | tail -200 | grep hkid 
<br>dmesg | tail -200 | grep &quot;0x8000070100000000&quot; 
<br>No such info found in dmesg</li>
<li>Restore cpu 18
echo 1 &gt; /sys/devices/system/cpu/cpu18/online</li>
<li>Repeat step 2~7 20 times</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Host works well, no crash information found</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 025 tdx_tsc_deadline_enable</p>
<p><strong>Test Purpose:</strong> Disable TSC deadline on TD guests</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Boot a TD guest
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 4 -m 4096M -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>TD VM can boot up successfully and tsc deadline is enabled by default
<br>Verify that TD guest can see tsc-deadline feature:
<br>lscpu |grep tsc_deadline_timer </li>
<p></ol></p>
<p><strong>Expected Result:</strong> TSC deadline can be enabled by default on TD guests.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 026 tdx_tsc_deadline_disable</p>
<p><strong>Test Purpose:</strong> Disable TSC deadline on TD guests</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li>Boot host and check TDX flag.
<br>## dmesg | grep -i tdx
<br>[  3.169957] tdx: TDX initialized.</li>
<li>Boot a TD guest with “-tsc-deadline”, e.g., “-cpu host,-tsc-deadline”
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host,-tsc-deadline -smp 4 -m 4096M -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd</li>
<li>TD VM can boot up successfully with -tsc-deadline.
<br>Verify that TD guest cannot see tsc-deadline feature:
<br>“lscpu |grep tsc_deadline_timer | wc -l” should output 0</li>
<p></ol></p>
<p><strong>Expected Result:</strong> TSC deadline can be disabled successfully on TD guests.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 027 tdx_vsock_vm_server</p>
<p><strong>Test Purpose:</strong> To check iperf works with vsock: guest as server and host as client</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li><p>On host, install iperf with vsock support.
<br>(1) git clone ht<a href='tps://github.com/stefano-garzarella/iperf-vsock'>tps://github.com/stefano-garzarella/iperf-vsock</a>
<br>(2) build iperf
<br>   → cd iperf-vsock
<br>   → mkdir build
<br>   → cd build
<br>   → ../configure  (If configure fails, try running <code>./bootstrap.sh</code> first)
<br>   → make
<br>   → cd src</p>
</li>
<li><p>Boot TD guest
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd -device vhost-vsock-pci,guest-cid=3</p>
</li>
<li><p>Login guest, install iperf with vsock support on guest</p>
</li>
<li><p>Run iperf as vsock server on guest</p>
<p>systemctl stop firewalld.service; systemctl disable firewalld.service  </p>
<pre><code>setenforce 0
</code></pre>
<pre><code>./iperf3 --vsock -s
</code></pre>
</li>
<li><p>Run iperf as vsock client on host</p>
<pre><code>./iperf3 --vsock -c 3
</code></pre>
</li>
<li><p>Get the iperf data.</p>
</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Vsock works correctly on host and guest.</p>
<p>&nbsp;</p>
<p><strong>Case ID:</strong> 028 tdx_vsock_vm_client</p>
<p><strong>Test Purpose:</strong> To check iperf works with vsock: guest as client and host as server</p>
<p><strong>Test Steps:</strong></p>
<ol>
<li><p>On host, install iperf with vsock support.
<br>(1) git clone ht<a href='tps://github.com/stefano-garzarella/iperf-vsock'>tps://github.com/stefano-garzarella/iperf-vsock</a>
<br>(2) build iperf
<br>   → cd iperf-vsock
<br>   → mkdir build
<br>   → cd build
<br>   → ../configure  (If configure fails, try running <code>./bootstrap.sh</code> first)
<br>   → make
<br>   → cd src</p>
</li>
<li><p>Boot TD guest
<br>qemu-system-x86_64 -accel kvm -drive file=centos-9-embargo_intel_next.qcow2,if=none,id=virtio-disk0 -device virtio-blk-pci,drive=virtio-disk0 -chardev pty,id=mux,mux=on,signal=off -device virtio-serial -device virtconsole,chardev=mux -serial chardev:mux -cpu host -smp 1 -m 4096 -object tdx-guest,id=tdx,debug=on -machine q35,hpet=off,kernel_irqchip=split,memory-encryption=tdx,memory-backend=ram1 -object memory-backend-ram,id=ram1,size=4096M,private=on -nographic -vga none -device virtio-net-pci,netdev=nic0 -netdev user,id=nic0,hostfwd=tcp::10022-:22 -nodefaults -daemonize -bios /usr/local/share/qemu/OVMF.fd -device vhost-vsock-pci,guest-cid=3</p>
</li>
<li><p>Login guest, install iperf with vsock support on guest</p>
</li>
<li><p>Run iperf as vsock server on host
systemctl stop firewalld.service; systemctl disable firewalld.service  </p>
<pre><code>setenforce 0
</code></pre>
<pre><code>./iperf3 --vsock -s
</code></pre>
</li>
<li><p>Run iperf as vsock client on guest</p>
<pre><code>setenforce 0
</code></pre>
<pre><code>./iperf3 --vsock -c 2
</code></pre>
</li>
<li><p>Get the iperf data.</p>
</li>
<p></ol></p>
<p><strong>Expected Result:</strong> Vsock works correctly on host and guest.</p>
