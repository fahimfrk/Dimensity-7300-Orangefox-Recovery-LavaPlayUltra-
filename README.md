# WHY THIS PROJECT
I started this project as a timepass and also to experience the painful process of a compilation of rom.I went through a lot of struggles like 
bootlooping,debugging,finding correct .ko files and fixing broken dependencies.

## Development
Right now ,I have successfully compiled twrp for my device and it is being under rigorous tesiting process and if i feel to release recovery after fixing the problems ,i will share with you guys.

# Device Tree - Lava Play Ultra 5g 
## Specifications


##### MODEL       -LXX521
##### NAME        -LAVA PLAY ULTRA
##### PROCESSOR   -MEDIATEK DIMENSITY 7300
##### STORAGE     -6/8GB 128GB UFS 3.1
##### DISPLAY     -1200*2400 (AMOLED)
##### OS          -ANDROID 15 VNDK 14

## WORKING ON Orange Fox 12.1
- Booting (`vendor_boot`)
- Display & touch
- ADB
- Fastbootd
- TrustKernel TEE (`VERIFY_STATE: 1`)
- `/data` FBE decryption (PIN / password / pattern)
- Multi-user detection (User `0` / User `10`)
- MTP / USB file transfer
- USB OTG / SD card support
- Backup & restore
- ZIP / OTA flashing

## BUGS
###### Find & tell me.
###### CANT INSTALL ZIP FILES (WORKING ON IT)

## DEVICE TREE
If you want to build twrp recovery for dimensity 7300 soc ,you can freely clone my repo and make neccessary changes into it.
### Dont try to compile as it is on here,because this device tree is highly specific for LAVA PLAY ULTRA 5G.

## CREDITS AND THANK
###### ---XDA DEVELOPERS (for the references)

