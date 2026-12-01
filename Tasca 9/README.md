# Tasca 09: Instal·lant un servidor de noms
Presentació de l'activitat
Després de l’experiència de formació, els nostres clients de Digicore estan satisfets amb la nostra feina i ens encarreguen la implantació des de zero dels seus serveis de DNS interns.

Actualment, l’agència fa servir adreces IP per accedir als seus servidors de desenvolupament, bases de dades i eines de gestió interna. Aquest mètode dificulta el treball diari:

Usabilitat deficient: els empleats han de memoritzar o buscar constantment adreces IP, com ara 192.168.10.25.
Manteniment feixuc: quan un servidor canvia d’IP, cal revisar les aplicacions que hi accedeixen directament amb aquesta adreça.
Identificació dels serveis: els noms permeten reconèixer més fàcilment quin recurs es vol utilitzar.
La nostra missió és implementar un sistema de noms de domini (DNS) intern perquè els equips puguin localitzar els serveis de l’agència mitjançant noms fàcils de recordar.

### El vostre repte
Utilitzareu BIND9 per instal·lar i configurar un servidor DNS primari en un sistema Linux. Creareu una zona directa, per resoldre noms a adreces IP, i una zona inversa, per consultar el nom associat a una IP.

Per fer la prova de concepte, usareu el domini digicore-XX.test, on XX serà el vostre número de llista. A més, cada servidor allotjarà una zona secundària del domini d’un company o companya de l’equip.

Pas previ: prepareu un Ubuntu Server amb 4 GB de RAM i 20 GB de disc. La màquina virtual tindrà una interfície en adaptador pont i una segona en host-only. El professorat indicarà els paràmetres de xarxa a l’inici del repte. Instal·leu BIND9 i el servei SSH per administrar el servidor i copiar els fitxers de configuració al vostre repositori de GitHub.





## ACTIVITAT AQUI: 
[enllaç](https://drive.google.com/file/d/16A6fujSA0C9xw2758vLFwEvfzCZlWZH9/view?usp=sharing)