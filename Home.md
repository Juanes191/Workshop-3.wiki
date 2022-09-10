# TALLER No.3
# Diagnostico de funcionamiento de una Red LAN emppleando Comandos de red TCP/IP

## Procedimiento Primera Parte:

ipconfig: Este comando de diagnóstico nos muestra todos los valores actuales de configuración de red TCP/IP, además este comando resulta muy útil en sistemas que ejecutan DHCP, debido a que permite a los usuarios determinar que valores de configuración TCP/IP ha establecido DHCP. Igualmente cabe aclarar que este comando tiene otras opciones como: IPCONFIG /all, IPCONFIG /release, IPCONFIG /renew, IPCONFIG /displaydns, IPCONFIG /flushdns, IPCONFIG /registerdns, IPCONFIG /showclassid, IPCONFIG /setclassid,  IPCONFIG /allcompartments /all.[1]

ping:Es una utilidad de diagnóstico que rastrea los paquetes de una red y comprueba el estado de las conexiones establecidas con uno o varios hosts remotos. Por lo que para hacer lo anterior envía paquetes de eco ICMP al equipo y recibe paquetes de respuesta de eco, además de esto tiene otras tareas como esperan un máximo de un segundo cada paquete enviado e imprimir el número de paquetes transmitidos y recibidos. Para poder ejecutarlo es necesario abrir una consola o ventana de comandos e invocar el comando desde el símbolo del sistema.[1]

tracert: Este comando es el encargado de trazar la ruta seguida por los paquetes TCP/O+IP desde el equipo hasta otro equipo remoto, este comando utiliza la petición de eco IMCP y los mensajes de respuesta para producir informes de líneas de comando acerca de cada encaminador o router que se cruza y del tiempo y vuelta RTT de cada salto. Esto se da debido a que cada encaminador de la ruta de acceso debe decrementar el periodo de vida de un paquete al menos en 1 para enviarlo, de forma que en el periodo de vida sea un número de saltos, cuando el número de saltos sea 0 se supondrá que el router debe devolver al sistema de origen un mensaje ICMP el cual indica que se ha excedido el tiempo de vida en caso contrario, cuando es 1 significa que el origen y el destino están en la misma red de área local.[1]

netstat: Este comando de red muestra las estadísticas del protocolo y el estado de las conexiones actuales de la red tcp/ip. Su formato puede variar entre : -a(Muestra todas las conexiones y puertos de escucha. Normalmente no se muestran las conexiones de servidor), -e(Muestra estadísticas relativas a Ethernet. Puede combinarse con la opción -s), -n(Muestra las direcciones y los números de los puertos en formato numérico (en lugar de buscar nombres)), -s(Muestra estadísticas de cada protocolo. De manera predeterminada, se muestran las estadísticas correspondientes a TCP, UDP, ICMP e IP. La opción -p puede utilizarse para especificar un subconjunto de los valores predeterminados), -p(Muestra conexiones correspondientes al protocolo especificado mediante protocolo; el protocolo puede ser tcp o udp. Si se utiliza con la opción -s para mostrar las estadísticas de cada protocolo, protocolo puede ser tcp, udp, icmp o ip), -r(Muestra el contenido de la tabla de enrutamiento. Es equivalente a route print).[1]

pathping: Es una herramienta de diagnóstico fácil de usar que se basa en sus predecesores e tracert y ping y se describe como una evolución de estos dos con capacidades todavía más amplias, esta sirve para obtener información sobre el tráfico de datos y para comprobar la disponibilidad de determinados hosts en una red. Los análisis de pathping suelen ser un paso importante para iniciar la adopción de medidas concretas encaminadas a la optimización de la red y la resolución de problemas. Para el análisis de la red, la herramienta de línea de comandos utiliza la función ICMP.[2]

telnet:Este comando nos permite acceder en modo terminal a un host remoto. Además este también nos permite ver si un servicio TCP funciona en un servidor remoto especificando después de la dirección IP el número de puerto TCP. De esta manera logramos verificar el servicio SMPT.[6]

net:Este comando se utiliza para establecer la configuración de políticas en el equipo local, como políticas de la cuenta y políticas de las contraseñas. Este comando es inutilizables en el controlador de dominio. Este comando, solo se usa en el equipo local. Al momento de escribir el comando, podemos observar que la configuración predeterminada de las políticas de bloqueo de cuentas y las políticas de las contraseñas en el equipo local varían dependiendo según el rol del equipo, si el equipo está unido a un dominio, la configuración del dominio tendrá efecto y solo se mostrara la configuración de dicho dominio. La configuración del resto será la configuración local si no viene del GPO de dominó.[11]

route:Con este comando se controlan las tablas de enrutamiento de la red. En el caso cuando lo utilizamos con el comando add, se establece una ruta de forma permanente para todos los inicios del sistema. De manera predeterminada, las rutas no se conservan al momento de reiniciar el sistema. Cuando se hace uso en conjunto con el comando print, se muestra la lista de rutas persistentes registradas. En el caso de los demás (delete, change) se omite, ya que siempre toman las rutas permanentes adecuadas.[1]

arp: Este comando nos permite ver y modificar las tablas de traducción de direcciones lógicas a direcciones físicas. Este comando muestra las entradas actuales en la tabla ARP mediante una consulta de TCP/IP. Si se especifica dir_inet, solo se mostrarán las direcciones IP y físicas del equipo especificado. El Arp muestra y modifica entradas en el ARP de caché, el cual contiene una o más tablas que se utilizan para almacenar direcciones IP y sus resueltos Token Ring Ethernet o direcciones físicas. Existe un cuadro diferente para cada Ehtehernet o Token Ring adaptador de red instalado en su ordenador.[1]

nbtstat: Este comando muestra las estadísticas del protocolo NetBIOS sobre TCP/IP (NetBT), las tablas de nombres NetBios para el equipo local y los equipos remotos, y la memoria caché de nombres NetBIOS. Igualmente este comando nos permite actualizar la caché de nombres NetBIOS y los nombres registrados con Windows Internet Name Sevice (WINS). Este comando el cual se usa sin ningún parámetro, muestra información de mucha ayuda. Tenemos acceso a este comando si el protocolo de Internet (TCP/IP) está instalado como un componente en las propiedades de un adaptador de red en Conexiones de red.[8]

netsh:Este comando designa una interfaz entre el usuario y el sistema operativo que permite la administración y configuración de las redes locales y remotas. Las aplicaciones de este comando van desde la configuración del cortafuegos de Windows, pasando por la gestión de redes LAN y WLAN, hasta las configuraciones IP y de servidores. Aparte de esto, sirve para proteger las infraestructuras de red contra ataques externos. La herramienta de línea de comandos sirve igualmente para diagnosticar problemas en la red y repararlos. Una de sus grandes ventajas de netsh es que las tareas de administración de la red pueden realizarse de manera particularmente rápida y cómoda y, además automatizarse con un script.[9]

getmac:Este comando nos devuelve la dirección de control de acceso multimedia (MAC) y la lista de protocolos de red asociados a cada dirección para todas las tarjetas de red de cada equipo, ya sea de manera local o a través de una red. Este comando es muy útil cuando se desea escribir la dirección MAC en un analizar de red o cuando se necesita saber que protocolos están actualmente en uso en cada adaptador de red de un equipo.[10]

## Procedimiento Segunda Parte:

a. Un administrador de red digita el comando de red mostrado en la Figura 1. ¿Qué significa la dirección de red que se encuentra entre los cor

R: La dirección de red que se encuentra entre los corchetes es la dirección IP de la página web con la que el host quiere hacer contacto

b. Un administrador de red digita el comando de red mostrado en la Figura 2. ¿Qué quiere decir Tiempo de espera agotado para esta solicitud?

R:  Tiempo de espera agotado para esta solicitud significa que no se recibió ningún mensaje de la solicitud de eco en el tiempo predeterminado de 1 segundo. [3]


c. Un administrador de red digita el comando de red mostrado en la Figura 3. Explique el significado de: (1) bytes=32, (2) tiempo=7ms, y (3) TTL=64.
 
R: El TTL(Time to Live) es el número de saltos que ha tenido que hacer un paquete en diferentes routers hasta llegar a su destino, el tiempo indica la cantidad de tiempo desde que enviamos y recibimos la respuesta de un destino y finalmente, “bytes” representan el número de bytes (Caracteres ASCII) que un ordenador envía al destino para un destino y este debe recibir respuesta en la misma cantidad de bytes enviados.[4]

d. Un administrador de red digita el comando de red mostrado en la Figura 4. ¿Qué direcciones IP y físicas se muestran en la figura? ¿Qué significa direccionamiento dinámico? 

R:
Son las direcciones IP y MAC de cada computador conectado en la red y el estado dinámico hace referencia a: “una dirección IP dinámica es una dirección IP que el ISP permite utilizar en forma temporal a un usuario. Si una dirección dinámica no está en uso, puede ser asignada automáticamente a un dispositivo diferente. Las direcciones IP dinámicas se asignan a través de DHCP o PPPoE.”.[5]

e. Un administrador de red digita el comando de red mostrado en la Figura 5. Explique los términos Destino de red, Máscara de red, Puerta de acceso, Interfaz, Métrica. 

Destino de red es el destino de la ruta, la máscara de red es la máscara de la red destino. La máscara de red junto con el destino de red definen el conjunto de nodos a los que se dirige la ruta, la puerta de enlace o gateway es la dirección IP del router que debe resolver. Si la puerta de enlace coincide con la red local el destino se alcanza inmediatamente por alguno de los interfaces de red local, la interfaz es la dirección IP o nombre de interfaz de red por el que se deben enviar los paquetes de datos para alcanzar la puerta  de enlace, la métrica es el parámetro que establece el coste telemático que supone enviar el paquete por esta ruta.[7]

f. Un administrador de red digita el comando de red mostrado en la Figura 6. ¿Para qué sirve esa información? ¿Realiza la misma función de netstat –p TCP? 

R: La información que se muestra es el listado de conexiones activas y abiertas , nos permite identificar las tablas de ruta de la interfase de red local y sus salidas y el netstat -p indica que muestra un protocolo específico. 

g. Un administrador de red digita el comando de red mostrado en la Figura 7. ¿Qué significa Traza? ¿Qué indica el número de saltos? ¿Qué significa el <1 ms en cada salto? ¿Para qué se realiza una Traza?¿En qué momento es útil utilizar el comando Tracert? 

Una traza es un paquete de tipo eco que recopila la información de se envía y se recibe entre uno o más puntos, el número de saltos es un estimado del número de equipos intermedios que se encuentran en el medio hasta llegar al <targetname> indicado.el <1 ms en cada salto se refiere a que el tiempo de latencia es <1ms, La traza identifica todos los equipos en una red, así como la latencia que existe hasta los diferentes puntos, el comando “Tracert” es útil para averiguar si hay algún problema de conexión en el camino hacia una otro punto de la red.[12]

## Conclusión:

Todo el conocimiento que hemos adquirido y que estamos obteniendo día a día es de vital importancia para nuestro desarrollo tanto profesional como personal, ya que además tenemos a futuro la posibilidad de llegar trabajar manejando redes donde requerimos manipular ciertas redes para poder asegurar las redes y poder evaluar su rendimiento, calidad y seguridad. Igualmente es de vital importancia el lograr comprender los conceptos básicos para Windows  y en su mayoría todo el trasfondo de las redes, ya que es algo que nos rodea día a día y siempre tiene un impacto directo en nuestras vidas ya sea en el momento en que estamos destacando en nuestra casa viendo vídeos desde un celular o en la universidad haciendo trabajas desde nuestros computadores.

## Referencias:

[1]4. Comandos y utilidades TCP/IP - Redes locales y globales. https://sites.google.com/site/redeslocalesyglobales/4-configuracion-de-red/1-sistema-operativo-de-red/4-comandos-y-utilidades-tcp-ip.

[2]«Utilizar pathping para identificar problemas de transferencia de datos». IONOS Digital Guide,https://www.ionos.es/digitalguide/servidores/configuracion/pathping/.

[3] Unixmen.com. Recuperado el 9 de septiembre de 2022, de https://www.unixmen.com/all-about-ping-command/.

[4]What is byte time and TTL in Ping? (s/f). Quora. Recuperado el 10 de septiembre de 2022, de https://www.quora.com/What-is-byte-time-and-TTL-in-Ping.

[5]Direcciones IP Estáticas y Dinámicas. (s/f). Watchguard.com. Recuperado el 10 de septiembre de 2022, de https://www.watchguard.com/help/docs/fireware/12/es-419/Content/es-419/overview/networksecurity/ip_address_static_dyn_c.html.

[6]Irene_Burn. Todos los comandos TCP/IP para Windows que debes conocer.https://es.ccm.net/ordenadores/redes/1212-comandos-tcp-ip-para-windows/.

[7]3. Configuración del enrutamiento y tablas de enrutamiento - Redes locales y globales. (s/f). Google.com. Recuperado el 10 de septiembre de 2022, de https://sites.google.com/site/redeslocalesyglobales/2-aspectos-fisicos/5-dispositivos-de-interconexion-de-redes/6-router/3-configuracion-del-enrutamiento.

[8]JasonGerend. nbtstat.https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/nbtstat.

[9]«Administrar redes con Netsh». IONOS Digital Guide,https://www.ionos.es/digitalguide/servidores/herramientas/netsh/.

[10]JasonGerend. getmac.https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/getmac.

[11]Deland-Han. Comandos de red para sistemas operativos - Windows Server.https://docs.microsoft.com/es-es/troubleshoot/windows-server/networking/net-commands-on-operating-systems.

[12]Espinosa, O. (2019, diciembre 8). En qué consiste el comando Tracert o Traceroute. RedesZone. https://www.redeszone.net/tutoriales/internet/que-es-comando-tracert-traceroute/.

