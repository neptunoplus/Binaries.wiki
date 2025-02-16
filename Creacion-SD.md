# Creación de una SD desde cero para Neptuno +  
  
Neptuno + soporta Exfat/Fat32, sin embargo, algunos cores no funcionan bien bajo exfat, por lo que recomiendo encarecidamente formatear en Fat32.  
  
  
# Ficheros necesarios  
  
El único fichero necesario para que la Neptuno + arranque y de video es el core menú. Si bien hace falta el mist.ini, éste se crea automáticamente al arrancar por primer vez la SD con el core menú renombrado a core.rbf  
  
## Organización de la SD  
  
La estructura de la SD es una mera cuestión de personalización, uso y optimización. Podemos optar por una SD que contenga "todo" o por el contrario hacer SDs dedicadas o temáticas. Por ejemplo una SD sólo para el ZXNEXT o una SD sólo para consolas.  
Yo, sin embargo, siempre he optado por la estructura clásica:  
  
* Arcades  
* Ordenadores/Computers  
* Consolas/Consoles  
  
  
  
## Creación de carpetas y atributos de ficheros  
  
Si has comenzado a probar a hacer tu SD, te habrás dado cuenta que la nueva carpeta no aparece en el menú. Aunque parezca a simple vista muy complicado la verdad es que no lo es tanto, sólo hay que recurrir a nuestro viejo amigo el CMD. En resumen, para que aparezca una carpeta/fichero creada por primera vez sólo hay que cambiarle los atributos por los de sistema. También es muy útil esconder algún fichero que no queremos que aparezcan con el atributo de oculto. Esto es muy útil en los arcades, lo mas aconsejable es ocultar los RBFs y hacer visibles los ARC, puesto que un sólo RBF puede tener varios juegos que se cargan por sus respectivos ARCs.  
  
Para asignarle el atributo de sistema a la carpeta Arcades bastaría con esto en el CMD:  
  
Attrib +s f:\Arcades  
  
Para asignarle el atributo oculto a un RBF bastaría con los siguiente:  
  
Attrib +h f:\Arcades\jtgng.rbf  
  
Ni que decir tiene que con -s -h quitamos de nuevo los atributos


## Como organizar los juegos de cada sistema

Hay dos opciones principalmente:

1.- La primera sería hacer una carpeta para todos los sistemas. El inconveniente es que generalmente hay que ir buscando las roms (la primera vez que se arranca la neptuno +) navegando hasta la carpeta correcta.

2.- Algunos Cores (no todos) tienen una carpeta asignada por defecto. Por ejemplo megadrive siempre va a mirar automaticamente en la carpeta GENESIS en la raiz de la SD. El inconveniente es que la tarjeta queda menos limpia a la vista y algo más liosa para meter roms nuevas.  

Por supuesto, las directrices que hay que seguir se especifican en cada uno de los cores. Por lo que es recomendable leerse los readme.md de cada uno de ellos para no cometer errores.