## Escribiendo un archivo vagrant

A continuación se explica brevemente cómo se debe escribir un archivo _vagrant_ o _vagrantfile_. Se toma el siguiente archivo de ejemplo:

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/vagrantfile%20(base).PNG)

### Comentarios

Como es de conocimiento general, los comentarios en un archivo _vagrant_ o un archivo tipo _shell_, se colocan precedidos con el signo #. 
Se puede alojar, información explícita del mismo documento, así como un encabezado del mismo, como muestra el ejemplo. 

### Bloque de configuración

El archivo principalmente contiene un bloque de configuración definido por la instrucción: 

Vagrant.configure(2) do |etiqueta_nombre_objeto|

'# Aquí vas las instrucciones de configuración

end


El cual define el objeto de configuración que se va a tener dentro del mismo. El "2" determina el estilo de configuración predefinido por los proveedores. Se recomienda mantener ésta línea intacta. 

_etiqueta_nombre_objeto_, es el nombre que tendrá el objeto de configuración. Como se puede ver en la imagen, se usa la palabra "base". Pero generalmente colocan el término "config".

### Caja o _Box_

La maquina virtual a implementar, denominada dentro del contexto de _vagrant_ como _box_ o caja, se define con la siguiente instrucción:

objeto.vm.box = "nombre_caja"

donde el _nombre_caja_, debe corresponder a los nombres utilizados y predefinidos dentro del repositorio del proveedor de _vagrant_ "Atlas".
[https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1](https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1)

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/vm.box.PNG)

_Vagrant_ va al repositorio de "Atlas", que se encuentra en la nube, descarga dicha imagen de sistema operativo Ubuntu, y copia los archivos dentro de la carpeta definida preliminarmente en la instalación. 

### Provisiones 

_Vagrant_ puede provisionar u otorgar a la maquina virtual y al sistema interno, ciertas políticas de seguridad, instalaciones y demás configuraciones deseadas dentro del ambiente virtual que se desea portar y automatizar. 
Como se muestra en la siguiente imagen, se puede definir estas provisiones a través de comandos, referenciando al archivo _shell_ que los contiene.

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/vm.privision.PNG)

### Configuración de Redes

También se pueden realizar configuraciones a nivel de red, con el objeto de garantizar la comunicación entre máquinas. Se puede hacer de manera dinámica por medio del protocolo "DHCP", o fija. Adicional a ésto se pueden establecer los puertos de comunicación entre ellas. 

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/vm.network.PNG)

Como se puede observar con la instrucción "forwarded_port", se puede realizar redireccionamiento de puertos, desde éste nivel de configuración. 
Si se establecen muchas ACL's o distintas condiciones de redes, se recomienda separar ésta información a un archivo _shell_ independiente. 

## Archivos _shell_ adicionales 

### Install.sh 
Para nuestro ejercicio, previsto en talleres anteriores, se define dentro de éste archivo _shell_ las dependencias tecnológicas requeridas dentro de la máquina virtual.

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/prov.install.PNG)

### init.sh
Se define ésta _shell_ con el propósito de importar proyectos a desplegar, u otro tipo de ejecuciones iniciales que sean requeridas dentro de la máquina virtual. 

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/prov.init.PNG)

### Keys.sh
Ésta _shell_ se utiliza para definir las llaves RSA utilizadas en la comunicación segura SSH entre la máquina virtual y el repositorio _Git_. De esta forma se mantiene la seguridad de las credenciales. 

![](https://github.com/ARTI4208-Grupo6/repos/blob/master/docs/imgs/prov.keys.PNG)

### Network.sh
Se puede utilizar ésta _shell_ para definir el conjunto de configuraciones de red que deba tener la máquina virtual. Para nuestro ejercicio no se utilizará, pero es posible implementarla. 
