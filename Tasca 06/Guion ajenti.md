# Instal·lació i configuració d'Ajenti

**Alumne:** Hugo Camp

**Activitat:** Administració avançada i monitorització de servidors Linux

**Empresa:** Núvol Clar Serveis

## Introducció

En aquesta activitat he instal·lat i configurat Ajenti en un servidor Ubuntu Server. L'objectiu és conèixer una eina gràfica que permet administrar i supervisar un servidor Linux des d'un navegador web.

Ajenti facilita la consulta d'informació del sistema i la gestió de diferents serveis i recursos del servidor.

## Instal·lació

Primer he actualitzat el sistema operatiu amb les comandes `sudo apt update` i `sudo apt upgrade -y`.

A continuació, he instal·lat l'eina `curl` i he executat l'instal·lador oficial d'Ajenti amb aquestas 2 comandes.
![img1](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20163615.png)


Aquesta comanda descarrega i executa l'script oficial d'instal·lació d'Ajenti. Com que executa un script amb permisos d'administrador, comprova que l'adreça sigui la del repositori oficial.
![img2](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20164034.png)

Instalat correctament
![img3](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20165312.png)

Aquesta comanda descarrega l'script oficial d'instal·lació d'Ajenti des de GitHub i el guarda al directori actual amb el nom install-venv.sh.
![img4](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20165329.png)

Aquesta comanda modifica el fitxer install-venv.sh i substitueix totes les aparicions de ntpdate per ntpsec-ntpdate. Això serveix per adaptar l'script a la dependència utilitzada pel sistema.
![img5](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20165344.png)

Després de completar la instal·lació, he comprovat que el servei Ajenti estava actiu mitjançant `sudo systemctl status ajenti`.
![img6](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20170038.png)

Comprovar el port d'Ajenti, Ajenti utilitza habitualment el port 8000 i accedeix mitjançant HTTPS. 
Ajenti 2.2.17 documentation

Si apareix una línia amb el port 8000, significa que hi ha un procés escoltant aquest port.
![img7](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20170123%20-%20còpia.png)

Per accedir a Ajenti, he consultat l'adreça IP de la interfície host-only del servidor amb la comanda `ip a`.
![img8](/Tasca%2006/img/Captura%20de%20pantalla%202026-11-23%20163459.png)

## Accés a la interfície web

Des del navegador del PC amfitrió, he introduït l'adreça de ip a i HTTPS del servidor amb el port 8000.
![img9](/Tasca%2006/img/Captura%20de%20pantalla%202026-12-02%20181415.png)

Ara haurem de iniciar sesio amb el vostre ususri i contrasenya de ubunto 
![img10](/Tasca%2006/img/Captura%20de%20pantalla%202026-12-02%20181744.png)

Una vegada iniciada la sessió, he pogut observar el panell principal i les diferents opcions de gestió.
![img11](/Tasca%2006/img/Captura%20de%20pantalla%202026-12-02%20182112.png)

Ara haurem de instalar el plugin de users al ubunto amb aquesta comande de aqui com es veu a la imatge sudo /opt/ajenti/bin/python3 -m pip install ajenti.plugin.auth-users
![img13](/Tasca%2006/img/Captura%20de%20pantalla%202026-12-02%20190244.png)

I ara per finalitzar amb el usuari de root haurem de crear un usuari que es digui provaajenti en la opcio de crear del canto 
![img12](/Tasca%2006/img/Captura%20de%20pantalla%202026-12-02%20193913.png)

## Incidències

Va costar molt la part de ubunto ja que eran comandes las quals mai habia realitzat i eran coses noves que vaig descubrir i no entenia molt


## Conclusió

Ajenti és una eina de gestió gràfica que permet administrar un servidor Linux de manera més visual i accessible.

Considero que pot ser útil per facilitar algunes tasques habituals de supervisió i administració. Tot i això, és important mantenir la seguretat del servidor i continuar coneixent les comandes del terminal, ja que no totes les funcions estan disponibles des de la interfície gràfica.