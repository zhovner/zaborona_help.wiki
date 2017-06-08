Инструкция подходит только для Ubuntu 16.04 LTS (Xenial).  

#### Узнать версию Ubuntu
```
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 16.04.2 LTS
Release:	16.04
Codename:	xenial
```

***

## Обновление системы

Перед началом установки обновите систему до актуального состояния:
```
$ sudo apt update
$ sudo apt upgrade
```

## Установка OpenVPN 
В репозиториях Ubuntu 16.04 находится устаревшая версия OpenVPN 2.3.  
Рекомендуется установить актуальную версию OpenVPN 2.4 из [официального репозитория openvpn.net.](https://community.openvpn.net/openvpn/wiki/OpenvpnSoftwareRepos)  

#### Добавление репозитория
Перейти в режим суперпользователя root:  
```
sudo -s
```
Добавить GPG ключ для проверки подписи пакетов:  
```
wget -O - https://swupdate.openvpn.net/repos/repo-public.gpg|apt-key add -
```
Добавить репозиторий в apt sources list:  
```
echo "deb http://build.openvpn.net/debian/openvpn/release/2.4 xenial main" > /etc/apt/sources.list.d/openvpn-aptrepo.list
```
#### Установка пакета
Теперь можно установить пакет OpenVPN :
```
sudo apt update
sudo apt install openvpn
```

## Установка GUI
Для настройки OpenVPN с помощью графического интерфейса нужно установить плагин для Network Manager:
```
sudo apt install network-manager-openvpn-gnome
```
Чтобы Network Manager инициализировал плагин openvpn необходимо перелогиниться в системе или перезагрузиться.

## Добавление конфигурации Zaborona VPN
Скачать файл конфигурации VPN Zaborona https://zaborona.help/zaborona-help.ovpn  
Сохранить его но не запускать.  

Зайти в `системные настройки` и выбрать пункт `Сеть`:  
  
![](http://i.imgur.com/L26i8me.png)

Добавить интерфейс `VPN` и выбрать `Импортировать конфигурацию из файла`:    

![](http://i.imgur.com/2tZtWnt.png)  
  
![](http://i.imgur.com/iYOz7Nr.png)

Нажать `Создать` и выбрать скачанный файл `zaborona-help.ovpn`.  
Далее сохранить конфигурацию без изменений.  
  
![](http://i.imgur.com/5iFWfqh.png)

VPN подключение создано.

Для корректной работы (скрин из xfce4):

![](http://storage4.static.itmages.com/i/17/0601/h_1496290955_5877045_cc7f9887f0.png)

Теперь его можно активировать:  
  
![](http://i.imgur.com/bJ1LBEB.png)

## Настройка автоматического подключения

Для автоматического подключения после перезагрузки:
1. Выберите в списке подключений Вашу обычную сеть.
2. Нажмите "Параметры".
3. Перейдите на вкладку "Основное".
4. Поставьте галочку "Автоматически подключаться к VPN при использовании этого соединения".
5. Выберите "Zaborona-help".
6. Нажмите "Сохранить". 

<!---

## Отсос с проглотом 

И дальше сосать хуй, потому что ничего не заработает в вашей убунте ебаной.  
У меня так и не получилось завести это говно через GUI, так что ебитесь с консолью, пидоры красноглазые.  
Это дерьмо даже не запускает процесс openvpn. После переключения ON/OFF вообще нихуя не просходит, а потом через минуту вылазит это дерьмо:

![](http://i.imgur.com/OrwvE7S.png)

Так что можете отправлять репорты в компанию Canonical и наслаждаться своим куском говна вместо компьютера.

![](http://i.imgur.com/7QrOphd.gif)  

```
JournalErrors:
 -- Logs begin at Sun 2017-05-28 02:00:09 EDT, end at Sun 2017-05-28 02:05:33 EDT. --
 May 28 02:00:09 ubuntu kernel: ACPI: RSDP 0x00000000000F6A10 000024 (v02 PTLTD )
 May 28 02:00:09 ubuntu kernel: ACPI: XSDT 0x000000003FEEA633 00005C (v01 INTEL  440BX    06040000 VMW  01324272)
 May 28 02:00:09 ubuntu kernel: ACPI: FACP 0x000000003FEFEE73 0000F4 (v04 INTEL  440BX    06040000 PTL  000F4240)
 May 28 02:00:09 ubuntu kernel: ACPI: DSDT 0x000000003FEEC0AF 012DC4 (v01 PTLTD  Custom   06040000 MSFT 03000001)
 May 28 02:00:09 ubuntu kernel: ACPI: FACS 0x000000003FEFFFC0 000040
 May 28 02:00:09 ubuntu kernel: ACPI: FACS 0x000000003FEFFFC0 000040
 May 28 02:00:09 ubuntu kernel: ACPI: BOOT 0x000000003FEEC087 000028 (v01 PTLTD  $SBFTBL$ 06040000  LTP 00000001)
 May 28 02:00:09 ubuntu kernel: ACPI: APIC 0x000000003FEEB8BD 000742 (v01 PTLTD  ? APIC   06040000  LTP 00000000)
 May 28 02:00:09 ubuntu kernel: ACPI: MCFG 0x000000003FEEB881 00003C (v01 PTLTD  $PCITBL$ 06040000  LTP 00000001)
 May 28 02:00:09 ubuntu kernel: ACPI: SRAT 0x000000003FEEA72F 0008D0 (v02 VMWARE MEMPLUG  06040000 VMW  00000001)
 May 28 02:00:09 ubuntu kernel: ACPI: HPET 0x000000003FEEA6F7 000038 (v01 VMWARE VMW HPET 06040000 VMW  00000001)
 May 28 02:00:09 ubuntu kernel: ACPI: WAET 0x000000003FEEA6CF 000028 (v01 VMWARE VMW WAET 06040000 VMW  00000001)
 May 28 02:00:09 ubuntu kernel: ACPI: 1 ACPI AML tables successfully acquired and loaded
 May 28 02:00:09 ubuntu kernel: ENERGY_PERF_BIAS: Set to 'normal', was 'performance'
 May 28 02:00:09 ubuntu kernel: ENERGY_PERF_BIAS: View and update with x86_energy_perf_policy(8)
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'cpu cycles' unavailable
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'instructions' unavailable
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'bus cycles' unavailable
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'cache references' unavailable
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'cache misses' unavailable
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'branch instructions' unavailable
 May 28 02:00:09 ubuntu kernel: core: CPUID marked event: 'branch misses' unavailable
 May 28 02:00:09 ubuntu kernel: NMI watchdog: disabled (cpu0): hardware events not enabled
 May 28 02:00:09 ubuntu kernel: PCCT header not found.
 May 28 02:00:09 ubuntu kernel: ACPI: Enabled 2 GPEs in block 00 to 0F
 May 28 02:00:10 ubuntu kernel: sd 2:0:0:0: [sda] Assuming drive cache: write through
 May 28 02:00:10 ubuntu systemd-tmpfiles[603]: [/usr/lib/tmpfiles.d/var.conf:14] Duplicate line for path "/var/log", ignoring.
 May 28 02:00:10 ubuntu kernel: piix4_smbus 0000:00:07.3: SMBus Host Controller not enabled!
 May 28 02:00:11 ubuntu root[907]: /etc/dhcp/dhclient-enter-hooks.d/avahi-autoipd returned non-zero exit status 1
 May 28 02:00:12 ubuntu root[1150]: /etc/dhcp/dhclient-enter-hooks.d/avahi-autoipd returned non-zero exit status 1
 May 28 02:00:13 ubuntu kernel: cgroup: new mount options do not match the existing superblock, will be ignored
 May 28 02:00:14 ubuntu bluetoothd[1111]: Failed to obtain handles for "Service Changed" characteristic
 May 28 02:00:14 ubuntu bluetoothd[1111]: Not enough free handles to register service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Error adding Link Loss service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Not enough free handles to register service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Not enough free handles to register service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Not enough free handles to register service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Current Time Service could not be registered
 May 28 02:00:14 ubuntu bluetoothd[1111]: gatt-time-server: Input/output error (5)
 May 28 02:00:14 ubuntu bluetoothd[1111]: Not enough free handles to register service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Not enough free handles to register service
 May 28 02:00:14 ubuntu bluetoothd[1111]: Sap driver initialization failed.
 May 28 02:00:14 ubuntu bluetoothd[1111]: sap-server: Operation not permitted (1)
 May 28 02:00:14 ubuntu NetworkManager[1132]: <warn>  [1495951214.7687] interfaces file /etc/network/interfaces.d/* doesn't exist
 May 28 02:00:14 ubuntu NetworkManager[1132]: <warn>  [1495951214.7769] SettingsPlugin-Ofono: file doesn't exist: /var/lib/ofono
 May 28 02:00:15 ubuntu NetworkManager[1132]: nm_device_get_device_type: assertion 'NM_IS_DEVICE (self)' failed
 May 28 02:00:15 ubuntu NetworkManager[1132]: <warn>  [1495951215.0824] failed to enumerate oFono devices: GDBus.Error:org.freedesktop.DBus.Error.ServiceUnknown: The name org.ofono was not provided by any .service files
 May 28 02:00:15 ubuntu iscsid[1481]: iSCSI logger with pid=1483 started!
 May 28 02:00:15 ubuntu iscsid[1483]: iSCSI daemon with pid=1484 started!
 May 28 02:00:15 ubuntu dhcpd[1471]: 
 May 28 02:00:15 ubuntu dhcpd[1471]: No subnet declaration for ens37 (172.16.50.1).
 May 28 02:00:15 ubuntu dhcpd[1471]: ** Ignoring requests on ens37.  If this is not what
 May 28 02:00:15 ubuntu dhcpd[1471]:    you want, please write a subnet declaration
 May 28 02:00:15 ubuntu dhcpd[1471]:    in your dhcpd.conf file for the network segment
 May 28 02:00:15 ubuntu dhcpd[1471]:    to which interface ens37 is attached. **
 May 28 02:00:15 ubuntu dhcpd[1471]: 
 May 28 02:00:15 ubuntu dhcpd[1471]: Not configured to listen on any interfaces!
 May 28 02:00:15 ubuntu dhcpd[1471]: 
 May 28 02:00:15 ubuntu dhcpd[1471]: If you think you have received this message due to a bug rather
 May 28 02:00:15 ubuntu dhcpd[1471]: than a configuration issue please read the section on submitting
 May 28 02:00:15 ubuntu dhcpd[1471]: bugs on either our web page at www.isc.org or in the README file
 May 28 02:00:15 ubuntu dhcpd[1471]: before submitting a bug.  These pages explain the proper
 May 28 02:00:15 ubuntu dhcpd[1471]: process and the information we find helpful for debugging..
 May 28 02:00:15 ubuntu dhcpd[1471]: 
 May 28 02:00:15 ubuntu dhcpd[1471]: exiting.
 May 28 02:00:15 ubuntu systemd[1]: isc-dhcp-server.service: Failed with result 'exit-code'.
 May 28 02:00:15 ubuntu /usr/sbin/irqbalance[1558]: Balancing is ineffective on systems with a single cpu.  Shutting down
 May 28 02:00:16 ubuntu lightdm[1620]: PAM unable to dlopen(pam_kwallet.so): /lib/security/pam_kwallet.so: cannot open shared object file: No such file or directory
 May 28 02:00:16 ubuntu lightdm[1620]: PAM adding faulty module: pam_kwallet.so
 May 28 02:00:16 ubuntu lightdm[1620]: PAM unable to dlopen(pam_kwallet5.so): /lib/security/pam_kwallet5.so: cannot open shared object file: No such file or directory
 May 28 02:00:16 ubuntu lightdm[1620]: PAM adding faulty module: pam_kwallet5.so
 May 28 02:00:18 ubuntu lightdm[1675]: PAM unable to dlopen(pam_kwallet.so): /lib/security/pam_kwallet.so: cannot open shared object file: No such file or directory
 May 28 02:00:18 ubuntu lightdm[1675]: PAM adding faulty module: pam_kwallet.so
 May 28 02:00:18 ubuntu lightdm[1675]: PAM unable to dlopen(pam_kwallet5.so): /lib/security/pam_kwallet5.so: cannot open shared object file: No such file or directory
 May 28 02:00:18 ubuntu lightdm[1675]: PAM adding faulty module: pam_kwallet5.so
 May 28 02:00:19 ubuntu pulseaudio[1696]: [pulseaudio] backend-ofono.c: Failed to register as a handsfree audio agent with ofono: org.freedesktop.DBus.Error.ServiceUnknown: The name org.ofono was not provided by any .service files
 May 28 02:00:19 ubuntu pulseaudio[1776]: [pulseaudio] pid.c: Daemon already running.
 May 28 02:03:37 ubuntu org.gtk.vfs.Daemon[1639]: A connection to the bus can't be made
 May 28 02:03:39 ubuntu org.a11y.Bus[1996]: ** (process:2107): WARNING **: Failed to register client: GDBus.Error:org.freedesktop.DBus.Error.ServiceUnknown: The name org.gnome.SessionManager was not provided by any .service files
 May 28 02:03:39 ubuntu org.a11y.Bus[1996]: Activating service name='org.a11y.atspi.Registry'
 May 28 02:03:39 ubuntu org.a11y.Bus[1996]: Successfully activated service 'org.a11y.atspi.Registry'
 May 28 02:03:41 ubuntu org.gnome.ScreenSaver[1996]: ** (gnome-screensaver:2180): WARNING **: Couldn't get presence status: The name org.gnome.SessionManager was not provided by any .service files
 May 28 02:03:41 ubuntu bluetoothd[1111]: RFCOMM server failed for Headset Voice gateway: rfcomm_bind: Address already in use (98)
 May 28 02:03:41 ubuntu pulseaudio[2251]: [pulseaudio] backend-ofono.c: Failed to register as a handsfree audio agent with ofono: org.freedesktop.DBus.Error.ServiceUnknown: The name org.ofono was not provided by any .service files
 May 28 02:03:41 ubuntu pulseaudio[2268]: [pulseaudio] pid.c: Daemon already running.
 May 28 02:03:43 ubuntu org.freedesktop.fwupd[1079]: (fwupd:2354): Fu-WARNING **: Failed to coldplug: UEFI firmware updating not supported
 May 28 02:03:45 ubuntu org.gnome.ScreenSaver[1996]: ** Message: Lost the name, shutting down.
 May 28 02:04:02 ubuntu org.gnome.zeitgeist.Engine[1996]: ** (zeitgeist-datahub:2515): WARNING **: zeitgeist-datahub.vala:229: Unable to get name "org.gnome.zeitgeist.datahub" on the bus!
 May 28 02:05:33 ubuntu kernel: show_signal_msg: 57 callbacks suppressed
Package: unity-control-center 15.04.0+16.04.20160705-0ubuntu1
PackageArchitecture: amd64
ProcCpuinfoMinimal:
 processor	: 0
 vendor_id	: GenuineIntel
 cpu family	: 6
 model		: 70
 model name	: Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz
 stepping	: 1
 microcode	: 0x13
 cpu MHz		: 2195.136
 cache size	: 6144 KB
 physical id	: 0
 siblings	: 1
 core id		: 0
 cpu cores	: 1
 apicid		: 0
 initial apicid	: 0
 fpu		: yes
 fpu_exception	: yes
 cpuid level	: 13
 wp		: yes
 flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts nopl xtopology tsc_reliable nonstop_tsc aperfmperf eagerfpu pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm epb fsgsbase tsc_adjust bmi1 avx2 smep bmi2 invpcid xsaveopt dtherm ida arat pln pts
 bugs		:
 bogomips	: 4390.27
 clflush size	: 64
 cache_alignment	: 64
 address sizes	: 42 bits physical, 48 bits virtual
 power management:
ProcVersionSignature: Ubuntu 4.4.0-78.99-generic 4.4.62
Registers:
 rax            0x0	0
 rbx            0x14a7b60	21658464
 rcx            0x1	1
 rdx            0x0	0
 rsi            0x1392280	20521600
 rdi            0xd48240	13926976
 rbp            0x0	0x0
 rsp            0x7ffe8e63b8b0	0x7ffe8e63b8b0
 r8             0x13bb400	20689920
 r9             0x1	1
 r10            0x13ef720	20903712
 r11            0x14c0d80	21761408
 r12            0x0	0
 r13            0x2	2
 r14            0x1413210	21049872
 r15            0xd48340	13927232
 rip            0x7ff619199834	0x7ff619199834
 eflags         0x10246	[ PF ZF IF RF ]
 cs             0x33	51
 ss             0x2b	43
 ds             0x0	0
 es             0x0	0
 fs             0x0	0
 gs             0x0	0
SegvAnalysis:
 Segfault happened at: 0x7ff619199834:	mov    0x8(%rax),%eax
 PC (0x7ff619199834) ok
 source "0x8(%rax)" (0x00000008) not located in a known VMA region (needed readable region)!
 destination "%eax" ok
SegvReason: reading NULL VMA
SourcePackage: unity-control-center
Stacktrace:
 #0  0x00007ff619199834 in ?? () from /usr/lib/x86_64-linux-gnu/unity-control-center-1/panels/libnetwork.so
 No symbol table info available.
 #1  0x00007ff6375d5fa5 in g_closure_invoke () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #2  0x00007ff6375e7fc1 in ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #3  0x00007ff6375f0d5c in g_signal_emit_valist () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #4  0x00007ff6375f108f in g_signal_emit () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #5  0x00007ff6375da4d4 in ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #6  0x00007ff6375dca79 in g_object_notify_by_pspec () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #7  0x00007ff6385a6346 in gtk_switch_set_active () from /usr/lib/x86_64-linux-gnu/libgtk-3.so.0
 No symbol table info available.
 #8  0x00007ff6385a6785 in ?? () from /usr/lib/x86_64-linux-gnu/libgtk-3.so.0
 No symbol table info available.
 #9  0x00007ff63863bc9c in ?? () from /usr/lib/x86_64-linux-gnu/libgtk-3.so.0
 No symbol table info available.
 #10 0x00007ff6375d61d4 in ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #11 0x00007ff6375f09a6 in g_signal_emit_valist () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #12 0x00007ff6375f1555 in g_signal_emit_by_name () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #13 0x00007ff638046ea7 in ?? () from /usr/lib/x86_64-linux-gnu/libgdk-3.so.0
 No symbol table info available.
 #14 0x00007ff6380363c8 in ?? () from /usr/lib/x86_64-linux-gnu/libgdk-3.so.0
 No symbol table info available.
 #15 0x00007ff6372ffab3 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #16 0x00007ff6372ff04a in g_main_context_dispatch () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #17 0x00007ff6372ff3f0 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #18 0x00007ff6372ff49c in g_main_context_iteration () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #19 0x00007ff6378c6d7d in g_application_run () from /usr/lib/x86_64-linux-gnu/libgio-2.0.so.0
 No symbol table info available.
 #20 0x0000000000407503 in main ()
 No symbol table info available.
StacktraceAddressSignature: /usr/bin/unity-control-center:11:/usr/lib/x86_64-linux-gnu/unity-control-center-1/panels/libnetwork.so+11834:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+ffa5:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+21fc1:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+2ad5c:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+2b08f:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+144d4:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+16a79:/usr/lib/x86_64-linux-gnu/libgtk-3.so.0.1800.9+2bc346:/usr/lib/x86_64-linux-gnu/libgtk-3.so.0.1800.9+2bc785:/usr/lib/x86_64-linux-gnu/libgtk-3.so.0.1800.9+351c9c:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+101d4:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+2a9a6:/usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0.4800.2+2b555:/usr/lib/x86_64-linux-gnu/libgdk-3.so.0.1800.9+37ea7:/usr/lib/x86_64-linux-gnu/libgdk-3.so.0.1800.9+273c8
StacktraceTop:
 ?? () from /usr/lib/x86_64-linux-gnu/unity-control-center-1/panels/libnetwork.so
 g_closure_invoke () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 g_signal_emit_valist () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 g_signal_emit () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
Tags:  xenial
ThreadStacktrace:
 .
 Thread 5 (Thread 0x7ff6048f1700 (LWP 2490)):
 #0  pthread_cond_wait@@GLIBC_2.3.2 () at ../sysdeps/unix/sysv/linux/x86_64/pthread_cond_wait.S:185
 No locals.
 #1  0x00007ff6300a191c in std::condition_variable::wait(std::unique_lock<std::mutex>&) () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
 No symbol table info available.
 #2  0x00007ff60735a4ee in bmalloc::AsyncTask<bmalloc::Heap, void (bmalloc::Heap::*)()>::threadRunLoop() () from /usr/lib/x86_64-linux-gnu/libjavascriptcoregtk-4.0.so.18
 No symbol table info available.
 #3  0x00007ff60735a609 in bmalloc::AsyncTask<bmalloc::Heap, void (bmalloc::Heap::*)()>::threadEntryPoint(bmalloc::AsyncTask<bmalloc::Heap, void (bmalloc::Heap::*)()>*) () from /usr/lib/x86_64-linux-gnu/libjavascriptcoregtk-4.0.so.18
 No symbol table info available.
 #4  0x00007ff6300a6c80 in ?? () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
 No symbol table info available.
 #5  0x00007ff63709f6ba in start_thread (arg=0x7ff6048f1700) at pthread_create.c:333
         __res = <optimized out>
         pd = 0x7ff6048f1700
         now = <optimized out>
         unwind_buf = {cancel_jmp_buf = {{jmp_buf = {140694615168768, -3974888270615869276, 0, 140731287320367, 140694615169472, 0, 3979586900822526116, 3979548464431827108}, mask_was_saved = 0}}, priv = {pad = {0x0, 0x0, 0x0, 0x0}, data = {prev = 0x0, cleanup = 0x0, canceltype = 0}}}
         not_first_call = <optimized out>
         pagesize_m1 = <optimized out>
         sp = <optimized out>
         freesize = <optimized out>
         __PRETTY_FUNCTION__ = "start_thread"
 #6  0x00007ff636dd582d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
 No locals.
 .
 Thread 4 (Thread 0x7ff62d77c700 (LWP 2489)):
 #0  0x00007ff636dc9b5d in poll () at ../sysdeps/unix/syscall-template.S:84
 No locals.
 #1  0x00007ff6372ff38c in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #2  0x00007ff6372ff712 in g_main_loop_run () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #3  0x00007ff6378fd9d6 in ?? () from /usr/lib/x86_64-linux-gnu/libgio-2.0.so.0
 No symbol table info available.
 #4  0x00007ff637325bb5 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #5  0x00007ff63709f6ba in start_thread (arg=0x7ff62d77c700) at pthread_create.c:333
         __res = <optimized out>
         pd = 0x7ff62d77c700
         now = <optimized out>
         unwind_buf = {cancel_jmp_buf = {{jmp_buf = {140695301506816, -3974888270615869276, 0, 140695318288511, 140695301507520, 140695209843952, 3979500655194867876, 3979548464431827108}, mask_was_saved = 0}}, priv = {pad = {0x0, 0x0, 0x0, 0x0}, data = {prev = 0x0, cleanup = 0x0, canceltype = 0}}}
         not_first_call = <optimized out>
         pagesize_m1 = <optimized out>
         sp = <optimized out>
         freesize = <optimized out>
         __PRETTY_FUNCTION__ = "start_thread"
 #6  0x00007ff636dd582d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
 No locals.
 .
 Thread 3 (Thread 0x7ff62df7d700 (LWP 2488)):
 #0  0x00007ff636dc9b5d in poll () at ../sysdeps/unix/syscall-template.S:84
 No locals.
 #1  0x00007ff6372ff38c in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #2  0x00007ff6372ff49c in g_main_context_iteration () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #3  0x00007ff6372ff4d9 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #4  0x00007ff637325bb5 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #5  0x00007ff63709f6ba in start_thread (arg=0x7ff62df7d700) at pthread_create.c:333
         __res = <optimized out>
         pd = 0x7ff62df7d700
         now = <optimized out>
         unwind_buf = {cancel_jmp_buf = {{jmp_buf = {140695309899520, -3974888270615869276, 0, 140695318288159, 140695309900224, 0, 3979501750948399268, 3979548464431827108}, mask_was_saved = 0}}, priv = {pad = {0x0, 0x0, 0x0, 0x0}, data = {prev = 0x0, cleanup = 0x0, canceltype = 0}}}
         not_first_call = <optimized out>
         pagesize_m1 = <optimized out>
         sp = <optimized out>
         freesize = <optimized out>
         __PRETTY_FUNCTION__ = "start_thread"
 #6  0x00007ff636dd582d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
 No locals.
 .
 Thread 2 (Thread 0x7ff62e77e700 (LWP 2487)):
 #0  0x00007ff636dc9b5d in poll () at ../sysdeps/unix/syscall-template.S:84
 No locals.
 #1  0x00007ff6372ff38c in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #2  0x00007ff6372ff49c in g_main_context_iteration () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #3  0x00007ff62e78628d in ?? () from /usr/lib/x86_64-linux-gnu/gio/modules/libdconfsettings.so
 No symbol table info available.
 #4  0x00007ff637325bb5 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #5  0x00007ff63709f6ba in start_thread (arg=0x7ff62e77e700) at pthread_create.c:333
         __res = <optimized out>
         pd = 0x7ff62e77e700
         now = <optimized out>
         unwind_buf = {cancel_jmp_buf = {{jmp_buf = {140695318292224, -3974888270615869276, 0, 140731287319327, 140695318292928, 13540480, 3979494054903875748, 3979548464431827108}, mask_was_saved = 0}}, priv = {pad = {0x0, 0x0, 0x0, 0x0}, data = {prev = 0x0, cleanup = 0x0, canceltype = 0}}}
         not_first_call = <optimized out>
         pagesize_m1 = <optimized out>
         sp = <optimized out>
         freesize = <optimized out>
         __PRETTY_FUNCTION__ = "start_thread"
 #6  0x00007ff636dd582d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
 No locals.
 .
 Thread 1 (Thread 0x7ff6396e6a40 (LWP 2486)):
 #0  0x00007ff619199834 in ?? () from /usr/lib/x86_64-linux-gnu/unity-control-center-1/panels/libnetwork.so
 No symbol table info available.
 #1  0x00007ff6375d5fa5 in g_closure_invoke () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #2  0x00007ff6375e7fc1 in ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #3  0x00007ff6375f0d5c in g_signal_emit_valist () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #4  0x00007ff6375f108f in g_signal_emit () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #5  0x00007ff6375da4d4 in ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #6  0x00007ff6375dca79 in g_object_notify_by_pspec () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #7  0x00007ff6385a6346 in gtk_switch_set_active () from /usr/lib/x86_64-linux-gnu/libgtk-3.so.0
 No symbol table info available.
 #8  0x00007ff6385a6785 in ?? () from /usr/lib/x86_64-linux-gnu/libgtk-3.so.0
 No symbol table info available.
 #9  0x00007ff63863bc9c in ?? () from /usr/lib/x86_64-linux-gnu/libgtk-3.so.0
 No symbol table info available.
 #10 0x00007ff6375d61d4 in ?? () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #11 0x00007ff6375f09a6 in g_signal_emit_valist () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #12 0x00007ff6375f1555 in g_signal_emit_by_name () from /usr/lib/x86_64-linux-gnu/libgobject-2.0.so.0
 No symbol table info available.
 #13 0x00007ff638046ea7 in ?? () from /usr/lib/x86_64-linux-gnu/libgdk-3.so.0
 No symbol table info available.
 #14 0x00007ff6380363c8 in ?? () from /usr/lib/x86_64-linux-gnu/libgdk-3.so.0
 No symbol table info available.
 #15 0x00007ff6372ffab3 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #16 0x00007ff6372ff04a in g_main_context_dispatch () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #17 0x00007ff6372ff3f0 in ?? () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #18 0x00007ff6372ff49c in g_main_context_iteration () from /lib/x86_64-linux-gnu/libglib-2.0.so.0
 No symbol table info available.
 #19 0x00007ff6378c6d7d in g_application_run () from /usr/lib/x86_64-linux-gnu/libgio-2.0.so.0
 No symbol table info available.
 #20 0x0000000000407503 in main ()
 No symbol table info available.
Title: unity-control-center crashed with SIGSEGV in g_closure_invoke()
UpgradeStatus: No upgrade log present (probably fresh install)
_MarkForUpload: True
```
-->



