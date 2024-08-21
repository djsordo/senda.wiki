
# Cómo instalar y comenzar a trabajar en windows

Vamos a dar las instrucciones para poder trabajar en el proyecto 
con el mínimo de instalaciones y permitiendo la convivencia con 
otros proyectos que necesiten distintas versiones de Angular o 
Ionic. 

## Instalar Visual Studio code 

Recomendamos visual studio code para trabajar, aunque se 
pueden usar otros entornos de desarrollo. 

[https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)



## Instalar node

Node es el interprete de javascript. Lo usaremos para compilar 
la aplicación. 

En lugar de descargar node como ejecutable, recomendamos descargar
el fichero zip e instalarlo a mano: esto permite un control 
más fino y poder cambiar de versión de node sin requerir 
elevación de privilegios. 

Así que descargamos el fichero zip en esta ubicación: 

[https://nodejs.org/en/download/prebuilt-binaries](https://nodejs.org/en/download/prebuilt-binaries)

Y lo descomprimimos y lo instalamos en una carpeta de nuestro disco duro: 

![alt text](img/image00.png)

Luego editaremos las variables de path de nuestro ordenador para añadir la 
ruta donde lo hemos instalado: 

![alt text](img/image01.png)


### Comprobar que node está instalado

Abre una ventana de comandos y ejecuta ``ǹode```: deberás ver algo 
así: 

```
C:\Users\Administrator>node
Welcome to Node.js v20.16.0.
Type ".help" for more information.
> 
```

## Instalar git

[https://git-scm.com/downloads](https://git-scm.com/downloads)

Descargamos el ejecutable e instalamos. Nosotros hemos contestado a todas las
preguntas con el valor recomendado. 

## Clonamos el repositorio

Abrimos una linea de comandos y ejecutamos: 

```
C:\>git clone https://github.com/djsordo/senda
```


## Abrimos el proyecto con visual studio 

Abrimos visual studio y abriremos el proyecto donde lo hayamos creado. En un 
terminal ejecutaremos: 

```
PS C:\senda> npm install 
PS C:\senda> git config user.email "TU-CORREO-ELECTRONICO-AQUI"
PS C:\senda> git config user.name "TU-NOMBRE-AQUI"
```

## Personalizamos y configuramos 

En el proyecto hay una carpeta ```private``` que no es pública: no está 
en el repositorio. Esto es debido a que el repositorio es público y 
ciertas cosas, como contraseñas y datos de configuración, API keys y 
similares no pueden compartirse en datos públicos. 

Dentro encontraremos dos carpetas: 

![alt text](img/image02.png)

  * ```environments``` debe colocarse en ```SENDA_HOME\projects\mobile\src```
  * ```private``` debe colocarse en ```SENDA_HOME```

Configuraremos el fichero ```private.ps1```: 

```
if( [string]::IsNullOrEmpty( $env:PROJECT_HOME ) ) {
    
    $env:PROJECT_HOME="PONER-AQUI-LA-RUTA-A-TU-PROYECTO"

    $env:PATH="$env:PROJECT_HOME\modules.bin;$env:PROJECT_HOME\modules\scripts:$env:PATH"

}
```

Y ya estaríamos listos, a partir de ahora, cuando ejecutemos ```ionic``` 
encontrará el comando del proyecto y lo ejecutará. 

```
PS C:\senda> . ./private/config.ps1
[senda] C:\senda >ionic serve
> ng.cmd run mobile:serve --host=localhost --port=8100
```

**¿Qué ventajas nos aporta esto???** El comando ```ionic``` está 
registrado como una dependencia de desarrollo, por lo que nuestro 
ordenador no se contamina con una instalación de ionic que podría 
colisionar con otros proyectos. 




## Cómo será nuestro día a día en senda

Abriremos el proyecto en visual studio y cada vez que abramos 
un terminal ejecutaremos: 

```
PS C:\senda> . .\private\config.ps1
[senda] C:\senda>
```




