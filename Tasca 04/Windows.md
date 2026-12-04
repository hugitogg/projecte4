# 2. Espais d'emmagatzematge a Windows 11

## 1. Introducció

En aquesta pràctica hem treballat amb els Espais d'emmagatzematge de Windows 11 (Storage Spaces). Aquesta eina permet agrupar diferents discos físics i crear espais virtuals amb diferents sistemes de protecció de dades.

L'objectiu és conèixer les diferents configuracions de resiliència: mirall bidireccional, paritat i mirall triple.

## 2. Preparació dels discos virtuals

Primer hem apagat la màquina virtual de Windows 11 i hem entrat a la configuració de VirtualBox.

A l'apartat d'emmagatzematge hem creat tres discos durs virtuals de 10 GB cadascun, en format VDI i amb assignació dinàmica.

Després hem iniciat Windows 11 i hem obert l'Administració de discos per comprovar que els tres discos apareixien correctament.

**Captura 1: Discos virtuals creats a VirtualBox.**

**Captura 2: Discos detectats a Windows 11.**

## 3. Creació del Storage Pool

Un cop preparats els discos, hem obert el Panell de control de Windows i hem accedit a Sistema i seguretat > Espais d'emmagatzematge.

Hem seleccionat l'opció per crear un grup d'emmagatzematge nou i hem marcat els tres discos de 10 GB.

Després hem creat el grup amb el nom `PoolWindows`.

El grup disposa d'una capacitat física aproximada de 30 GB.

**Captura 3: Creació del grup d'emmagatzematge amb tres discos.**

## 4. Configuració del mirall bidireccional

A continuació hem creat un espai d'emmagatzematge anomenat `Mirall`, seleccionant el tipus de resiliència de mirall bidireccional.

Aquesta configuració guarda dues còpies de les dades en discos diferents. D'aquesta manera, si un dels discos falla, les dades poden continuar disponibles grà