$ export PATH=$(pwd)/arm-eabi-4.6/bin:$PATH

$ export ARCH=arm

$ export SUBARCH=arm

$ export CROSS_COMPILE=arm-eabi-

$ make tegra3_qc750_android_defconfig

$ make menuconfig

     Security options  --->

             [*] Enable TF Driver 

         < Exit > 

       < Exit > 

     < Yes >


Kernel binary path: arch/arm/boot/zImage 


