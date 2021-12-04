This server mainboard has a [WPCM450](https://github.com/neuschaefer/wpcm450/wiki) BMC
running DELL ~~iDRAC~~ _BMC_ firmware.

## UART

Test points for the BMC's debug UART are marked on the board. The pins are as follows:

```
BMC_UART
[] () () ()
1  2  3  4
```

pin  | function
-----|----------------
 1   | N/C
 2   | RX
 3   | TX
 4   | GND


The UART is run at 115200 baud.


## Boot log

<details>

```


U-Boot 1.2.0 (Oct 27 2009 - 17:26:21) Avocent (0.12.44) Whoville


Board: WPCM450_0b

DRAM:  128 MB

Flash: 16 MB

*** Warning - bad CRC, using default environment


In:    serial

Out:   serial

Err:   serial

Net:   

*** fail to auto-scan ***

AMEA

Hit any key to stop autoboot:  0 

Copying kernel image ... OK

Copying rootfs image ... OK

## Booting image at 05100000 ...

   Image Name:   arm-linux

   Image Type:   ARM Linux Kernel Image (gzip compressed)

   Data Size:    1498804 Bytes =  1.4 MB

   Load Address: 00008000

   Entry Point:  00008000

   Verifying Checksum ... OK

   Uncompressing Kernel Image ... OK


Starting kernel ...



init started: BusyBox v1.8.2 (2010-05-20 10:34:30 CST)

starting pid 223, tty '': '/etc/init.d/rcS'
<========= Start H/W watchdog first... =========>
waitforaim: AIM started sec:12 usec:898987 ended: sec:13 usec::662013 elapsed:0.763026
Starting debug for AIMLIB-ipmiSystemCallAgent
aim_init() - szComponentName:ipmiSystemCallAgent ulProgNum:536872532
rpcCallbackService() - calling svc_run to wait for rpc callbacks for socket:/tmp/rpSocketCB536872532 in thread ID: 16386 process ID: 367
aim_function_register() - result:0
KN: init_aess_passthrough(BCM 572x) 
PT: u8INT_GPIOPIN=3 
PT: u8INT_GPIOIRQ=2 
PT: u8NIC_I2C_BUS_NO=5 
PT: u8NIC_SLAVE_ADDR=100 
PT: u8NIC_RECEIVE_MODE=0 
PT: u8NIC_RECEIVE_POLLING_TPS=10 
PT: MAC address = 0:26:b9:8d:1c:7a
Install bonding module
aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


aim[385]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:21 nMaxSize: 4
aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
trueaim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


/etc/sysapps_script/S_3015_PM.sh: line 67: portmap: not found
/etc/sysapps_script/S_3015_VFK.sh: line 69: /sbin/vfk: not found

######## start ipmiextd ########

aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


Log level AVCT_LOG_ERROR enabled
Log level AVCT_LOG_WARNING enabled
aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


aim[467]: getSessionProgID() - could not open session file /tmp/aim/dynamic/sessiontypes/vKVM


aim[467]: getSessionProgID() - could not open session file /tmp/aim/dynamic/sessiontypes/vMedia


VDiskHandler() - Invalid device file for interface exiting...
AddStore() - Failed to open store path ().
AddStore() - Failed to open store path (/tmp/images).
AddStore() - Failed to open store path (/tmp/vfk).
AddStore() - Failed to open store path ().
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:26 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:17 nMaxSize: 4
aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


Options supported are ... 
LOADXML <xmlfile> 
RUNQUERY <xmlfile> <xpath-query>
UPDATE <input-xmlfile> 
CURRENT <output-xmlfile> 
CURRENT_WITH_INPUT <input-xmlfile> <output-xmlfile> 
SYNCINV <input-inventory-file> 
SYNCINVWITHIUCONFIG <input-inventory-file> <iuconfig-file> 
QUERYINVENTORY <input-xmlfile> <output-xmlfile> 
QUERYEVENTS <input-xmlfile> <output-xmlfile> 
IDRAC BIOS|IDRAC <version> 
IDRAC APAC <directory> 
IDRAC "PS0 <componentid> <version>" "PS1 <componentid> <version>" ... 
EVENT <event-severity> <event-description>
SSIB <ssib-file> <input-file>
CHECKSSIB <mount-point>
ADDRECORDS LCL|EVENTS <number of records>
VERSIONCHECK <package-xmlfile> <output-xmlfile>
FETCHALLRECORDS <output-xml-file> 
COMMENT <user-comment> 
You entered...
lcllibtest IDRAC 
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:20 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
aim[461]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function netGetCurrentIfConfig


pm[456]: getNetConfig() - could not get current network config, result:-7


AvmpSend - Client 0, Already closed
ipmiextd[477]: ipmiext daemon started

aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


Wait for BMC ready
aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


BMC Ready and Fullfw initialization completed

#########################################################
# update MASER Lite partition
#########################################################
Initialization
Mount path is /tmp/DellFS
aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


Check mount path is 
DellFS is at mtd5
mas001
mas101
MAS001
MAS101
aim[417]: rpc_aim_function_execute_1_svc() - could not get function prog ID for function GetOEMServiceTag


Failed to delete image 0. (2)
Failed to delete image 0. (2)
uncompress mas001.img.gz to RAM disk
Registering GetRemovableStorageSupport 

#########################################################
# NETWORK CONFIG SCRIPT START
#########################################################
OLD_DDNS_ENABLED=
OLD_HOST_NAME=
OLD_DOMAIN_NAME=
OLD_V4_ADDR=
OLD_V4_DNS1=
OLD_V6_DNS1=
OLD_V6_ADDR1=
OLD_V6_ADDR2=
OLD_V6_ADDR_LINK=
Reading curent configuration...
DDNS_ENABLED=no
IFACE_ENABLED=yes
V4_ENABLED=yes
V4_ADDR=192.168.0.120
V4_DNS1=0.0.0.0
HOST_NAME=idrac-
DOMAIN_NAME=
V6_ENABLE=
V6_ADDR1=N/A
V6_ADDR2=
V6_ADDR_LINK=N/A
V6_DNS1=N/A
OLD_V4_DDNS_ENABLED=no
V4_DDNS_ENABLED=no
V4_DDNS_NEED_UNREGISTER=no
V4_DDNS_NEED_REGISTER=no
OLD_V6_DDNS_ENABLED=no
V6_DDNS_ENABLED=no
V6_DDNS_NEED_UNREGISTER=no
V6_DDNS_NEED_REGISTER=no
Bringing up sideband NIC interfaces
PT: passthrough opened 
Setting network MTU to 1500...
Setting host name to 'idrac-'...
Setting DOMAIN_NAME to ""...
Creating resolv.conf...
Setting IPv4 address to '192.168.0.120'
Setting IPv4 netmask to '255.255.255.0'
Setting IPv4 gateway to '192.168.0.1'
IPv6 disabled
#########################################################
# NETWORK CONFIG SCRIPT END
#########################################################
PT: IP changed to 192.168.0.120 
mount mas001.img to /tmp/MAS001, mas101.img to /tmp/MAS101
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
/dev/loop0: 32256 /tmp/images/mas001.img
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
find file in /tmp/MAS101
unzip /tmp/MAS101/mas101.zip
Archive:  /tmp/MAS101/mas101.zip
   creating: BDD/
  inflating: BDD/build_variables.txt
   creating: efi/
   creating: efi/dell/
   creating: efi/dell/system_services/
  inflating: efi/dell/system_services/new_nshell.efi
  inflating: efi/dell/system_services/new_shell.efi
  inflating: efi/dell/system_services/nshell.efi.sign
  inflating: efi/dell/system_services/shell.efi.sign
  inflating: efi/dell/system_services/startup.nsh
  inflating: efi/dell/system_services/system_services.efi
  inflating: efi/dell/system_services/system_services.efi.md5
  inflating: efi/dell/system_services/system_services.efi.sign
   creating: efi/drivers/
  inflating: efi/drivers/drivers.inf
   creating: efi/drivers/dell/
  inflating: efi/drivers/dell/mfiDriver.efi
  inflating: efi/drivers/dell/mptDriver.efi
  inflating: efi/drivers/dell/PERCDriver.efi
  inflating: efi/drivers/dell/SASDriver.efi
  inflating: efi/drivers/dell/UnifiedRAIDMgmt.efi
   creating: Tools/
  inflating: Tools/ABDF_CO.BIN
  inflating: Tools/ApplicationWrapper.efi.sign
  inflating: Tools/background0.bmp
  inflating: Tools/background1.bmp
  inflating: Tools/background2.bmp
  inflating: Tools/background3.bmp
  inflating: Tools/background4.bmp
  inflating: Tools/BIOSWrapper.efi.sign
  inflating: Tools/BondMaser.efi.sign
  inflating: Tools/config.ssib
  inflating: Tools/Cornelia.efi
  inflating: Tools/Cornelia.efi.md5
  inflating: Tools/Cornelia.efi.sign
  inflating: Tools/Crypt-Tool.efi
  inflating: Tools/Crypt-Tool.efi.sign
  inflating: Tools/DBCF.bin
  inflating: Tools/dsAgent.efi
  inflating: Tools/dsAgent.efi.sign
  inflating: Tools/font.pkg
  inflating: Tools/ErrorBK.bmp
  inflating: Tools/ErrorBK_24.bmp
  inflating: Tools/ftp_proxy.efi
  inflating: Tools/ftp_proxy.efi.sign
  inflating: Tools/Gdriver.efi
  inflating: Tools/Gdriver.efi.sign
  inflating: Tools/Grep.efi
  inflating: Tools/Grep.efi.sign
  inflating: Tools/help_button_normal.bmp
  inflating: Tools/help_button_selected.bmp
  inflating: Tools/HWInvConf.xml
  inflating: Tools/iDracWrapper.efi.sign
  inflating: Tools/ImageDraw.efi.sign
  inflating: Tools/InfoBK.bmp
  inflating: Tools/InfoBK_24.bmp
  inflating: Tools/Inventory.efi
  inflating: Tools/Inventory.efi.sign
  inflating: Tools/IProgressWnd.efi.sign
  inflating: Tools/Line.bmp
  inflating: Tools/iuconfig.xml
  inflating: Tools/large_blank.bmp
  inflating: Tools/large_critical.bmp
  inflating: Tools/large_info.bmp
  inflating: Tools/large_progress.bmp
  inflating: Tools/large_right_button_normal.bmp
  inflating: Tools/large_right_button_selected.bmp
  inflating: Tools/large_success.bmp
  inflating: Tools/large_warning.bmp
  inflating: Tools/Launcher.efi
  inflating: Tools/Launcher.efi.md5
  inflating: Tools/Launcher.efi.sign
  inflating: Tools/lclConf.xml
  inflating: Tools/left_button_normal.bmp
  inflating: Tools/left_button_selected.bmp
  inflating: Tools/logo.png
  inflating: Tools/Medium_blank.bmp
  inflating: Tools/medium_button_disabled.bmp
  inflating: Tools/medium_button_normal.bmp
  inflating: Tools/medium_button_selected.bmp
  inflating: Tools/Medium_critical.bmp
  inflating: Tools/Medium_info.bmp
  inflating: Tools/medium_success.bmp
  inflating: Tools/Medium_warning.bmp
  inflating: Tools/Minus_Normal.bmp
  inflating: Tools/Minus_Selected.bmp
  inflating: Tools/mkramdisk.efi
  inflating: Tools/mkramdisk.efi.sign
  inflating: Tools/MRE.efi
  inflating: Tools/MRE.efi.sign
  inflating: Tools/NICWrapper.efi.sign
  inflating: Tools/NShell.efi
  inflating: Tools/Plus_Normal.bmp
  inflating: Tools/Plus_Selected.bmp
  inflating: Tools/PSWrapper.efi.sign
  inflating: Tools/publickey.txt
  inflating: Tools/RAIDWrapper.efi.sign
  inflating: Tools/ramdisk.efi
  inflating: Tools/ramdisk.efi.sign
  inflating: Tools/reattach.nsh
  inflating: Tools/right_button_normal.bmp
  inflating: Tools/right_button_selected.bmp
  inflating: Tools/small_blank.bmp
  inflating: Tools/small_button_disabled.bmp
  inflating: Tools/small_button_normal.bmp
  inflating: Tools/small_button_selected.bmp
  inflating: Tools/small_critical.bmp
  inflating: Tools/small_info.bmp
  inflating: Tools/small_success.bmp
  inflating: Tools/small_warning.bmp
  inflating: Tools/SSM.efi.sign
  inflating: Tools/Thumbs.db
  inflating: Tools/ValidateBond.efi.sign
   creating: Tools/python/
  inflating: Tools/python/cleandir.py
  inflating: Tools/python/extract.py
  inflating: Tools/python/python.efi
  inflating: Tools/python/python.efi.sign
   creating: Tools/python/lib/
  inflating: Tools/python/lib/copy_reg.py
  inflating: Tools/python/lib/efipath.py
  inflating: Tools/python/lib/gzip.py
  inflating: Tools/python/lib/os.py
  inflating: Tools/python/lib/re.py
  inflating: Tools/python/lib/shutil.py
  inflating: Tools/python/lib/site.py
  inflating: Tools/python/lib/sre.py
  inflating: Tools/python/lib/sre_compile.py
  inflating: Tools/python/lib/sre_constants.py
  inflating: Tools/python/lib/sre_parse.py
  inflating: Tools/python/lib/stat.py
  inflating: Tools/python/lib/string.py
  inflating: Tools/python/lib/tarfile.py
  inflating: Tools/python/lib/traceback.py
  inflating: Tools/python/lib/types.py
  inflating: Tools/python/lib/UserDict.py
  inflating: Tools/ValidateMaser.efi.sign
  inflating: Tools/version_a.txt
  inflating: Tools/version_d.txt
  inflating: Tools/very_small_button_normal.bmp
  inflating: Tools/very_small_button_selected.bmp
  inflating: Tools/WarningBK.bmp
  inflating: Tools/WarningBK_24.bmp
  inflating: Tools/WhiteList.xml
  inflating: Tools/Xlarge_critical.bmp
  inflating: Tools/Xlarge_info.bmp
  inflating: Tools/Xlarge_warning.bmp
copy /tmp/MAS101/package.xml
Created image 'MAS001' at 1.
Created image 'MAS101' at 2.
mas002
mas102
MAS002
MAS102
Failed to delete image 0. (2)
Failed to delete image 0. (2)
uncompress mas002.img.gz to RAM disk
mount mas002.img to /tmp/MAS002, mas102.img to /tmp/MAS102
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
/dev/loop0: 32256 /tmp/images/mas002.img
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
find file in /tmp/MAS102
unzip /tmp/MAS102/mas102.zip
Archive:  /tmp/MAS102/mas102.zip
  inflating: AUTOEXEC.BAT
  inflating: COMMAND.COM
  inflating: CONFIG.SYS
  inflating: COPYUP.BAT
  inflating: DELLBIO.BIN
  inflating: DELLRMK.BIN
  inflating: DIAG.SIG
   creating: DIAGS/
  inflating: FINDRAM.BAT
  inflating: FINDRAM.COM
  inflating: HIMEM.SYS
  inflating: RAMDRIVE.SYS
  inflating: DIAGS/ADAPTEC.MDM
  inflating: DIAGS/ADAPTEC2.MDM
  inflating: DIAGS/AMI_RAID.MDM
  inflating: DIAGS/ATIDIAG.MDM
  inflating: DIAGS/ATIRADN.MDM
  inflating: DIAGS/BIOSMP.MDM
  inflating: DIAGS/CABLES.MDM
  inflating: DIAGS/CACHE.MDM
  inflating: DIAGS/CONRED.EXE
  inflating: DIAGS/CPU.MDM
  inflating: DIAGS/DDGUI.EXE
  inflating: DIAGS/DDINIT.MIM
  inflating: DIAGS/DELLDIAG.BAT
  inflating: DIAGS/DELLDIAG.INI
  inflating: DIAGS/DELLSYS.MSM
  inflating: DIAGS/DISK.MDM
  inflating: DIAGS/DISKETTE.MDM
  inflating: DIAGS/DRSC.MDM
  inflating: DIAGS/FAN.MDM
  inflating: DIAGS/IBIST.MDM
  inflating: DIAGS/INT15_88.COM
  inflating: DIAGS/IOAPIC.MDM
  inflating: DIAGS/IPMI10.MDM
  inflating: DIAGS/KEYBOARD.MDM
  inflating: DIAGS/LINES.EXE
  inflating: DIAGS/LSI.MDM
  inflating: DIAGS/MENU.EXE
  inflating: DIAGS/MISCPCI.MDM
  inflating: DIAGS/MOUSE.MDM
  inflating: DIAGS/MPCACHE.MDM
  inflating: DIAGS/MPMEMORY.EXE
  inflating: DIAGS/PARALLEL.MDM
  inflating: DIAGS/PCI.MDM
  inflating: DIAGS/PERC2ADA.MDM
  inflating: DIAGS/PNP.MDM
  inflating: DIAGS/REBOOT.COM
  inflating: DIAGS/SCSI.MDM
  inflating: DIAGS/SED.EXE
  inflating: DIAGS/SERIAL.MDM
  inflating: DIAGS/SMBIOS.MDM
  inflating: DIAGS/SMBUS.MDM
  inflating: DIAGS/SMI.MDM
  inflating: DIAGS/SYSTEM.MDM
  inflating: DIAGS/TEXTDIAG.EXE
  inflating: DIAGS/TEXTDIAG.INI
  inflating: DIAGS/TEXTDIAG.ME$
  inflating: DIAGS/TEXTDIAG.ME3
  inflating: DIAGS/TEXTDIAG.MP
  inflating: DIAGS/USB.MDM
  inflating: DIAGS/USB2.MDM
  inflating: DIAGS/VIDEO.MDM
copy /tmp/MAS102/package.xml
Created image 'MAS002' at 3.
Created image 'MAS102' at 4.
Get Image Info for index 0.
Image 0: Index=1, Type=4, Size=20901888, Flags=0x00000003, vDisk=0, Name=MAS001.
Image 1: Index=2, Type=4, Size=4193280, Flags=0x00000003, vDisk=0, Name=MAS101.
Image 2: Index=3, Type=4, Size=7322112, Flags=0x00000003, vDisk=0, Name=MAS002.
Image 3: Index=4, Type=4, Size=2612736, Flags=0x00000003, vDisk=0, Name=MAS102.
update MASER Lite partition
umount: cannot umount /tmp/masmount: Invalid argument
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
cp: cannot stat '/tmp/masmount/CAPUSC': No such file or directory
umount: cannot umount /tmp/masmount: Invalid argument
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
umount: cannot umount /tmp/masmount: Invalid argument
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
umount: cannot umount /tmp/masmount: Invalid argument
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
umount: cannot umount /tmp/masmount: Invalid argument
losetup: : No such device or address
losetup: : No such device or address
Bootable image
sector_start*-32-*
Start Sector=32
Sector Size=512
mount offset=16384
losetup: : No such device or address
mount success!!!
lrwxrwxrwx    1 root     root           21 Jan  1 00:01 /tmp/images/mas023.img -> /flash/data1//lcl.img
Found 8 Applications to Monitor
LCL not mounted creating /tmp/LCL mount...
umount: cannot umount /tmp/LCL: Invalid argument
Bootable image
sector_start*-32-*
Start Sector=32
Sector Size=512
mount offset=16384
losetup: : No such device or address
mount success!!!
error 0
error 1
***** iDRAC fully initialized flag is set ******
error 0
error 1
SysStatus[1160]: 1970 Previous reboot was due to a firmware watchdog timeout.


SysStatus[1160]: 1970 RAC:Previous reboot was due to a firmware watchdog timeout.



Please press Enter to activate this console. 

starting pid 1161, tty '': '/sbin/getty'

login[1161]: root login on 'ttyS0'

[WPCM450 ~]$ id
uid=0(root) gid=0(root)
[WPCM450 ~]$ 
```

</details>
