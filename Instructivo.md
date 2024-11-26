# Instructivo
A continuación se explica paso a paso cómo descargar, configurar y ejecutar la aplicación web a partir del repositorio de GitHub.

***

## Requisitos previos:
En primer lugar, el dispositivo en que se desea ejecutar la aplicación debe contar con las siguientes dependencias instaladas y habilitadas:

- git
- pip
- python

- libpq
- _[Recomendado]_ Entorno virtual de python (virtualenv, venv, … ) 

- Base de Datos: PostgreSQL 
- Interfaz de la BD: pgAdmin

A modo de guía, se anexan las versiones utilizadas por el equipo para el desarrollo. Recomendamos su uso, en cuanto se ha probado su funcionamiento.

Adicionalmente, es necesario contar con permisos de superusuario o administrador dentro del equipo donde se trabajará, puesto que hará falta para la instalación de software y modificación de configuraciones del proyecto.

<br>

**Consideraciones:**
- En caso de estar trabajando en una distribución de Linux que haga distinción entre python y python3, reemplazar el comando _python_ por _python3_.


***

<br>

## Configuración Inicial del Proyecto:

**1. Clonar el repositorio de GitHub**
   En la terminal, navegar hasta el directorio donde se desea copiar el repositorio e ingresar el comando:  <br>
   `$ git clone https://github.com/isidoraoOo/GRUPO03-2024-PROYINF.git`

   Esto generará una copia del proyecto en el equipo local. Nos desplazamos a dicha carpeta ingresando:  <br>
   `$ cd GRUPO03-2024-PROYINF`

  <br>

**2. Crear y activar el entorno virtual de python   <br>**
   El siguiente paso es opcional. Este nos permite trabajar dentro de un entorno virtual en lugar del entorno global, así aislamos las dependencias para evitar conflictos entre proyectos y proteger el sistema operativo. Teniendo ello en cuenta, recomendamos llevarlo a cabo, sin embargo, ha sido probado en entorno global tanto como en virtual por miembros del equipo.   <br>

   En el repositorio se incluye un entorno virtual creado con venv. Lo activamos con la siguiente línea, dependiendo si nos encontramos en Linux o Windows, respectivamente: <br>
   `$ source venv/bin/activate` <br>
   `$ venv/Scripts/activate` <br>

   Notamos que el proceso se ha llevado a cabo correctamente cuando el prompt se ve antecedido por (venv), lo que indica que se ha activado el entorno virtual.

  <br>

**3. Instalación de Dependencias**
A continuación se presentan dos opciones, descargar los últimos programas necesarios manualmente, o hacerlo a partir del archivo _requirements.txt_, disponible en el repositorio. <br>

<br>

_**Instalación Manual**_ <br>

* Instalación de Django   <br>
   Descargamos el framework con el gestor de paquetes pip:   <br>
   `$ pip install django==<version>`   <br>
   En _version_ se debe reemplazar la versión que se desea instalar; igualmente, es posible omitir desde los signos de igualdad en adelante si no desea especificarla. Por nuestra parte, utilizamos la versión 5.1.2.
	
   Verificamos la correcta instalación mediante el comando:   <br>
   `$ django-admin --version`

  <br>

* Instalación de Psycopg   <br>
   En caso de estar trabajando en un entorno virtual, descargamos psycopg para el proyecto. Este corresponde al adaptador de PostgreSQL que utilizaremos para manipular la base de datos:  <br>
   `$ pip install psycopg` <br>

  <br>

* Instalación de Django REST Framework <br>
   Para el uso de servicios en el proyecto, descargamos el framework que nos permitirá construir proyectos software bajo la arquitectura REST, además de realizar pruebas sobre las operaciones HTTP mediante una interfaz administrativa:  <br>
   `$  pip install djangorestframework` <br>

  <br>
 
* Instalación de Request <br>
  Corresponde a una biblioteca de Python que facilita realizar solicitudes HTTP de manera sencilla y amigable, la cual usamos para interactuar con APIs, descargar contenido web, o enviar datos.<br>
   `pip install requests` <br>

<br>

* Instalación de Pillow <br>
  Para la implementación del blog, necesitamos descargar la herramienta Pillow con el comando: <br>
  `python -m pip install Pillow (para blog)` <br>

<br>

 * Instalación de Rust <br>
   En la [Página Web de Rustup](https://rustup.rs/), seguir las instrucciones correspondientes para obtener el instalador en la máquina anfitriona; este nos permitirá instalar el lenguaje de instalación Rust. <br>

<br>

 * Instalación de dependencias relacionadas a la sección de noticias <br>
 `pip install beautifulsoup4 newspaper3k transformers` <br>
 `pip install --upgrade newspaper3k` <br>
 `pip install lxml_html_clean` <br>
 `pip install tensorflow` <br>

<br>

_**Requirements.txt**_ <br>
   Ejecutamos, preferentemente dentro de un entorno virtual, el siguiente comando: <br>
   `$ pip install -r requirements.txt` <br>
   Esto instalará todos los programas necesarios para el funcionamiento del proyecto base. Como se mencionó previamente, se recomienda ejecutarlo de manera aislada en cuanto evitamos conflictos entre proyectos,

  <br>

   Con ello, podemos abandonar el entorno virtual y volver al entorno global.   <br>
   `deactivate`

  <br>

***

  <br>

## Configuración Inicial de la Base de Datos:

**1. Creación de usuario en PostgreSQL   <br>**
   Accedemos a la shell de Postgre e ingresamos la siguiente consulta para crear un usuario, el cual definiremos como dueño de la base de datos del proyecto:   <br>
   `# CREATE USER <usuario> WITH PASSWORD '<contraseña>';`   <br>

   Podemos visualizar la lista de roles y usuarios de Postgre ingresando la línea:   <br>
   `# \du`   <br>
   En ella deberíamos poder encontrar el usuario recién añadido.
	
  <br>

**2. Creación de base de datos Sources en PostgreSQL   <br>**
   De la misma manera, ingresamos la siguiente consulta. En usuario hemos de reemplazar por el nombre del usuario recién creado:   <br>
   `# CREATE DATABASE Sources OWNER <usuario>;`   <br>

   Para visualizar la lista de bases de datos, ingresamos la siguiente línea de comando:   <br>
   `# \l`   <br>

   Con ello podemos dejar el servidor de PostgreSQL.   <br>
   `quit`   <br>

  <br>

***

  <br>


## Preparación de la Base de Datos 

**1. Configurar el archivo settings.py   <br>**
   En el gestor de archivos navegamos hasta la carpeta ‘VIGIFIA’, ubicada en el directorio del proyecto.   <br>
   > GRUPO03-2024-PROYINF > VIGIFIA   <br>

   Abrimos el archivo settings.py con el editor de texto de preferencia y bajamos hasta la línea número 78, donde se encuentra la configuración de la base de datos.   <br>

   Allí es necesario ajustar los parámetros relativos al usuario, tal que:   <br>
   > USER: Reemplazar por el _usuario_ que creamos anteriormente, el cual tiene permisos sobre la base de datos ‘Sources’.   <br>
   > PASSWORD: Reemplazar por la _contraseña_ asociada al usuario de la base de datos.   <br>

   En caso de tener la base de datos en un servidor distinto, modificar los parámetros del host.   <br>
   > HOST: dirección IP o el nombre de dominio del servidor.   <br>
  
   127.0.0.1 corresponde a la dirección IP asociada con localhost por defecto, por lo que no hace falta realizar cambios si la base de datos se encuentra en la misma máquina.   <br>

   Luego de haber realizado todas las modificaciones necesarias, guardamos el archivo settings.py.   <br>

  <br>

**2. Migrar base de datos   <br>**
   Dirigirse a la carpeta del proyecto en la terminal; en caso de estar trabajando con entorno virtual, activarlo nuevamente.   <br>

   Aseguramos que la configuración de la base de datos es correcta con el siguiente comando:   <br>
   `$ python manage.py check --database default`   <br>
   La salida debería indicar que no se identificaron problemas. Si no se ejecutó ningún error, procederemos a migrar la base de datos. <br>

   Ejecutamos los siguientes comandos para aplicar las migraciones   <br>
   `$ python manage.py makemigrations`   <br>
   `$ python manage.py migrate`  <br>

   Al ejecutar las migraciones, los modelos definidos en el código del proyecto se trasladan a la base de datos local, creando las tablas y relaciones necesarias. Esto permite que la aplicación pueda almacenar, recuperar y manipular datos de manera efectiva.   <br>

  <br>

***

  <br>

## Acceso y Administración de la Aplicación Web

**1. Creación de un superusuario   <br>**
   Django ofrece un panel de administración donde es posible gestionar modelos, usuarios y permisos de manera intuitiva.
   Esta herramienta es fundamental para administradores de proyectos, ya que facilita la manipulación de datos sin necesidad de interactuar directamente con la base de datos; además de que permite asignar roles y permisos a otros usuarios.   <br>

   Para tener acceso al admin de Django, ingresamos el siguiente comando para crear el usuario administrador:   <br>
   `$ python manage.py createsuperuser`   <br>
   Introduzca su dirección de correo electrónico, y cree una contraseña para el usuario cuando lo soliciten.   <br>

  <br>

**2. Correr Django   <br>**
   Ejecutamos el siguiente comando para iniciar el servidor de desarrollo de Django y permitir conexiones desde cualquier dirección IP en el puerto 8080:   <br>
   `$ python manage.py runserver 0.0.0.0:8080`   <br>
   Esto abrirá el servidor en el puerto 8080; sin embargo, puede cambiarlo al puerto 8000, que es el predeterminado de Django, o cualquier otro puerto que prefiera.  <br>

  <br>

**3. Acceso a la aplicación web   <br>**
   En el navegador web de preferencia visitamos la dirección:   <br>
   > http://_host:puerto_   <br>

   Por ejemplo, si el servidor se encuentra en la máquina local y se especificó el puerto 8080, la dirección corresponde a la siguiente:   <br>
   > http://localhost:8080   <br>

   Esto nos llevará a la página principal de Django.   <br>
	
   Para acceder al panel de administración de Django, navegamos a /admin en la misma URL, por ejemplo:   <br>
   > http://localhost:8080/admin   <br>

   Introduzca sus credenciales de superusuario y haga clic en "Iniciar sesión".   <br>

  <br>

***

  <br>

## Aplicación Web:

  <br>

***

  <br>


## Misceláneos:
El programa fue probado en dispositivos Windows 10 y Debian 12.

**Versiones de los programas utilizados**

- Django: 5.1.2
- Postgresql: 16.4
- Python: 3.13.0, 3.11.2, 3.9.13

- Psycopg:
    - Psycopg: 3.2.3
    - Psycopg2: 2.9.10
    - Psycopg-binary: 2.9.10

- Libpq:
    - libpq5
    - libpq-dev

- Pip: 24.2

**Tutoriales utilizados**

Los siguientes tutoriales pueden ser de utilidad para la instalación de Django:
- HowToForge. “Guía para instalar Django Web Framework en Debian 12”. (https://howtoforge.es/guia-para-instalar-django-web-framework-en-debian-12/)

- PildorasInformáticas. “Curso Django”. (https://www.youtube.com/playlist?list=PLU8oAlHdN5BmfvwxFO7HdPciOCmmYneAB)
