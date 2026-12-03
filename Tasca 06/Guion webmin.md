# Guia d'ús: Webmin a ubuntu server


**Feta per Max Cuní**


## Introducció


Webmin és una de les eines d'administració de sistemes basada en web més clàssiques, robustes i completes per a entorns Unix i Linux. A diferència d'opcions modernes i lleugeres com Cockpit, Webmin actua com un unic panell de control integral que permet gestionar no només el propi sistema, sinó tota una col·lecció de serveis a través de mòduls configurables.


El principal problema és que la seva interfície és menys intuïtiva i més complexa que la de Cockpit, i que és una aplicació força més pesada, amb més dependències i que consumeix més recursos del sistema.


## Guia


La instal·lació de Webmin a Ubuntu Server és una mica més complexa que la de Cockpit al no usar els repositoris oficials d'Ubuntu. L'opció més senzilla és anar a la seva pàgina web i copiar les comandes d'instal·lació: (recordem que necessitem una interficie NAT activa per poder accedir)  
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh 


![](img/webmin/webmin1.png)
sudo sh webmin-setup-repo.sh 


![](img/webmin/webmin2.png)
sudo apt install webmin --install-recommends 


![](img/webmin/webmin3.png)


Un cop instal·lat, fem ip -br a i mirem la ip que tinguem a l’adaptador pont de la màquina, en el meu cas 192.168.56.101/24  


![](img/webmin/webmin4.png)


un cop apuntada anem al nostre navegador de confiança i escribim[ https://<IP>:10000 ](amb la nostra ip, en el meu cas[ https://192.168.56.101:10000 ])


![](img/webmin/webmin5.png)


Un cop entrem, al ser una ip desconeguda, ens advertira de que és una pagina no segura, aqui hem de clicar a “mostrar configuració avançada”, i seguidament a “continua per accedir a…”  


![](img/webmin/webmin6.png)


Un cop dins, posem l’usuari i la contrasenya de l’usuari de la màquina virtual per registrar-nos  


![](img/webmin/webmin7.png)


I seguidament podrem veure l’interficie de gestió del servidor, aqui és d’es d’on podrem analitzar amb cura i detall el servidor  


![](img/webmin/webmin8.png)


Anem a fer una prova per entendre l’eina actualitzant paquets del servidor, si hi han actualitzacions pendents veurem una icona d’alerta a la secció de notificacions  


![](img/webmin/webmin9.png)


fent-hi clic podrem veure la llista detallada dels paquets per actualitzar, podrem seleccionar o descartar els paquets que volguem, i seguidament clicar a “update selected packages” per actualitzar el paquets seleccionats  


![](img/webmin/webmin10.png)


També podrem veure amb detall el progrés d’instal·lacció  


![](img/webmin/webmin11.png)


Per acabar d’aplicar totes les actualitzacions, podrem també reiniciar el servidor des de la mateixa pagina  


![](img/webmin/webmin12.png)


Quan ho fem podrem veure en directe com es reinicia el nostre servidor  


![](img/webmin/webmin13.png)


Ara com a una altra prova crearem un usuari, obrirem el panell lateral, anirem a sistema, i clicarem a usuaris i grups  


![](img/webmin/webmin14.png)


Si mirem a sota podrem veure un botó de crear un nou usuari  


![](img/webmin/webmin15.png)


Dins d’aquest menú podrem configurar gairebé tots els paràmetres que un usuari pot necessitar, nom, contrasenya, shell, home directory, caducitat de contrasenya, entre altres  


![](img/webmin/webmin16.png)


un cop acabats baixem fins a sota de tot i li donem a “create”  


![](img/webmin/webmin17.png)


Un cop fet el podrem trobar a la nostra maquina llest per treballar  


![](img/webmin/webmin18.png)


També apareixerà al final de la llista dins del gestor webmin  


![](img/webmin/webmin19.png)


Si hi cliquem podrem modificar els paràmetres de la mateixa manera que els hem configurat en crear-los, com per exemple cambiar-li la contrasenya  


![](img/webmin/webmin20.png)


En conclusió, Webmin és una eina molt útil per gestionar i monitoritzar Ubuntu Server, ja que permet administrar serveis, usuaris, i configuracions de xarxa d'una manera més senzilla i visual, sense haver de dependre constantment de la terminal. Això facilita la feina dels administradors i estalvia temps en moltes tasques. Tot i això, també té alguns inconvenients, com ara al dependre d'una interfície web, pot presentar riscos de seguretat si no es configura correctament i no sempre ofereix totes les possibilitats que permet la gestió directa utilitzant la terminal. Per tant, és una bona eina per simplificar l'administració d'un servidor, però és important conèixer també els mètodes tradicionals per tenir control complet del sistema.