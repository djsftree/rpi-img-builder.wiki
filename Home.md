Welcome to the rpi-img-builder wiki!

to do list

```

add "isolcpus=3" to cmdline.txt

apt install cpufrequtils
cpufreq-set -g performance
for gov in /sys/devices/system/cpu/cpu[0-9]*/cpufreq/scaling_governor; do echo "performance" | sudo tee $gov >/dev/null; done
cat /sys/devices/system/cpu/cpu[0-3]/cpufreq/cpuinfo_cur_freq

config.txt
arm_freq=800
sdram_freq=400
core_freq=400
gpu_freq=300
over_voltage=-4
over_voltage_sdram=-4
gpu_mem=16 

[ ] check network interfaces
[ ] first boot script to set EtherCAT conf automagically

```