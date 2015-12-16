<sub>Read about **Hermes** in [[ENGLISH]]</sub>

Tabla de contenidos
==

* [1 Hermes hace que el hardware se exprese](#Hermes)
* [2 ¿Cómo funciona?](#funciona)
* [3 Hermes en acción](#Accion)
* [4 Dispositivos soportados por Hermes](#Dispositivos)
* [5 Próximos pasos](#Proximos)
* [6 Créditos](#Creditos)
 
<a name="Hermes" />
Hermes hace que el hardware se exprese
=
 [[Image:English-hermes_ico_256.png|Hermes]] 
Cuando conectas un dispositivo -una webcam, una disco USB, etc- resulta muy útil saber que el sistema lo ha detectado, si va a funcionar correctamente y qué podemos hacer con él.


En pocas palabras **Hermes** es un agente de usuario que trabaja en segundo plano y que desempeña las siguientes funciones:

 
* **detección** de dispositivos que se conectan y desconectan a través del puerto USB
* **detección** de la inserción y extracción de discos en el lector de CD/DVD
* **notificación** al usuario de la detección de dichos eventos por parte del sistema operativo
* **ejecución** de rutinas específicas asociadas a cada dispositivo, como el montaje de un sistema de ficheros externo
 
Esperamos que lo encuentre tan útil como nosotros!!

<a name="funciona" /> 
¿Cómo funciona?
=
 
**Hermes** se basa en dos componentes básicos del sistema operativo: **HAL** definido por el proyecto freedesktop.org y **Notifications**. Del primero obtiene la alerta de la conexión y desconexión de dispositivos así como la información necesaria para identificar el dispositivo en cuestión. Del segundo obtiene los mecanismos necesarios para presentar en el espacio de trabajo del usuario la información relativa a los eventos de conexión y desconexión detectados.


**HAL (Hardware Abstraction Layer)** [[http://www.freedesktop.org/wiki/HAL]] o Capa de Abstracción de Hardware es un elemento del sistema operativo que funciona como una interfaz entre el software y el hardware del sistema. Cuando se emplea HAL, las aplicaciones no acceden directamente al hardware sino que lo hacen a la capa abstracta provista por HAL. De este modo, se permite que las aplicaciones sean independientes del hardware porque abstraen información acerca de tales sistemas, como lo son las cachés, los buses de E/S y las interrupciones, y usan estos datos para darle al software una forma de interactuar con los requerimientos específicos del hardware sobre el que deba correr.


**Notifications** es un componente del sistema que define mecanismos de notificación en pantalla y que puede ser usado por las aplicaciones para mandar información al usuario.


Por otro lado **Hermes** dispone de una base de datos de dispositivos (denominados actores) contra la que compara la información del dispositivo proporcionada por HAL y de la que extrae las instrucciones que deben ser llevadas a cabo en cada caso.

 <a name="Accion" />
Hermes en acción
=
 
A continuación se muestran algunas capturas de ventanas que ilustran algunas de las funcionalidades más destacadas de **Hermes**.


Puede lanzar **Hermes** desde el menu **Sistema** &gt; **Administración** &gt; **Asistente de Acciones Hermes**


[[Image:600px-Wiki-menus_1.png|]]


**Hermes** se ejecuta por defecto cada vez que inicia una sesión. Puede comprobar si **Hermes** está funcionando observando si aparece el logotipo en la barra de iconos superior derecha, junto al control de volumen o a la hora.


[[Image:600px-Wiki-hermes1.png|]]


Cada vez que **Hermes** detecta la conexión de un dispositivo por el puerto USB y si es capaz de identificarlo, lanza una notificación emergente en la esquina inferior derecha indicando sobre la conexión del nuevo dispositivo.


[[Image:600px-Wiki-mouse_on.png|]]


Igualmente, cuando algún dispositivo USB se desconecta, **Hermes** lanza la correspondiente notificación.


[[Image:600px-Wiki-mouse_off.png|]]


Adicionalmente, si el dispositivo conectado corresponde a un sistema de ficheros extraible, además de la notificación de conexión, **Hermes** realiza el montaje del sistema de ficheros en el directorio correspondiente y ofrece un acceso directo a dicho punto de montaje mediante un boton incorporado en el propio área de notificación.


[[Image:600px-Wiki-usb_on.png|]]


Cuando se detecta la desconexión, además de la notificación, **Hermes** procede a desmontar el sistema de archivos del dispositivo.


[[Image:600px-Wiki-usb_off.png|]]


Si, por ejemplo, el dispositivo conectado es un lector de tarjetas inteligentes, **Hermes** notifica el evento y adicionalmente ofrece la posibilidad de lanzar la instalación de un certificado digital que pudiera estar presente en una tarjeta insertada en el lector.


[[Image:600px-Wiki-c3po_on.png|]]


Una vez se cierra la notificación emergente, que por motivos operativos tiene una duración limitada, se puede acceder a las acciones proporcionadas por **Hermes** sobre dicho dispositivo haciendo click sobre el logo de hermes en la barra de iconos superior derecha.


[[Image:600px-Wiki-acciones_2.png|]]


La desconexión del lector de tarjetas, también se notifica de la manera habitual.


[[Image:600px-Wiki-c3po_off.png|]]


Otra de las funciones de **Hermes** consiste en aumentar la lista de nuevos dispositivos soportados. Para ello se ofrece al usuario una herramienta para que pueda extraer la información con la que el dispositivo desconocido se identifica ante el sistema, que genera un fichero que el usuario puede remitir a los desarrolladores de **Hermes** para que pueda ser estudiado.


Esta funcionalidad se lanza también desde el menú **Sistema** &gt; **Administración** &gt; **Informe sobre nuevos dispositivos (Hermes)**


[[Image:600px-Wiki-menus_2.png|]]


Y mediante una serie de ventanas se ofrecen al usuario las instrucciones a seguir para finalmente obtener un fichero de texto en el que se incluido una copia de la huella del nuevo dispositivo.


[[Image:600px-Wiki-druid_1.png|]] [[Image:600px-Wiki-druid_2.png|]] [[Image:600px-Wiki-druid_3.png|]]


Este sería el fichero a remitir a los desarrolladores de **Hermes**.


[[Image:600px-Wiki-druid_4.png|]]

<a name="Dispositivos" /> 
Dispositivos soportados por Hermes
=
 
Actualmente el conjunto de dispositivos usb soportados por Hermes se agrupa en las siguientes categorías:

 
* **dvb-t:** receptores de televisión digital terrestre (TDT)
* **pcmcia:** tarjetas de memoria PCMCIA
* **usbmouse:** ratones USB
* **bluetooth:** receptores bluetooth
* **pda:** agendas electrónicas
* **usbprinter:** impresoras USB
* **g3g:** modems 3G tanto USB como PCMCIA
* **sdcard:** lectores USB de tarjetas SD
* **usbsanescanner:** escaneres USB (sólo los soportados por el proyecto SANE)
* **C3pocardreader:** lector de tarjetas inteligentes (se soporta el DNIe)
* **usbtablet:** tabletas digitalizadoras USB
* **usbwebcam:** cámaras web USB
* **camera:** cámaras de fotografías conectadas por USB
* **ipod:** reproductores MP3 de Apple.
* **usbjoystick:** palancas de juegos USB
* **usbkeyboard:** teclados USB
* **wifinetwork:** tarjetas USB de red inalámbrica (WIFI)
 
 <a name="Proximos" />
Próximos pasos
=
 <a name="Creditos" />
Créditos
=
 
**Hermes** es un proyecto desarrollado dentro del proyecto Guadalinex [http://www.guadalinex.org]([http://www.guadalinex.org]), licenciado como software libre bajo la Licencia Pública General versión 3 de GNU (GNU GPL v3) por la Consejería de Innovación, Ciencia y Empresa de la Junta de Andalucía.

  

