## List of Commands available in-band from BMC command line

### Configuration Utility (SEL / Boot Order / FW versions / etc)
```console
root@bmc-oob:# cfg-util --help
Usage: cfg-util <dump-all|key> <value>
       cfg-util --clear

root@bmc-oob:# cfg-util dump-all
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
root@bmc-oob:# fan-util --help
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

root@bmc-oob:# fan-util get
Fan 0 Speed: 1708 RPM (10%)
Fan 1 Speed: 1712 RPM (10%)
Fan Mode: Normal
FSCD Driver: linear_inlet(spb:sp_inlet_temp)
Sensor Fail: None
Fan Fail: None

root@bmc-oob:# fan-util set 25 0
Setting Zone 0 speed to 25%

root@bmc-oob:# fan-util set 25 1
Setting Zone 1 speed to 25%
```
### FRU Information Utility
```console
root@bmc-oob:# fruid-util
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

root@bmc-oob:# fruid-util all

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
### Logging Utility
```console
root@bmc-oob:# log-util
ERROR: RequiredError: fru is required
OpenBMC System Event Log Management Utility
Usage: log-util [OPTIONS] fru

Positionals:
  fru TEXT:{all,nic,slot1,slot2,slot3,slot4,spb,sys} REQUIRED

Options:
  -h,--help                   Print this help message and exit
  --json Needs: --print       Print SEL(s) in JSON format
[Option Group: Actions]
  Actions possible on the SEL(s)
  [Exactly 1 of the following options is required]
  Options:
    --print                     Print the SEL for the given FRU
    --clear                     Clear SEL(s) of the given FRU

root@bmc-oob:# log-util all --print
2021 May 29 08:59:11 log-util: User cleared all logs
0    all      2021-05-29 08:59:16    ipmid            : 1
3    slot3    2021-05-29 08:59:16    sensord          ASSERT: SOC_Thermal_Trip discrete - raised - FRU: 3, num: 0x10, snr: SYSTEM_STATUS    val: 1
1    slot1    2021-05-29 11:49:08    ipmid            SEL Entry: FRU: 1, Record: Unknown (0x00), Time: 2021-05-29 11:49:08, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
1    slot1    2021-05-29 11:49:14    ipmid            SEL Entry: FRU: 1, Record: Unknown (0x00), Time: 2021-05-29 11:49:14, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
1    slot1    2021-05-29 11:49:18    ipmid            SEL Entry: FRU: 1, Record: Unknown (0x00), Time: 2021-05-29 11:49:18, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
3    slot3    2021-05-29 12:02:05    gpiod            FRU: 3, System powered ON
3    slot3    2021-05-29 12:02:07    power-util       SERVER_POWER_ON successful for FRU: 3
3    slot3    2021-05-29 12:09:16    sensord          ASSERT: Upper Critical threshold - raised - FRU: 3, num: 0x5 curr_val: 100.00 C, thresh_val: 98.00 C, snr: SOC Temp
3    slot3    2021-05-29 12:09:36    sensord          ASSERT: Upper Critical threshold - raised - FRU: 3, num: 0x9 curr_val: 0.00 C, thresh_val: 0.00 C, snr: SOC Therm Margin
3    slot3    2021-05-29 12:11:25    gpiod            FRU: 3, System powered OFF
0    all      2021-05-29 17:23:57    ipmid            SEL Entry: FRU: 0, Record: Standard (0x02), Time: 2021-05-29 17:23:57, Sensor: Unknown (0xE2), Event Data: (A04880) Unknown Assertion
1    slot1    2021-05-29 17:24:16    ipmid            SEL Entry: FRU: 1, Record: Standard (0x02), Time: 2021-05-29 17:24:16, Sensor: Unknown (0xE2), Event Data: (A04880) Unknown Assertion
2    slot2    2021-05-29 17:41:03    ipmid            SEL Entry: FRU: 2, Record: Standard (0x02), Time: 2021-05-29 17:41:03, Sensor: ME_POWER_STATE (0x16), Event Data: (020000) POWER_OFF Assertion
2    slot2    2021-05-29 17:42:01    ipmid            SEL Entry: FRU: 2, Record: Standard (0x02), Time: 2021-05-29 17:42:01, Sensor: ME_POWER_STATE (0x16), Event Data: (000000) RUNNING Assertion
2    slot2    2021-05-29 18:16:04    ipmid            SEL Entry: FRU: 2, Record: Unknown (0x00), Time: 2021-05-29 18:16:04, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
2    slot2    2021-05-29 18:16:05    ipmid            SEL Entry: FRU: 2, Record: Unknown (0x00), Time: 2021-05-29 18:16:05, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
2    slot2    2021-05-29 18:16:06    ipmid            SEL Entry: FRU: 2, Record: Unknown (0x00), Time: 2021-05-29 18:16:06, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
2    slot2    2021-05-29 18:16:06    ipmid            SEL Entry: FRU: 2, Record: Unknown (0x00), Time: 2021-05-29 18:16:06, Sensor: Unknown (0x00), Event Data: (000000) Unknown Assertion
2    slot2    2021-05-29 18:25:55    gpiod            FRU: 2, System powered OFF
2    slot2    2021-05-29 18:26:01    ipmid            SEL Entry: FRU: 2, Record: Standard (0x02), Time: 2021-05-29 18:26:01, Sensor: ME_POWER_STATE (0x16), Event Data: (000000) RUNNING Assertion
2    slot2    2021-05-29 18:26:09    gpiod            FRU: 2, System powered ON

root@bmc-oob:# log-util all --clear

root@bmc-oob:# log-util all --print
2021 Jun 07 12:32:44 log-util: User cleared all logs
```

### ME (Management Engine) Utility
```console
- Get device id with raw command
root@bmc-oob:# me-util slot1 0x18 0x1
50 01 03 03 02 21 57 01 00 06 0B 03 10 00 01

- Get Host(ME) time with raw command
root@bmc-oob:# me-util slot1 0x28 0x48
94 6F E8 60

- Get Host(ME) status with raw command
root@bmc-oob:~# me-util slot1 0x18 0x4
55 00

- Set Host(ME) reset with raw command
root@bmc-oob:~# me-util slot1 0x18 0x02

- Set Host(ME) firmware in recovery mode with raw command
root@bmc-oob:~# me-util slot1 0xb8 0xdf 0x57 0x01 0x00 0x01
57 01 00

- Set Host(ME) firmware in normal mode with raw command
root@bmc-oob:~# me-util slot1 0xb8 0xdf 0x57 0x01 0x00 0x02
57 01 00
```
### Power Utility
```console
root@bmc-oob:# power-util
Usage: power-util [ slot1, slot2, slot3, slot4 ] 
[ status, graceful-shutdown, off, on, reset, cycle, 12V-off, 12V-on, 12V-cycle ]
Usage: power-util sled-cycle

root@bmc-oob:/usr/local/bin# power-util slot1 status
Power status for fru 1 : ON
```
