# Debugging Problems

## USB devices

In linux you can find a list of devices connected to your computer in the folder `/dev`

Usually your usb devices will show up as ttyUSB0 or ttyAMC0 you can search for these with  
`ls /dev/ttyUSB*`  
`ls /dev/ttyACM*`  

If you don't see your device there you can look deeper with the command `dmesg`  
* unplug your device
* plug it back in
* then run `dmesg` to see how this usb device is getting handled by your computer  

The result may look like this  

`[265330.942601] usb 8-3: new full-speed USB device number 5 using xhci_hcd   `   
`[265331.092346] usb 8-3: New USB device found, idVendor=10c4, idProduct=ea60   `   
`[265331.092354] usb 8-3: New USB device strings: Mfr=1, Product=2, SerialNumber=3   `   
`[265331.092359] usb 8-3: Product: CP2102 USB to UART Bridge Controller   `   
`[265331.092363] usb 8-3: Manufacturer: Silicon Labs   `   
`[265331.092367] usb 8-3: SerialNumber: 0001   `   
`[265331.205229] usbcore: registered new interface driver usbserial   `   
`[265331.205272] usbcore: registered new interface driver usbserial_generic   `   
`[265331.205306] usbserial: USB Serial support registered for generic   `   
`[265331.223964] usbcore: registered new interface driver cp210x   `   
`[265331.223998] usbserial: USB Serial support registered for cp210x   `   
`[265331.224053] cp210x 8-3:1.0: cp210x converter detected   `   
`[265331.224232] usb 8-3: cp210x converter now attached to ttyUSB0   `   


This example shows the device successfully recognized as ttyUSB0.   
If this does not happen you probably don't have the correct kernel module installed.   

The Jetson TX2 board is arm64 with a custom kernel and you likely don't have the driver for your device enabled in your kernel.  

Here are the steps to resolve this issue.  
* Plug the device into an 64 bit intel machine and see what drivers are used with `dmesg`   
* Use the following tutorial to get the kernel module http://www.jetsonhacks.com/2017/03/25/build-kernel-and-modules-nvidia-jetson-tx2/
* Before the make step in the tutorial edit `/usr/src/kernel/kernel-4.4/.config` and change the line of your driver from something like    
`# CONFIG_USB_SERIAL_CP210x is not set`  
to  
`CONFIG_USB_SERIAL_CP210x=y`  

