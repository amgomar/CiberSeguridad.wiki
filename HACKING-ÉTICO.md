Esta página esta dedicada al Hacking ético


# Fase Reconocimiento y escaneos

## Reconocimiento activo


Reconocimiento activo 

es un método de recopilación de información en el que las herramientas utilizadas realmente envían sondas a la red o sistemas de destino para obtener respuestas que luego se utilizan para determinar la postura de la red o sistema. Estas sondas pueden usar varios protocolos y múltiples niveles de agresividad, generalmente en función de lo que se escanea y cuándo. Por ejemplo, es posible que esté escaneando un dispositivo como una impresora que no tiene una pila TCP/IP muy robusta o hardware de red. Al enviar sondas activas, puede bloquear dicho dispositivo. La mayoría de los dispositivos modernos no tienen este problema; sin embargo, es posible, por lo que al realizar un escaneo activo, debe ser consciente de esto y ajustar la configuración de su escáner en consecuencia.
```
Las herramientas y métodos de reconocimiento activos comunes incluyen lo siguiente:

• Host enumeration
• Network enumeration
• User enumeration
• Group enumeration
• Network share enumeration
• Web page enumeration
• Application enumeration
• Service enumeration
• Packet crafting

```


##   Reconocimiento pasivo


Reconocimiento pasivo 
es un método de recopilación de información en el que las herramientas no interactúan directamente con el dispositivo o red de destino. Existen múltiples métodos de reconocimiento pasivo. Algunos implican el uso de bases de datos de terceros para recopilar información. Otros también usan herramientas de tal manera que no serán detectadas por el objetivo. Estas herramientas, en particular, funcionan simplemente escuchando el tráfico en la red y utilizando inteligencia para deducir información sobre la comunicación del dispositivo en la red. Este enfoque es mucho menos invasivo en una red, y es muy poco probable que este tipo de reconocimiento bloquee un sistema como una impresora. Debido a que no produce ningún tráfico, también es poco probable que se detecte y no levanta ninguna bandera en la red que está inspeccionando.Otro escenario en el que un escáner pasivo sería útil sería para un probador de penetración que necesita realizar análisis en una red de producción que no se puede interrumpir. La técnica de reconocimiento pasivo que utilice depende del tipo de información que desee obtener. Uno de los aspectos más importantes de aprender sobre las pruebas de penetración es desarrollar una buena metodología que lo ayude a seleccionar las herramientas y tecnologías adecuadas para usar durante el compromiso.Uno de los aspectos más importantes de aprender sobre las pruebas de penetración es desarrollar una buena metodología que lo ayude a seleccionar las herramientas y tecnologías adecuadas para usar durante el compromiso.Uno de los aspectos más importantes de aprender sobre las pruebas de penetración es desarrollar una buena metodología que lo ayude a seleccionar las herramientas y tecnologías adecuadas para usar durante el compromiso.
 

```
Las herramientas y métodos comunes de reconocimiento pasivo incluyen lo siguiente:

• Domain enumeration
• Packet inspection
• Open-source intelligence (OSINT)
• Recon-ng
• Eavesdropping
```

##  Herramientas Reconocimiento


* **Recon-ng -->** Recon-ng es un marco OSINT que es similar al marco de explotación Metasploit o el Social-Engineering Tooklit (SET). Si consta de una serie de módulos que se pueden ejecutar en sus propios espacios de trabajo. Los módulos se pueden configurar para ejecutarse con configuraciones de opciones que son específicas del módulo. Esto simplifica la ejecución de Recon-ng en la línea de comandos porque las opciones para los módulos se establecen de forma independiente dentro del espacio de trabajo. Cuando ejecuta el módulo, utiliza esta configuración para realizar sus búsquedas.

Como su nombre indica, Recon-ng se utiliza para realizar una amplia gama de actividades de reconocimiento en diferentes configuraciones que usted proporciona. Algunos módulos están disponibles con la instalación de Kali y otros están disponibles para su descarga e instalación en el mercado de módulos Recon-ng.
-  recurso web https://www.nosolohacking.info/recon-ng-parte4-administrando-api-keys/

* **Eavesdropping**
* **https://osintframework.com/**
* **SpiderFoot**  --> Es un escáner OSINT automatizado. Está incluido con Kali. SpiderFoot consulta más de 1000 fuentes de información abierta y presenta los resultados en una GUI fácil de usar. SpiderFoot también se puede ejecutar desde una consola. SpiderFoot siembra su escaneo con uno de los siguientes:


