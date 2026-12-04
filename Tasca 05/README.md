# DRP: Pla de còpies
## Presentació de l'activitat
Introducció al cas
"Muntatges i Serveis Tècnics SL" és una petita empresa dedicada a la instal·lació i manteniment d'equips industrials. L'empresa disposa de la següent infraestructura informàtica:

Servidor de Fitxers (Ubuntu Server): Conté tota la documentació crítica:

## Documents de Projectes: Plànols, especificacions tècniques (300 GB, creixement moderat).
Bases de Dades (Comptabilitat i Clients): Crítiques i d'ús diari (20 GB, canvi constant).
Carpetes Personals dels Usuaris: Per a la feina diària (100 GB).
10 Equips Clients (Windows 11): Els usuaris treballen majoritàriament amb fitxers del servidor, però alguns tècnics guarden de forma temporal informes i altres arxius importants a la carpeta Documents.

Connexió a Internet: Fibra òptica de 600 Mbps (simètrica).

Un anàlisi dels requisits de recuperació permet determinar les necessitats específiques per a la gestió de les còpies de seguretat:

## Temps de Recuperació (RTO): Les dades de Comptabilitat/Clients han d'estar disponibles en menys de 4 hores.
Pèrdua de Dades Admesa (RPO): Es pot admetre una pèrdua màxima de 24 hores per a la majoria de dades, però les dades de Comptabilitat/Clients no poden perdre més de 4 hores de treball.
Retenció: Cal guardar les dades amb un historial d'almenys un mes.