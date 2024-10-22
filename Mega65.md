## Mega65 (Altera) para Neptuno +

### Portado por Fernando Mosquera @ Benitoss

#### Preparación de la SD

------------------------------------

1 Copiar el core en una SD en blanco(FAT32) y renombradlo a core.rbf

  Copy the core to a blank SD (FAT32) and rename it to core.rbf.

2 Meterlo en la neptUNO+, arrancará el core automaticamente , antes de que llegue a arrancar mantener pulsado en el teclado la tecla ALT izquierda

  Insert it in the neptUNO+, it will start the core automatically, before it starts, press and hold the left ALT key on the keyboard.

3 Aparecera un Menu con 3 opciones, elegir la número 2 SDCARD FDISK+/FORMAT UTILITY
 
 Menu will appear with 3 options, choose the number 2 SDCARD FDISK+/FORMAT UTILITY
![photo_2024-05-31_20-41-51](https://github.com/user-attachments/assets/3a554c1f-e8c9-4785-814e-954c276f9111)

4 Aparecera una pantalla con los datos de vuestra SD, seleccionais 1 para la SD1 y tecleais "DELETE EVERYTHING" y enter. La SD se formateará y creará un partición oculta usada para salvar la configuración del core y otra para meter los ficheros.

A screen will appear with the data of your SD, select 1 for SD1 and type “DELETE EVERYTHING” and enter. The SD will be formatted and will create a hidden partition used to save the core configuration and another one to store the files.

![sdcard_util](https://github.com/user-attachments/assets/de06126d-cb8d-47ca-8554-996195e330b1)



5 Apagar la neptUNO+, sacar la SD y copiar en ella los ficheros de la SD del github (SD_Mega65_files_without_ROM), volvéis a copiar el core renombrado a core.rbf y también la ROM (MEGA65.ROM)

Turn off the neptUNO+, remove the SD and copy the SD files from the github (SD_Mega65_files_without_ROM), copy again the core renamed to core.rbf and also the ROM (MEGA65.ROM).

6 Meter la SD en la neptUNO+, encenderla y a disfrutar de este magnífico core

Put the SD card in the neptUNO+, turn it on and enjoy this magnificent core.

![photo_2024-08-06_19-44-08](https://github.com/user-attachments/assets/3beb629c-4ef4-4229-90ee-f26e06f0ac8b)

7 Si quereis configurar algo más, arrancar de nuevo la neptuno+ con el ALT izquierda pulsado y os aparecerá un menu como este. Cambiad a vuestro antojo

If you want to configure something else, start neptune+ again with ALT left pressed and you will get a menu like this. Change as you wish

![photo_2024-05-31_20-53-51](https://github.com/user-attachments/assets/7af378c1-dba1-4b9c-a35d-f60d8bfd88c8)

#### Notas

---------------

* Usar Teclado y ratón PS2 / Use PS2 keyboard and mouse

* Mandos db9 / db9 joys

* El RTC y la Ethernet en espera de un Addon / RTC and Ethernet on standby for Addon

