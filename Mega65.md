## Mega65 (Altera) para Neptuno +

### Portado por Fernando Mosquera @ Benitoss

#### Preparación de la SD

------------------------------------

1 Copiar el core en una SD en blanco(FAT32) y renombradlo a core.rbf

2 Meterlo en la neptUNO+, arrancará el core automaticamente , antes de que llegue a arrancar mantener pulsado en el teclado la tecla ALT izquierda

3 Aparecera un Menu con 3 opciones, elegir la número 2 SDCARD FDISK+/FORMAT UTILITY
![photo_2024-05-31_20-41-51](https://github.com/user-attachments/assets/3a554c1f-e8c9-4785-814e-954c276f9111)

4 Aparecera una pantalla con los datos de vuestra SD, seleccionais 1 para la SD1 y tecleais "DELETE EVERYTHING" y enter. La SD se formateará y creará un particioón oculta usada para salvar la configuración del core y otra para meter los ficheros.
![sdcard_util](https://github.com/user-attachments/assets/de06126d-cb8d-47ca-8554-996195e330b1)



5 Apagar la neptUNO+, sacar la SD y copiar en ella los ficheros de la SD del github (SD_Mega65_files_without_ROM), volvéis a copiar el core renombreado a core.rbf y también la ROM (MEGA65.ROM)

6 Meter la SD en la neptUNO+, encenderla y a disfrutar de este magnífico core
![photo_2024-08-06_19-44-08](https://github.com/user-attachments/assets/3beb629c-4ef4-4229-90ee-f26e06f0ac8b)

7 Si quereis configurar algo más, arrancar de nuevo la neptuno+ con el ALT izquierda pulsado y os aparecerea un menu como este. Cambiad a vuestro antojo
![photo_2024-05-31_20-53-51](https://github.com/user-attachments/assets/7af378c1-dba1-4b9c-a35d-f60d8bfd88c8)

#### Notas

---------------

* Usar Teclado y raton PS2

* Mandos db9

* El RTC y la Ethernet en espera de un Addon

