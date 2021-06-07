## List of Commands available in-band from BMC command line

### Configuration Utility (SEL / Boot Order / FW versions / etc)
```console
root@bmc-oob:/usr/local/bin# cfg-util --help
Usage: cfg-util <dump-all|key> <value>
       cfg-util --clear

root@bmc-oob:/usr/local/bin# cfg-util dump-all
pwr_server1_last_state:on
pwr_server2_last_state:on
pwr_server3_last_state:off
pwr_server4_last_state:off
sysfw_ver_slot1:014954525f4d4f4e4f4c414b455f444556
sysfw_ver_slot2:014954525f4d4f4e4f4c414b455f444556
sysfw_ver_slot3:0
sysfw_ver_slot4:014954525f4d4f4e4f4c414b455f444556
identify_sled:off
identify_slot1:off
identify_slot2:off
identify_slot3:off
identify_slot4:off
timestamp_sled:1623089917
slot1_por_cfg:lps
slot2_por_cfg:lps
slot3_por_cfg:lps
slot4_por_cfg:lps
slot1_sensor_health:1
slot2_sensor_health:1
slot3_sensor_health:1
slot4_sensor_health:1
spb_sensor_health:1
nic_sensor_health:1
slot1_sel_error:1
slot2_sel_error:1
slot3_sel_error:1
slot4_sel_error:1
slot1_boot_order:000102ffffff
slot2_boot_order:000102ffffff
slot3_boot_order:000000000000
slot4_boot_order:000209ffffff
```
### Fan Utility
```console
root@bmc-oob:/usr/local/bin# fan-util --help
Fan Util
Usage: fan-util [OPTIONS] [SUBCOMMAND]

Options:
  -h,--help

Subcommands:
set
  set the pwm of a Fan
  Positionals:
    pwm UINT:INT in [0 - 100] REQUIRED
                                %% pwm to set
    fan INT:INT in [0 - 1]      Fan to set pwm for

get
  get the pwm of a Fan
  Positionals:
    fan INT:INT in [0 - 1]      Fan

get-drivers

root@bmc-oob:/usr/local/bin# fan-util get
Fan 0 Speed: 1708 RPM (10%)
Fan 1 Speed: 1712 RPM (10%)
Fan Mode: Normal
FSCD Driver: linear_inlet(spb:sp_inlet_temp)
Sensor Fail: None
Fan Fail: None

root@bmc-oob:/usr/local/bin# fan-util set 25 0
Setting Zone 0 speed to 25%

root@bmc-oob:/usr/local/bin# fan-util set 25 1
Setting Zone 1 speed to 25%
```
### FRU Information Utility
```console
root@bmc-oob:/usr/local/bin# fruid-util
Usage: fruid-util [ all, slot1, slot2, slot3, slot4, spb, nic ] [--json]
Usage: fruid-util [ slot1, slot2, slot3, slot4, spb, nic ] [--dump | --write ] <file>
Usage: fruid-util [ slot1, slot2, slot3, slot4, spb, nic ] --modify <field> <data> <file>
       [field] : CPN  (Chassis Part Number)
                       e.g., fruid-util fru1 --modify --CPN "xxxxx" xxx.bin
                 CSN  (Chassis Serial Number)
                 CCD1 (Chassis Custom Data 1)
                 CCD2 (Chassis Custom Data 2)
                 CCD3 (Chassis Custom Data 3)
                 CCD4 (Chassis Custom Data 4)
                 CCD5 (Chassis Custom Data 5)
                 CCD6 (Chassis Custom Data 6)
                 BMD  (Board Mfg Date)
                       e.g., fruid-util fru1 --modify --BMD "$( date +%s -d "2018-01-01 17:00:00" )" xxx.bin
                 BM   (Board Manufacturer)
                 BP   (Board Product Number)
                 BSN  (Board Serial Number)
                 BPN  (Board Part Number)
                 BFI  (Board FRU ID)
                 BCD1 (Board Custom Data 1)
                 BCD2 (Board Custom Data 2)
                 BCD3 (Board Custom Data 3)
                 BCD4 (Board Custom Data 4)
                 BCD5 (Board Custom Data 5)
                 BCD6 (Board Custom Data 6)
                 PM   (Product Manufacturer)
                 PN   (Product Name)
                 PPN  (Product Part Number)
                 PV   (Product Version)
                 PSN  (Product Serial Number)
                 PAT  (Product Asset Tag)
                 PFI  (Product FRU ID)
                 PCD1 (Product Custom Data 1)
                 PCD2 (Product Custom Data 2)
                 PCD3 (Product Custom Data 3)
                 PCD4 (Product Custom Data 4)
                 PCD5 (Product Custom Data 5)
                 PCD6 (Product Custom Data 6)

root@bmc-oob:/usr/local/bin# fruid-util all

FRU Information           : MonoLake Board 1
---------------           : ------------------
Board Mfg Date            : Tue Jun  7 23:03:00 2016
Board Mfg                 : Quanta
Board Product             : Mono Lake-M.2 SATA
Board Serial              : 1PL61501870
Board Part Number         : 31F20MB00Y0
Board FRU ID              : FRU Ver 0.18
Board Custom Data 1       : 02-000178
Product Manufacturer      : Quanta
Product Name              : Mono Lake-M.2 SATA
Product Part Number       : 20F20BU01G0
Product Version           : YoMo01
Product Serial            : QTFCPL6160041
Product Asset Tag         : 2825420
Product Custom Data 1     : 01-002066
Product Custom Data 2     : MP

FRU Information           : MonoLake Board 2
---------------           : ------------------
Board Mfg Date            : Tue Jun  7 23:03:00 2016
Board Mfg                 : Quanta
Board Product             : Mono Lake-M.2 SATA
Board Serial              : 1PL61501678
Board Part Number         : 31F20MB00Y0
Board FRU ID              : FRU Ver 0.18
Board Custom Data 1       : 02-000178
Product Manufacturer      : Quanta
Product Name              : Mono Lake-M.2 SATA
Product Part Number       : 20F20BU01G0
Product Version           : YoMo01
Product Serial            : QTFCPL6160041
Product Asset Tag         : 2825420
Product Custom Data 1     : 01-002066
Product Custom Data 2     : MP

FRU Information           : MonoLake Board 3
---------------           : ------------------
Board Mfg Date            : Tue Jun  7 23:03:00 2016
Board Mfg                 : Quanta
Board Product             : Mono Lake-M.2 SATA
Board Serial              : 1PL61503103
Board Part Number         : 31F20MB00Y0
Board FRU ID              : FRU Ver 0.18
Board Custom Data 1       : 02-000178
Product Manufacturer      : Quanta
Product Name              : Mono Lake-M.2 SATA
Product Part Number       : 20F20BU01G0
Product Version           : YoMo01
Product Serial            : QTFCPL6160041
Product Asset Tag         : 2825420
Product Custom Data 1     : 01-002066
Product Custom Data 2     : MP

FRU Information           : MonoLake Board 4
---------------           : ------------------
Board Mfg Date            : Mon Oct  3 19:48:00 2016
Board Mfg                 : Quanta
Board Product             : Mono Lake-M.2 SATA
Board Serial              : 1PL63212195
Board Part Number         : 31F20MB00Y0
Board FRU ID              : FRU Ver 0.18
Board Custom Data 1       : 02-000178
Product Manufacturer      : Quanta
Product Name              : Mono Lake-M.2 SATA
Product Part Number       : 20F20BU02B0
Product Version           : YoMo01
Product Serial            : QTFCPL633049E
Product Asset Tag         : 3100288
Product Custom Data 1     : 01-002155
Product Custom Data 2     : MP

FRU Information           : Side Plane Board
---------------           : ------------------
Chassis Type              : Rack Mount Chassis
Chassis Part Number       : 33F20MTFB20
Chassis Serial Number     : CNE33F20MTFB206842B01MA
Board Mfg Date            : Mon Oct  3 19:47:00 2016
Board Mfg                 : Quanta
Board Product             : Yosemite
Board Serial              : WPL63100730
Board Part Number         : 3VF20IB0010
Board FRU ID              : FRU Ver 0.18
Board Custom Data 1       : 19-000655
Product Manufacturer      : Quanta
Product Name              : Yosemite
Product Part Number       : 20F20BU02B0
Product Version           :
Product Serial            : QTFCPL633036B
Product Asset Tag         : 3100483
Product Custom Data 1     : 01-002155
Product Custom Data 2     : MP

FRU Information           : CX4 NIC
---------------           : ------------------
Board Mfg Date            : Thu Aug 11 21:31:00 2016
Board Mfg                 : Mellanox
Board Product             : Mellanox-ConnectX-4 Lx
Board Serial              : MT1617X23229
Board Part Number         : MCX4431M-GCAN_FB
Board FRU ID              : FRU Ver 0.01
Board Custom Data 1       : 19-000573
Product Manufacturer      : Mellanox
Product Name              : Mellanox-ConnectX-4 Lx
Product Part Number       : 1HY9ZZZ067K
Product Serial            : BPL63200126
Product Custom Data 1     : 19-000591
Product Custom Data 2     : MP
Product Custom Data 3     : ConnectX-4 Lx
```
