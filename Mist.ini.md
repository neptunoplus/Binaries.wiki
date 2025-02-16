# Mist.ini 

El fimware de la neptuno + permite ciertas opciones que se pueden activar o desactivar desde el fichero de configuración  Mist.ini ubicado en el raiz de la SD.

Los archivos _ini_ no distinguen entre mayúsculas y minúsculas y pueden contener varias secciones. En primer lugar, el archivo debe contener una etiqueta ```[mist]``` en la parte superior. También puede tener una sección `[cfg]`

```
[mist]
keyrah_mode=0
sdram64=0
scandoubler_disable=0 ; poner 1 si quieres sacar el video a 15khz
mouse_boot_mode=0 ; poner a 1 si el ratón no funciona bien
mouse_speed=100
joystick_ignore_hat=0
joystick_ignore_osd=0
joystick_disable_shortcuts=0
joystick0_prefer_db9=0
joystick_db9_fixed_index=0
joystick_emu_fixed_index=0
key_menu_as_rgui=0
reset_combo=0
ypbpr=0
keep_video_mode=0
led_animation=0
key_remap=04,05
key_remap=05,04
hid_button_remap=
joystick_remap=
joy_key_map=

[c16]
rom=1541KRNL
rom=KERNAL
```

## scandoubler_disable ##

```scandoubler_disable=<0|1>```

Por defecto: 0

Si el valor es 0 la señal saldrá a 31 khz, si por el contrario lo ponemos en 1 la señal saldrá a 15 khz. Muchos cores originalmente son en 15 khz, si quisiéramos usarlos en un televisión  antigua deberíamos de tenerlo activado

## csync_disable ##

```csync_disable=<0|1>```

Por defecto: 0

Si un core especificamente no soporta bien la señal de sincronismo sólo en el pin 13 y necesita la sincronía separada se debería activar poniendolo en 1.

## joystick_remap ##

```joystick_remap=<VendorID,ProductID,input mapping[,input mapping[,...]]>```

Permite reconfiguar los botones de los controladores
Aunque ya está en desuso, por el "remapping" desde el OSD

## joy_key_map ##

```joy_key_map=<joystick button code>,<USB HID keycode>```
  
Esto le permite asignar códigos de teclas USB HID (teclas del teclado) a un botón del joystick. Por ejemplo, para asignar la tecla F1 al joystick L2 (1000):
```
[mist]
joy_key_map=1000,3A
```
Puedes usar  ```joystick_remap``` para  reasignar ese botón L2 a cualquier botón de tu joystick/gamepad.



## keyrah_mode ##

```keyrah_mode=<KeyrahVIDPID>```

KeyrahVIDPID:  
```18d80002```: VendorID+ProductID para v2  
```23418037```:  VendorID+ProductID para Keyrah basado en Arduino Micro


## mouse_boot_mode ##

```mouse_boot_mode=<0|1>```

Por defecto: 0

1 usa un controlador de mouse antiguo, lo que puede resolver problemas de compatibilidad con algunos ratones.

## mouse_speed ##

```mouse_speed=<percentage>```

Por defecto: 100

El número es el porcentaje

## key_remap ##

```key_remap=<USB HID keycode>,<USB HID keycode>```

Esto te permite reasignar los códigos de teclas USB HID reportados a los cores. Ejemplo: 
```
[mist]
key_remap=04,05
key_remap=05,04
```
## rom ##

La mayoría de los cores usan una ROM por defecto llamada `<corename>.rom`. Para algunos núcleos como el núcleo c16 este archivo incluye varios archivos ROM. En el caso del c16 este fichero incluye, por ejemplo, la ROM de 16 kBytes del disquete, la ROM del kernal de 16 kBytes y la ROM básica de 16 kBytes.
y la ROM básica de 16 kBytes. Normalmente sólo están disponibles como archivos separados y el usuario tendría que combinarlos en un solo archivo.
Tal que así:
```
[c16]
rom=1541KRNL
rom=KERNAL
```

# Opciones específicas para un core #
Podemos definir unas opciones especificas a un core obviando las opciones generales definidas en el  ```[mist]``` . Para ello deberíamos de poner el nombre del core entre corchetes y debajo los valores deseados, por ejemplo:

```
[minimig]
scandoubler_disable=1
```
