
determinare il device con mount o giù di li

eseguire il comando dalla directory dove si vuole creare il disco virtuale

`sudo VBoxManage internalcommands createrawvmdk -rawdisk /dev/sdX -filename USB_BOOT.vmdk`

poi 

`sudo chown paolo:paolo USB*`


poi (abilita la scrittura di /dev/sdX )
`TO DO .....`

creare la macchina virtuale con il disco appena creato..


per windows

[per windows](http://www.howtogeek.com/187721/how-to-boot-from-a-usb-drive-in-virtualbox/)


[per windows _2](https://www.pendrivelinux.com/boot-a-usb-flash-drive-in-virtualbox/)