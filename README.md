# acer-wmi-battery

> **Linux 7.4 and later include their own `acer-wmi-battery` driver**
> ([source](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/acer-wmi-battery.c),
> built when `CONFIG_ACER_WMI_BATTERY` is enabled). Prefer it on those kernels;
> see [Linux 7.4 and later](#linux-74-and-later).

## Description

This repository contains an experimental Linux kernel driver for the
battery health control WMI interface of Acer laptops.  It can be used
to control two battery-related features of Acer laptops that Acer
provides through the Acer Care Center on Windows: a health mode that
limits the battery charge to 80% with the goal of preserving your
battery's capacity and a battery calibration mode which puts your
battery through a controlled charge-discharge cycle to provide more
accurate battery capacity estimates. It can also be used to read the
battery temperature.

The driver has been developed on an Acer Swift 3
(SF314-34) laptop. Users have reported that it also works on other Acer laptops.
A list of those models can be found [here](MODELS.md).
Any feedback on how it works on Acer laptops not found on this list is appreciated.

## Building

Make sure that you have the kernel headers for your kernel installed
and type `make` in the cloned project directory. In more detail,
on a Debian or Ubuntu system, you can build by:
```
sudo apt install build-essential linux-headers-$(uname -r) git
git clone https://github.com/jadfreex/acer-wmi-battery.git
cd acer-wmi-battery
make
```

This builds for the running kernel. To build for another one, use
`make KVERSION=<kernel release>` or `make KDIR=<kernel build directory>`.

## Installing with DKMS

[DKMS](https://github.com/dkms-project/dkms) can rebuild the module
automatically for new kernels. With DKMS installed, run from the cloned
directory:
```
sudo dkms add .
sudo dkms install acer-wmi-battery/0.1
sudo modprobe acer-wmi-battery
```
The module declares an alias for the WMI device, so once installed it should
also be loaded automatically at boot. DKMS will not build it for Linux 7.4 or
later.

DKMS works on a copy of the sources, so after updating the repository, remove
the module and install it again. To remove it:
```
sudo dkms remove acer-wmi-battery/0.1 --all
sudo rm -r /usr/src/acer-wmi-battery-0.1
```

## Using

Loading the module without any parameters does not
change any health or calibration mode settings of your system:

```
sudo insmod acer-wmi-battery.ko
```

### Health mode

The charge limit can then be enabled as follows:
```
echo 1 | sudo tee /sys/bus/wmi/drivers/acer-wmi-battery/health_mode
```

Alternatively, you can enable it at module initialization
time:
```
sudo insmod acer-wmi-battery.ko enable_health_mode=1
```

The current setting can be read as follows:
```
cat /sys/bus/wmi/drivers/acer-wmi-battery/health_mode
```
`1` means that the limit is enabled, `0` that it is disabled and `-1` that the
laptop does not support it. The value is read from the firmware when the module
is loaded and after each write through the module.

To remove the charge limit:
```
echo 0 | sudo tee /sys/bus/wmi/drivers/acer-wmi-battery/health_mode
```
Writing fails with an error if the laptop does not support the mode or if the
firmware does not accept the request.

### Calibration mode

Before attempting the battery calibration, connect
your laptop to a power supply. The calibration mode
can be started as follows:
```
echo 1 | sudo tee /sys/bus/wmi/drivers/acer-wmi-battery/calibration_mode
```

The calibration disables health mode and charges
to 100%. Then it discharges and recharges the battery
once. This can take a long time and for accurate
capacity estimates the laptop should not be used
during this process. After the discharge-charge cycle
the calibration mode should be manually disabled
since the WMI event that indicates the completion
of the calibration is not yet handled by the module:
```
echo 0 | sudo tee /sys/bus/wmi/drivers/acer-wmi-battery/calibration_mode
```

### Battery Temperature

The temperature of the battery in millidegree Celsius can be read as follows:
```
cat /sys/bus/wmi/drivers/acer-wmi-battery/temperature
```

### Linux 7.4 and later

The in-kernel driver does not have the `health_mode` file. It adds
`charge_types` to the battery (`BAT0` or `BAT1`), where `Long_Life` is the
equivalent of health mode:
```
cat /sys/class/power_supply/BAT1/charge_types
echo Long_Life | sudo tee /sys/class/power_supply/BAT1/charge_types  # enable limit
echo Standard | sudo tee /sys/class/power_supply/BAT1/charge_types   # remove limit
```
It reports the battery temperature, in tenths of a degree Celsius, in the
`temp` file of the same directory. It has no calibration mode.

The kernel only offers `charge_types` on the models listed in its source. On
other laptops it can be forced, at your own risk (this taints the kernel):
```
sudo modprobe -r acer-wmi-battery
sudo modprobe acer-wmi-battery force=1
```
To keep that setting, put `options acer-wmi-battery force=1` in a file under
`/etc/modprobe.d/`.

### Related work

There exists [another driver](https://github.com/maxco2/acer-battery-wmi) with
similar functionality of which I have not been aware when starting the work
on this driver. See this [issue](https://github.com/frederik-h/acer-wmi-battery/issues/2) for discussion.
