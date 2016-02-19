# Virtualización (_Vagrant_)

## Introducción y objetivo

El propósito de ésta entrada es facilitar la instalación y configuración de la herramienta _Vagrant_ sobre ambientes Windows, explícitamente sobre _Microsoft Windows 7_. 

A continuación se describen los pasos requeridos para tener éxito en dicha actividad. 

### 1. Instalación

Las herramientas que se deben instalar son las siguientes: 

**Gestor de máquinas virtuales.** Para éste ejercicio se toma como referencia, _VirtualBox_, https://www.virtualbox.org/. 

**Gestor de portabilidad de ambientes virtuales.** Obviamente descargue _Vagrant_, https://www.vagrantup.com/

**Gestor de versiones.** Por defecto, Windows no viene con el servicio SSH configurado, toca descargar alguna aplicación que lo contenga. para nuestro caso _Git_, https://git-scm.com. Es notable que se descargaran proyectos de éste repositorio, para darle provecho a esta entrada. 

Se recomienda por motivos de organización y facilidad, mantener una carpeta dónde se alojen los instaladores descargados, así como, otra carpeta o ruta específica para distribuir las fuentes y archivos de las herramientas. 

Por ejemplo, las rutas bases para los aplicativos pueden ser: 

- D:\instaladores\
- D:\Virtualbox\
- D:\Vagrant\
- D:\Git\

### 2. Configuración

**Variable de entorno:**
Declare la variable de entorno en el sistema operativo System\Path = ruta_base\bin 
Cabe anotar que _Vangrant_ incluye automáticamente y por defecto dentro de la variable _Path_, lo siguiente:  ruta_base\bin. 
Pero _Git_, se debe colocar lo siguiente: ruta_base\usr\bin.

**Carpetas de ambientes:** 
Se recomienda tener una carpeta dentro de la ruta base de _Vagrant_, por cada máquina virtual o _box_, que se desee implementar. 
Por ej.: D:\Vagrant\vm_base

Dentro de éstas carpetas se deben incluir los archivos de configuración de cada ambiente virtual. Éstos pueden ser carpetas compartidas entra la máquina virtual, archivos _shell_, archivos de configuración de parámetros, y por supuesto el principal de todos, el _vagrantfile_. 
Es importante tener en cuenta que todo el entorno se puede manejar en un solo archivo _vagrantfile_, pero se recomienda la separación de las instrucciones por archivos _shell_, para mejorar el mantenimiento y soporte sobre el ambiente a futuro. 

**Archivo vagrant:**
El archivo _vagrant_ o _vagrantfile_, no es más que un descriptor principal para cada proyecto dentro de ésta herramienta. Es el componente más importante dentro de éste despliegue. Éste sirve para crear, actualizar o destruir una máquina virtual. 

En otra entrada, se explicará el significado de cada línea de código implementada dentro del archivo. Ver _Escribiendo un archivo vagrant_;

### 3. Ejecución
Para ejecutar el archivo _vagrant_, se debe ir a la consola de comandos de windows, y buscar la ruta dónde se localiza la carpeta del ambiente que se desea implementar. Ej.: D:\Vagrant\vm_base

Luego lanzar el siguiente comando: 

vagrant up

Éste comando puede tardar algunos minutos, debido a que puede descargar la imagen del sistema operativo de la máquina virtual, así como las configuraciones de instalación y de seguridad en los demás archivos _shell_, por ejemplo, _init.sh, install.sh, keys.sh_ y demás. Todo ésto se hace desde el repositorio central de Atlas, la empresa proveedora de la aplicación. http://www.vagrantbox.es/ 

### 4. Acceso
Después de realizar el paso de ejecución del archivo _vagrant_, éste termina de descargar, instalar y configurar de manera automática, debemos acceder a la maquina ya desplegada. Ésto, se hace con el comando:

vagrant ssh

