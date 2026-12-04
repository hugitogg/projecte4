# 2. Espais d'emmagatzematge a Windows 11

## 1. Introducció

En aquesta pràctica hem treballat amb els Espais d'emmagatzematge de Windows 11 (Storage Spaces). Aquesta eina permet agrupar diferents discos físics i crear espais virtuals amb diferents sistemes de protecció de dades.

L'objectiu és conèixer les diferents configuracions de resiliència: mirall bidireccional, paritat i mirall triple.

## 2. Preparació dels discos virtuals

Primer hem apagat la màquina virtual de Windows 11 i hem entrat a la configuració de VirtualBox
A l'apartat d'emmagatzematge hem creat tres discos durs virtuals de 10 GB cadascun, en format VDI i amb assignació dinàmica.
![img1](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20162625.png)

Després hem iniciat Windows 11 i hem obert l'Administració de discos per comprovar que els tres discos apareixien correctament.

![img2](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20165259.png)

## 3. Creació del Storage Pool

Un cop preparats els discos, hem obert el Panell de control de Windows i hem accedit a Sistema i seguretat > Espais d'emmagatzematge
Hem seleccionat l'opció per crear un grup d'emmagatzematge nou i hem marcat els tres discos de 10 GB.
![img3](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20165514.png)
![img4](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20165801.png)
![img5](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20165830.png)

Després hem creat el grup amb el nom `PoolWindows`.

El grup disposa d'una capacitat física aproximada de 30 GB.

![img6](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20170807.png)
## 4. Configuració del mirall bidireccional

A continuació hem creat un espai d'emmagatzematge anomenat `Mirall`, seleccionant el tipus de resiliència de mirall bidireccional.

Aquesta configuració afageix 2 discos nous . D'aquesta manera, si un dels discos falla, les dades poden continuar disponibles grà
![img7](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20171257.png)
![img8](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20171517.png)
![img9](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20171702.png)
![img10](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20171918.png)

## 5. Comandes Powershell

Per Finalitzar i veure que tot esta be haurem de fer aquestas ultimas 3 comandes desde el powershell
![img11](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20172103.png)
![img12](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20172322.png)
![img13](/Tasca%2004/img/Captura%20de%20pantalla%202026-12-04%20172344.png)