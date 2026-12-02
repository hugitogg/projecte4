# Instal·lació i configuració d'Ajenti

**Alumne:** Hugo Camp

**Activitat:** Administració avançada i monitorització de servidors Linux

**Empresa:** Núvol Clar Serveis

## Introducció

En aquesta activitat he instal·lat i configurat Ajenti en un servidor Ubuntu Server. 

Ajenti facilita la consulta d'informació del sistema i la gestió de diferents serveis i recursos del servidor.

## Instal·lació

Primer he actualitzat el sistema operatiu amb les comandes `sudo apt update` i `sudo apt upgrade -y`.

A continuació, he instal·lat l'eina `curl` i he executat l'instal·lador oficial d'Ajenti en un entorn virtual de Python.

Després de completar la instal·lació, he comprovat que el servei Ajenti estava actiu mitjançant `sudo systemctl status ajenti`.

Per accedir a Ajenti, he consultat l'adreça IP de la interfície host-only del servidor amb la comanda `ip a`.

## Accés a la interfície web

Per accedir a Ajenti, he consultat l'adreça IP de la interfície host-only del servidor amb la comanda ip a.

Des del navegador del PC amfitrió, he introduït l'adreça HTTPS del servidor amb el port 8000.

Una vegada iniciada la sessió, he pogut observar el panell principal i les diferents opcions de gestió.

## Incidències



## Conclusió

Ajenti és una eina de gestió gràfica que permet administrar un servidor Linux de manera més visual i accessible.

Considero que pot ser útil per facilitar algunes tasques habituals de supervisió i administració. Tot i això, és important mantenir la seguretat del servidor i continuar coneixent les comandes del terminal, ja que no totes les funcions estan disponibles des de la interfície gràfica.