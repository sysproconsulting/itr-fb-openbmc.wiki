```console
> curl -s http://192.168.1.119:8080/api | jq
{
  "Actions": [],
  "Information": {
    "Description": "Yosemite RESTful API Entry",
    "version": "v0.2"
  },
  "Resources": [
    "spb",
    "logs",
    "server4",
    "bmc",
    "server1",
    "server2",
    "server3",
    "attestation",
    "mezz",
    "sensors",
    "fans"
  ]
}
```
```console
❯ curl -s http://192.168.1.119:8080/api/spb/bmc | jq
{
  "Actions": [
    "reboot"
  ],
  "Information": {
    "load-15": "1.68",
    "MTD Parts": [
      "u-boot",
      "env",
      "fit",
      "data0",
      "flash0",
      "u-bootx",
      "envx",
      "fitx",
      "datax",
      "flash1"
    ],
    "load-1": "1.89",
    "Memory Usage": "Mem: 114788K used, 132104K free, 6068K shrd, 0K buff, 77684K cached",
    "memory": {
      "Buffers": 0,
      "Cached": 77684,
      "MemAvailable": 200584,
      "Shmem": 6068,
      "MemFree": 132104,
      "MemTotal": 246892
    },
    "open-fds": "898",
    "CPU Usage": "CPU:   7% usr  28% sys   0% nic  64% idle   0% io   0% irq   0% sirq",
    "vboot": {
      "status_text": "Unsupported",
      "status": "-1"
    },
    "uptime": "8671.82",
    "At-Scale-Debug Running": false,
    "SPI1 Vendor": "Winbond",
    "Secondary Boot Triggered": false,
    "SPI0 Vendor": "Winbond",
    "TPM FW version": "NA",
    "u-boot version": "2016.07",
    "TPM TCG version": "NA",
    "load-5": "1.74",
    "MAC Addr": "24:8A:07:0D:B7:F5",
    "Uptime": "13:13:42 up  2:24,  load average: 1.88, 1.73, 1.68",
    "OpenBMC Version": "",
    "Description": "Yosemite BMC",
    "Reset Reason": "Power ON Reset",
    "kernel version": "4.1.51 #1 Thu May 20 07:11:50 UTC 2021"
  },
  "Resources": []
}
```
```console
❯ curl -s http://192.168.1.119:8080/api/logs | jq
{
  "Actions": [
    "clear"
  ],
  "Information": {
    "Logs": [
      {
        "MESSAGE": "SLED Powered OFF at Wed Dec 31 16:00:00 1969",
        "FRU#": "0",
        "APP_NAME": "front-paneld",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-05-28 08:21:48"
      },
      {
        "MESSAGE": "SLED Powered ON at Fri May 28 08:19:57 2021",
        "FRU#": "0",
        "APP_NAME": "front-paneld",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-05-28 08:21:48"
      },
      {
        "MESSAGE": "SERVER_POWER_ON successful for FRU: 3",
        "FRU#": "3",
        "APP_NAME": "power-util",
        "FRU_NAME": "slot3",
        "TIME_STAMP": "2021-05-28 10:51:14"
      },
      {
        "MESSAGE": "FRU: 6 NIC AEN Supported: 0x7, AEN Enable Mask=0x7",
        "FRU#": "6",
        "APP_NAME": "ncsid",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 10:51:21"
      },
      {
        "MESSAGE": "FRU: 6 PLDM type supported = 0x15",
        "FRU#": "6",
        "APP_NAME": "ncsid",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 10:51:21"
      },
      {
        "MESSAGE": "FRU: 6 PLDM type 0 version = 1.0.0.0",
        "FRU#": "6",
        "APP_NAME": "ncsid",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 10:51:21"
      },
      {
        "MESSAGE": "FRU: 6 PLDM type 2 version = 1.1.0.0",
        "FRU#": "6",
        "APP_NAME": "ncsid",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 10:51:21"
      },
      {
        "MESSAGE": "FRU: 6 PLDM type 4 version = 1.0.0.0",
        "FRU#": "6",
        "APP_NAME": "ncsid",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 10:51:21"
      },
      {
        "MESSAGE": "FRU: 6 PLDM sensor monitoring enabled",
        "FRU#": "6",
        "APP_NAME": "ncsid",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 10:51:21"
      },
      {
        "MESSAGE": "ASSERT: Upper Critical threshold - raised - FRU: 3, num: 0x5 curr_val: 98.00 C, thresh_val: 98.00 C, snr: SOC Temp        ",
        "FRU#": "3",
        "APP_NAME": "sensord",
        "FRU_NAME": "slot3",
        "TIME_STAMP": "2021-05-28 11:04:29"
      },
      {
        "MESSAGE": "ASSERT: Upper Critical threshold - raised - FRU: 3, num: 0x9 curr_val: 0.00 C, thresh_val: 0.00 C, snr: SOC Therm Margin",
        "FRU#": "3",
        "APP_NAME": "sensord",
        "FRU_NAME": "slot3",
       "TIME_STAMP": "2021-05-28 11:05:14"
      },
      {
        "MESSAGE": "ASSERT: Upper Critical threshold - raised - FRU: 6, num: 0x82 curr_val: 95.00 C, thresh_val: 95.00 C, snr: MEZZ_SENSOR_TEMP",
        "FRU#": "6",
        "APP_NAME": "sensord",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 11:06:39"
      },
      {
        "MESSAGE": "FRU: 3, System powered OFF",
        "FRU#": "3",
        "APP_NAME": "gpiod",
        "FRU_NAME": "slot3",
        "TIME_STAMP": "2021-05-28 11:07:08"
      },
      {
        "MESSAGE": "DEASSERT: Upper Critical threshold - settled - FRU: 6, num: 0x82 curr_val: 92.00 C, thresh_val: 95.00 C, snr: MEZZ_SENSOR_TEMP",
        "FRU#": "6",
        "APP_NAME": "sensord",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-05-28 11:07:09"
      },
      {
        "MESSAGE": "ASSERT: SOC_Thermal_Trip discrete - raised - FRU: 3, num: 0x10, snr: SYSTEM_STATUS    val: 1",
        "FRU#": "3",
        "APP_NAME": "sensord",
        "FRU_NAME": "slot3",
        "TIME_STAMP": "2021-05-28 11:07:22"
      }
    ]
  },
  "Resources": []
}
```