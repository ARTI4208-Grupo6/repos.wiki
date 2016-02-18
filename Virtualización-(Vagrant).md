# Virtualización (Vagrant)

## Introducción y objetivo

El propósito de ésta entrada es facilitar la instalación y configuración de la herramienta Vagrant sobre ambientes Windows, explícitamente sobre Microsoft Windows 7. 

A continuación se describen los pasos requeridos para tener éxito en dicha actividad. 

### 1. Instalación

Las herramientas que se deben instalar son las siguientes: 
Gestor de máquinas virtuales. Para éste ejercicio se toma como referencia, VirtualBox, https://www.virtualbox.org/ 
Gestor de portabilidad de ambientes virtuales. Obviamente descargue Vagrant, https://www.vagrantup.com/
Gestor de versiones. Por defecto, Windows no viene con el servicio SSH configurado, toca descargar alguna aplicación que lo contenga. para nuestro caso Git, https://git-scm.com. Es notable que se descargaran proyectos de éste repositorio, para darle provecho a esta entrada. 
Se recomienda por motivos de organización y facilidad, mantener una carpeta dónde se alojen los instaladores descargados, así como, otra carpeta o ruta específica para distribuir las fuentes y archivos de las herramientas. 

Por ejemplo, las rutas bases para los aplicativos pueden ser: 

- D:\instaladores\
- D:\Virtualbox\
- D:\Vagrant\
- D:\Git\

### 2. Configuración

**Variable de entorno: **
Declare la variable de entorno en el sistema operativo System\Path = ruta_base\bin 
Cabe anotar que Vangrant incluye automáticamente y por defecto dentro de la variable Path, lo siguiente:  ruta_base\bin. 
Pero Git, se debe colocar lo siguiente: ruta_base\usr\bin.

**Carpetas de ambientes:** 
Se recomienda tener una carpeta dentro de la ruta base de Vagrant, por cada máquina virtual o box, que se desee implementar. 
Por ej.: D:\Vagrant\vm_base

Dentro de éstas carpetas se deben incluir los archivos de configuración de cada ambiente virtual. Éstos pueden ser carpetas compartidas entra la máquina virtual, archivos shell, archivos de configuración de parámetros, y por supuesto el principal de todos, el vagrantfile. 
Es importante tener en cuenta que todo el entorno se puede manejar en un solo archivo vagrantfile, pero se recomienda la separación de las instrucciones por archivos shell, para mejorar el mantenimiento y soporte sobre el ambiente a futuro. 

**Archivo vagrant:**
El archivo vagrant o vagrantfile, no es más que un descriptor principal para cada proyecto dentro de ésta herramienta. Es el componente más importante dentro de éste despliegue. Éste sirve para crear, actualizar o destruir una máquina virtual. 



En otra entrada, se explicará el significado de cada línea de código implementada dentro del archivo. Ver Escribiendo un archivo vagrant;

3. Ejecución
Para ejecutar el archivo vagrant, se debe ir a la consola de comandos de windows, y buscar la ruta dónde se localiza la carpeta del ambiente que se desea implementar. Ej.: D:\Vagrant\vm_base

Luego lanzar el siguiente comando: 

vagrant up

Éste comando puede tardar algunos minutos, debido a que puede descargar la imagen del sistema operativo de la máquina virtual, así como las configuraciones de instalación y de seguridad en los demás archivos shell, por ejemplo, init.sh, install.sh, keys.sh y demás. Todo ésto se hace desde el repositorio central de Atlas, la empresa proveedora de la aplicación. http://www.vagrantbox.es/ 


### 4. Acceso
Después de realizar el paso de ejecución del archivo vagrant, éste termina de descargar, instalar y configurar de manera automática, debemos acceder a la maquina ya desplegada. Ésto, se hace con el comando:

vagrant ssh

