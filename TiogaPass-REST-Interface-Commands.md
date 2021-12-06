```console
❯ curl -s http://192.168.1.207:8080/api | jq
{
  "Information": {
    "version": "v0.2",
    "Description": "fbtp RESTful API Entry"
  },
  "Actions": [],
  "Resources": [
    "attestation",
    "bmc",
    "fans",
    "logs",
    "sensors",
    "sled",
    "sys"
  ]
}
```
```console
❯ curl -s curl -s http://192.168.1.207:8080/api/bmc | jq
{
  "Information": {
    "load-1": "0.75",
    "Memory Usage": "Mem: 125556K used, 310160K free, 1072K shrd, 0K buff, 77468K cached",
    "At-Scale-Debug Running": false,
    "u-boot version": "2016.07",
    "MAC Addr": "0C:42:A1:19:FA:EC",
    "kernel version": "4.1.51 #1 Mon Oct 11 17:18:03 UTC 2021",
    "Description": "fbtp BMC",
    "memory": {
      "Cached": 77468,
      "MemTotal": 435716,
      "MemAvailable": 381772,
      "Shmem": 1072,
      "MemFree": 310160,
      "Buffers": 0
    },
    "Secondary Boot Triggered": false,
    "TPM FW version": "NA",
    "uptime": "1565.22",
    "load-5": "0.74",
    "MTD Parts": [
      "romx",
      "env",
      "u-boot",
      "fit",
      "data0",
      "flash1",
      "flash1rw",
      "rom",
      "envro",
      "u-bootro",
      "fitro",
      "dataro",
      "flash0"
    ],
    "mmc-info": {},
    "load-15": "0.64",
    "SPI0 Vendor": "Macronix",
    "TPM TCG version": "NA",
    "OpenBMC Version": "0.9.0",
    "SPI1 Vendor": "Macronix",
    "open-fds": "877",
    "Uptime": "10:10:07 up 26 min,  load average: 0.75, 0.74, 0.63",
    "CPU Usage": "CPU:  23% usr  25% sys   0% nic   51% idle   0% io   0% irq   0% sirq",
    "vboot": {
      "status_text": "The TPM is not enabled",
      "tpm_status": "255",
      "force_recovery": "0x00",
      "uboot_fallback_time": "not set",
      "software_enforce": "0x00",
      "hardware_enforce": "0x00",
      "status_crc": "0x4b57",
      "recovery_retried": "0x00",
      "status": "7.76",
      "recovery_boot": "0x00",
      "uboot_time": "not set",
      "cert_fallback_time": "not set",
      "cert_time": "not set"
    },
    "Reset Reason": "Power ON Reset"
  },
  "Actions": [
    "reboot"
  ],
  "Resources": []
}
```
```console
❯ curl -s http://192.168.1.207:8080/api/logs | jq
{
  "Information": {
    "Logs": [
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOG3 - FM_CPU0_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:51:58",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOAA0 - FM_CPU1_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "0"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 NIC AEN Supported: 0x7, AEN Enable Mask=0x7",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type supported = 0x15",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 0 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 2 version = 1.1.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 4 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM sensor monitoring enabled",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "2"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:51:59",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "ASSERT: Verified boot failure (7,76)",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:52:00",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "Verified boot failure reason: The TPM is not enabled",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:52:00",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered OFF at Wed Dec 31 16:00:00 1969",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:52:00",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered ON at Wed Oct 13 14:51:05 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:52:00",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOD4 - IRQ_DIMM_SAVE_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:52:01",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX6 - H_CPU1_MEMGHJ_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX5 - H_CPU0_MEMDEF_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX4 - H_CPU0_MEMABC_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOS0 - FM_THROTTLE_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOE7 - FM_CPU1_PROCHOT_LVT3_BMC_N (reason: UV)",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOB6 - PWRGD_SYS_PWROK",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX7 - H_CPU1_MEMKLM_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOE6 - FM_CPU0_PROCHOT_LVT3_BMC_N (reason: UV)",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOL0 - IRQ_UV_DETECT_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOL0 - IRQ_UV_DETECT_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 14:56:17",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOG3 - FM_CPU0_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:22",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOAA0 - FM_CPU1_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:22",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOD4 - IRQ_DIMM_SAVE_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "0"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 NIC AEN Supported: 0x7, AEN Enable Mask=0x7",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type supported = 0x15",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 0 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 2 version = 1.1.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 4 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM sensor monitoring enabled",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-10-13 15:01:23",
        "FRU#": "2"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered OFF at Wed Oct 13 14:53:22 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:24",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered ON at Wed Oct 13 15:00:49 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:24",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:25",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:25",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOD4 - IRQ_DIMM_SAVE_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:01:27",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:04:50",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOB6 - PWRGD_SYS_PWROK",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:04:50",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOB6 - PWRGD_SYS_PWROK",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:04:55",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:04:55",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:04:59",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:04:59",
        "FRU#": "0"
      },
      {
        "APP_NAME": "sensord",
        "MESSAGE": "ASSERT: Upper Critical threshold - raised - FRU: 1, num: 0xA3 curr_val: 40.04 C, thresh_val: 40.00 C, snr: MB_INLET_REMOTE_TEMP",
        "FRU_NAME": "mb",
        "TIME_STAMP": "2021-10-13 15:10:32",
        "FRU#": "1"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX7 - H_CPU1_MEMKLM_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX6 - H_CPU1_MEMGHJ_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX5 - H_CPU0_MEMDEF_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOX4 - H_CPU0_MEMABC_MEMHOT_LVT3_BMC_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOS0 - FM_THROTTLE_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOE6 - FM_CPU0_PROCHOT_LVT3_BMC_N (reason: UV)",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOB6 - PWRGD_SYS_PWROK",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOE7 - FM_CPU1_PROCHOT_LVT3_BMC_N (reason: UV)",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOL0 - IRQ_UV_DETECT_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-10-13 15:10:54",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOG3 - FM_CPU0_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:25",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOAA0 - FM_CPU1_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:25",
        "FRU#": "0"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 NIC AEN Supported: 0x7, AEN Enable Mask=0x7",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type supported = 0x15",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 0 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 2 version = 1.1.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 4 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM sensor monitoring enabled",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "2"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:26",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered OFF at Wed Oct 13 15:10:32 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:27",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered ON at Sat Dec  4 15:06:47 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:27",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:27",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "DEASSERT: GPIOD4 - IRQ_DIMM_SAVE_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:07:28",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOR5 - RST_BMC_PLTRST_BUF_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:09:37",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOB6 - PWRGD_SYS_PWROK",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 15:09:37",
        "FRU#": "0"
      },
      {
        "APP_NAME": "power-util",
        "MESSAGE": "SERVER_POWER_OFF successful for FRU: 1",
        "FRU_NAME": "mb",
        "TIME_STAMP": "2021-12-04 15:09:43",
        "FRU#": "1"
      },
      {
        "APP_NAME": "ipmid",
        "MESSAGE": "SEL Entry: FRU: 1, Record: Standard (0x02), Time: 2021-12-04 15:09:50, Sensor: ME_POWER_STATE (0x16), Event Data: (000000) RUNNING Assertion ",
        "FRU_NAME": "mb",
        "TIME_STAMP": "2021-12-04 15:09:50",
        "FRU#": "1"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOL0 - IRQ_UV_DETECT_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-04 16:48:07",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOG3 - FM_CPU0_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-06 09:44:39",
        "FRU#": "0"
      },
      {
        "APP_NAME": "gpiod",
        "MESSAGE": "ASSERT: GPIOAA0 - FM_CPU1_SKTOCC_LVT3_N",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-06 09:44:39",
        "FRU#": "0"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 NIC AEN Supported: 0x7, AEN Enable Mask=0x7",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-06 09:44:40",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type supported = 0x15",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-06 09:44:40",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 0 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-06 09:44:40",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 2 version = 1.1.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-06 09:44:40",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM type 4 version = 1.0.0.0",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-06 09:44:40",
        "FRU#": "2"
      },
      {
        "APP_NAME": "ncsid",
        "MESSAGE": "FRU: 2 PLDM sensor monitoring enabled",
        "FRU_NAME": "nic",
        "TIME_STAMP": "2021-12-06 09:44:40",
        "FRU#": "2"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered OFF at Sat Dec  4 16:07:26 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-06 09:44:41",
        "FRU#": "0"
      },
      {
        "APP_NAME": "healthd",
        "MESSAGE": "SLED Powered ON at Mon Dec  6 09:44:03 2021",
        "FRU_NAME": "all",
        "TIME_STAMP": "2021-12-06 09:44:41",
        "FRU#": "0"
      }
    ]
  },
  "Actions": [
    "clear"
  ],
  "Resources": []
}
```

```console
❯ curl -s http://192.168.1.207:8080/api/sensors | jq
{
  "Information": {
    "MB_VR_CPU1_VCCIN_TEMP": {
      "value": "NA"
    },
    "MB_HSC_IN_POWER": {
      "value": "12.00"
    },
    "MB_CPU1_DIMM_GRPC_TEMP": {
      "value": "NA"
    },
    "MB_CPU0_TEMP": {
      "value": "NA"
    },
    "MB_P3V3": {
      "value": "NA"
    },
    "MEZZ_SENSOR_TEMP": {
      "value": "53.00"
    },
    "MB_VR_CPU1_VDDQ_GRPD_VOLT": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIN_VOLT": {
      "value": "NA"
    },
    "MB_CPU0_DIMM_GRPA_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU1_VDDQ_GRPD_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIN_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU0_VSA_VOLT": {
      "value": "NA"
    },
    "MB_VR_CPU1_VDDQ_GRPC_CURR": {
      "value": "NA"
    },
    "MB_FAN0_TACH": {
      "value": "NA"
    },
    "MB_VR_CPU1_VDDQ_GRPC_TEMP": {
      "value": "NA"
    },
    "MB_CONN_P12V_INA230_PWR": {
      "value": "NA"
    },
    "MB_CPU0_DIMM_GRPB_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPB_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIO_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIO_CURR": {
      "value": "NA"
    },
    "SYSTEM_AIRFLOW": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPA_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIN_CURR": {
      "value": "NA"
    },
    "MB_OUTLET_TEMP": {
      "value": "24.00"
    },
    "MB_VR_CPU0_VSA_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU0_VSA_TEMP": {
      "value": "NA"
    },
    "MB_P3V_BAT": {
      "value": "3.07"
    },
    "MB_CPU1_TJMAX": {
      "value": "NA"
    },
    "MB_CPU0_THERM_MARGIN": {
      "value": "NA"
    },
    "MB_P3V3_STBY": {
      "value": "3.29"
    },
    "MB_VR_CPU0_VSA_CURR": {
      "value": "NA"
    },
    "MB_VR_PCH_P1V05_POWER": {
      "value": "NA"
    },
    "MB_VR_PCH_PVNN_VOLT": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPB_VOLT": {
      "value": "NA"
    },
    "MB_CONN_P12V_INA230_CURR": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIO_TEMP": {
      "value": "NA"
    },
    "MB_PCH_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPB_CURR": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIO_CURR": {
      "value": "NA"
    },
    "MB_OUTLET_REMOTE_TEMP": {
      "value": "23.12"
    },
    "MB_P1V05": {
      "value": "1.04"
    },
    "MB_VR_CPU1_VDDQ_GRPC_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPA_VOLT": {
      "value": "NA"
    },
    "MB_PVNN_PCH_STBY": {
      "value": "0.99"
    },
    "MB_VR_CPU1_VSA_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIO_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIN_TEMP": {
      "value": "NA"
    },
    "MB_CPU0_PKG_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIN_POWER": {
      "value": "NA"
    },
    "MB_VR_PCH_P1V05_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIN_CURR": {
      "value": "NA"
    },
    "MB_P5V": {
      "value": "NA"
    },
    "MB_INLET_REMOTE_TEMP": {
      "value": "28.04"
    },
    "MB_CONN_P12V_INA230_VOL": {
      "value": "NA"
    },
    "MB_VR_CPU1_VSA_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU1_VDDQ_GRPD_CURR": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIN_VOLT": {
      "value": "NA"
    },
    "MB_HOST_BOOT_TEMP": {
      "value": "NA"
    },
    "MB_VR_PCH_PVNN_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPA_TEMP": {
      "value": "NA"
    },
    "MB_CPU0_TJMAX": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIO_POWER": {
      "value": "NA"
    },
    "MB_VR_PCH_PVNN_CURR": {
      "value": "NA"
    },
    "MB_P5V_STBY": {
      "value": "4.95"
    },
    "MB_VR_CPU1_VSA_VOLT": {
      "value": "NA"
    },
    "MB_VR_PCH_P1V05_VOLT": {
      "value": "NA"
    },
    "MB_VR_CPU0_VCCIO_VOLT": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPA_CURR": {
      "value": "NA"
    },
    "MB_HSC_TEMP": {
      "value": "21.90"
    },
    "MB_CPU1_PKG_POWER": {
      "value": "NA"
    },
    "MB_INLET_TEMP": {
      "value": "35.56"
    },
    "MB_CPU1_TEMP": {
      "value": "NA"
    },
    "MB_VR_PCH_PVNN_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU0_VDDQ_GRPB_TEMP": {
      "value": "NA"
    },
    "MB_P12V": {
      "value": "12.18"
    },
    "MB_CPU1_THERM_MARGIN": {
      "value": "NA"
    },
    "MB_VR_PCH_P1V05_CURR": {
      "value": "NA"
    },
    "MB_HSC_OUT_CURR": {
      "value": "0.87"
    },
    "MB_HSC_IN_VOLT": {
      "value": "12.22"
    },
    "MB_CPU1_DIMM_GRPD_TEMP": {
      "value": "NA"
    },
    "MB_VR_CPU1_VDDQ_GRPD_POWER": {
      "value": "NA"
    },
    "MB_VR_CPU1_VSA_CURR": {
      "value": "NA"
    },
    "MB_FAN1_TACH": {
      "value": "NA"
    },
    "MB_VR_CPU1_VCCIO_VOLT": {
      "value": "NA"
    },
    "MB_VR_CPU1_VDDQ_GRPC_VOLT": {
      "value": "NA"
    }
  },
  "Actions": [
    "history-clear"
  ],
  "Resources": []
}
```