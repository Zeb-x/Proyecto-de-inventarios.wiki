# Manual de Instalación - App de Gestión de Inventarios (Spring Boot + MySQL)


## Contenido:
**I. [Requisitos del sistema](#Requisitos-del-sistema)**
1. Sistema Operativo
2. Software Necesario
3. Hardware Recomendado

**II. [Instalación de la Aplicación](#Instalación-de-la-Aplicación)**
1. Paso 1: Verificar que Java esté instalado
2. Paso 2: Obtener archivo .exe `AppInventarioLauncher.exe`
3. Paso 3: Ejecutar archivo .exe
4. Configuración de la Base de Datos (MySQL)

**III. [Editar archivo de configuración](#Editar-archivo-de-configuración)**

**IV. [Configuración de la API](#Configuración-de-la-API)**

**V. [Ejecución de la Aplicación](#Ejecución-de-la-Aplicación)**

**VI. [Solución de problemas](#Solución-de-problemas)**

**VII. [Desinstalación](#Desinstalación)**

**VIII. [Información Adicional](#Información-Adicional)**


## Requisitos del Sistema

### Sistema Operativo

- Windows 10 o superior (64 bits).

### Software Necesario

- Java Development Kit (JDK) versión 17 o superior 
- MySQL Server  
- Conexión a la red. 

### Hardware Recomendado

- CPU: 2 núcleos a 2 GHz o más
- RAM: 4 GB mínimo
- Disco: 500 MB libres.

## Instalación de la Aplicación

### Paso 1: Verificar que Java esté instalado

- Abrir la consola de Windows (CMD o PowerShell) y ejecutar:

```bash
java -version
```

> [!NOTE]
> En caso de no tener JDK instalado, instalar desde [JDK 17+](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)

### Paso 2: Obtener archivo .exe `AppInventarioLauncher.exe`

- Este archivo contiene el .jar embebido.

### Paso 3: Ejecutar archivo .exe

- Hacer doble clic sobre `AppInventarioLauncher.exe`

> [!TIP]
> En caso de que aparezca alguna advertencia de seguridad de Windows hacer clic en "Más información" → "Ejecutar de todas formas"

### Configuración de la Base de Datos (MySQL)

- La aplicación requiere conexión a una base de datos externa.

**Solicitar los siguientes datos al administrador del sistema:**

- IP o nombre del servidor (Ej: 192.168.1.50)

- Puerto (por defecto: 3306)

- Usuario y contraseña

- Nombre de la base de datos

## Editar archivo de configuración

Ejemplo de ubicación del archivo:

```bash
C:\AppInventario\config\application.properties
```

Ejemplo de configuración:

```properties
spring.datasource.url=jdbc:mysql://192.168.1.50:3306/inventario_db
spring.datasource.username=usuario_inventario
spring.datasource.password=clave_segura
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

**_Es importante asegurarse de que el servidor MySQL permita conexiones remotas y que el firewall esté configurado correctamente._**

## Configuración de la API

Configurar en el mismo archivo. 
Ejemplo:

```properties
api.url=https://api.empresa.com/v1/inventario
api.key=clave_api_123
```

## Ejecución de la Aplicación

Una vez configurada la base de datos y API:

- Hacer doble clic en `AppInventarioLauncher.exe`

- Esperar a que se abra la interfaz de la app 

- Iniciar sesión o comenzar a operar (inicio de sesión solo para administradores)

## Solución de problemas

Problema | Causa Posible | Solución
-- | -- | --
java no reconocido | Java no está instalado o no está en el PATH | Instalar Java y reiniciar el equipo
Error de conexión a la BD | IP bloqueada, usuario incorrecto | Verificar application.properties y permisos en MySQL
La app no abre | Java no instalado o permisos restringidos | Ejecutar como administrador y verifica el .exe
La interfaz no responde | Fallo en la BD o API | Revisar conexiones de red y credenciales

## Desinstalación

- Eliminar la carpeta de instalación manualmente.
Ejemplo:

```bash
C:\AppInventario\
```

- Limpiar registros o archivos de configuración (opcional):

```bash
C:\Users\USUARIO\AppData\Local\AppInventario\
```

## Información Adicional

- Aplicación desarrollada con Spring Boot

- Ejecutable compilado para Windows (.exe)

- Comunicación con base de datos MySQL

- Uso local sin navegador (no es aplicación web)

