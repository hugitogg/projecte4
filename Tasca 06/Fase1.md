# FASE 1: Instalación y administración de Cockpit

## 1. Introducción

Cockpit es una herramienta gráfica de administración de servidores Linux basada en web. Permite supervisar y gestionar diferentes aspectos del sistema desde un navegador, sin necesidad de utilizar continuamente la terminal.

Antes de empezar, pondremos el **adaptador 1 en NAT y el 2 en host-only**.
## 2. Instalación

Primero actualizaremos nuestra maquina virtual a la ultima version:

```
sudo apt update
sudo apt upgrade
```

Ahora instalaremos **cockpit** (*cockpit es una aplicacion que nos permitira editar configurar y ver el estado de la maquina virtual desde nuestro navegador web*):

```
sudo apt install cockpit -y
```

![imagen](img/1.png)

## 3. Acceso a Cockpit

Ahora desde el navegador pondremos esta direccion cambiando la IP de host only por la nuestra (*podemos ver nuestra ip con ip -br a*):

`https://IP-HOST-ONLY:9090`

Una vez hecho esto tendremos que iniciar sesion con **nuestro usuario y contraseña** dentro de el servior.

![imagen](img/4.png)

Al entrar probablemente te diga **"acceso limitado"** porque el usuario **no tiene permisos de root**, simplemente le daremos click al boton y luego **pondremos la contraseña de nuestro usuario y confirmar para darle acceso total a cockpit**.

![imagen](img/5.png)
![imagen](img/6.png)

## 4. Funcionalidades

Cockpit nos deja ver el rendimiento del servidor, gestionar servicios, consultar registros, administrar cuentas, revisar el almacenamiento y comprobar la configuración de red.

## 5. Pruebas realizadas

### 5.1 Creación de usuario

Cree un **nuevo usuario desde el apartado Accounts de Cockpit**. Este apartado nos permite administrar cuentas de forma gráfica sin utilizar directamente comandos de Linux, solo tenemos que configurar los apartados basicos como el home, shell y id entre otros.

![imagen](img/6.1.png)
![imagen](img/3.png)

Podemos comprobar que se haya creado en la maquina virtual con **ls /home** o con **id [usuario]**

![imagen](img/12.png)

### 5.2 Cambio de contraseña

Tambien probe modificar la contraseña de el usuario creado posteriormente por una nueva, esto entrando al usuario que queremos y dandole a **establecer contraseña**:

![imagen](img/7.png)
![imagen](img/8.png)

## 6. Incidencias

Durante la instalacion y todo el proceso de la actividad hubieron 2 incidencias en total.

### Incidencia 1: Web no segura

Al poner la url `https://IP-HOST-ONLY:9090`, google dio una advertencia de que probablemente esta pagina no era segura, esto se resolvio sencillamente dandole al boton de configuracion avanzada y a entrar igualmente al lugar inseguro.

![imagen](img/2.png)

### Incidencia 2: Proceso sin abrirse 

Al entrar a la pagina web me di cuenta de que en la barra de la isquierda salia un simbolo rojo con el numero 1, al entrar a servicios donde decia eso, el proceso **systemmd-networkmd-wait-online** no se habia iniciado de por si solo, esto lo solucione entrando al servicio y forzandolo a iniciar solo.
![imagen](img/9.png)
![imagen](img/10.png)
![imagen](img/11.png)

## 7. Conclusión

Cockpit facilita la administración de Ubuntu Server con una interfaz de web muy intuitiva. Permite consultar información del sistema y gestionar diferentes servicios de forma remota, simplificando tareas que normalmente se harian con comandos en la terminal.