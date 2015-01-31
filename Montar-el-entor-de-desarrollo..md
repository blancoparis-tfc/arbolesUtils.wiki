##  Instalar la version de eclipse

Simplemente lo montamos, en un directorio en el que vamos a trabajar.

**Ruta**:
`D:\tfc\entornoDeTrabajo\eclipse`

***

## Instalar el gradle

### 1º Descargamos gradle
Descargamos la version de gradle de la siguiente pagina:
`https://gradle.org/downloads`
### 2º Configuramos la variable de entorno

Se tiene que configurar la variable de entorno **GRADLE_HOME**, donde ponemos la ruta donde se encuentra instalado gradle.

GRADLE_HOME`D:\tfc\entornoDeTrabajo\gradle-2.2.1`

Le añadimos al path, la ruta donde se encuentra gradle.

PATH `GRADLE_HOME/bin`

### 3º Validamos que funciona correctamente gradle

Simplemente ejecutamos el siguiente comando.
`gradle -v`

***
Ahora vamos a configurar el eclipse con gradle
