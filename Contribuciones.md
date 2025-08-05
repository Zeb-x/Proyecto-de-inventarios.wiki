# Contribuciones - App de Gestión de Inventarios

¡Gracias por querer contribuir en este proyecto! 
<br>
Esta es una aplicación de escritorio generada a partir de una aplicación web construida con **Spring Boot**, **Spring Security**, **Thymeleaf** y **Java**, que utiliza una **base de datos externa en MySQL** y expone funcionalidades a través de una **API REST**.
<br>
<br>
Tu colaboración nos ayuda a mejorar esta aplicación de gestión de inventarios.

***
## Prerrequisitos

Antes de contribuir, asegúrate de tener instalado:

- [Java JDK 17+](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
- [Maven](https://maven.apache.org/)
- [MySQL Server](https://dev.mysql.com/downloads/mysql/)
- [Git](https://git-scm.com/)
- Un IDE como [Visual Studio Code](https://code.visualstudio.com/) o [Eclipse](https://www.eclipse.org/)
- Tener una cuenta en [GitHub](https://github.com/)

***
## Preparar entorno local

1. **Clonar repositorio:**

Para clonar un repositorio, debes ingresar el siguiente comando en tu **cmd** o **powershell**:

```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   cd tu-repositorio
```

2. **Configurar base de datos MySQL**

- Crea una base de datos llamada appinventario_db.
- Configura las credenciales en src/main/resources/application.properties:

```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/appinventario_db
   spring.datasource.username=tu_usuario
   spring.datasource.password=tu_contraseña
```
3. **Construir proyecto con Maven**

Deberás ingresar el siguiente comando en tu **cmd** o **powershell**:

```bash
mvn clean install
```
4. **Ejecutar aplicación**

Deberás ingresar el siguiente comando en tu **cmd** o **powershell**:

```bash
mvn spring-boot:run
```
5. **Acceder a la app**

- Visita http://localhost:8080 en tu navegador.
- Inicia sesión con los datos preconfigurados o registra un nuevo usuario.

## ¿Cómo contribuir?

Sigue estos pasos para agregar tu contribución al proyecto:

1. **Clonar repositorio**

Para clonar el repositorio, deberás ingresar el siguiente comando en tu **cmd** o **powershell**:

```bash
git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio
```

2. **Crear nueva rama**

Para crear una nueva rama dentro del repositorio, deberás ingresar el siguiente comando en tu **cmd** o **powershell**:

```bash
git checkout -b nombre-de-tu-rama
```

3. **Realizar cambios y hacer commit**

Al realizar tus cambios, deberás hacer commit ingresando el siguiente comando en tu **cmd** o **powershell**:

```bash
git add .
git commit -m "Descripción de tus cambios"
```

4. **Subir cambios realizados a GitHub**

Para subir tus cambios, deberás ingresar el siguiente comando en tu **cmd** o **powershell**:

```bash
git push origin nombre-de-tu-rama
```

5. **Abrir un pull request**

Para abrir un pull request deberás seguir los siguentes pasos:
- Ve al repositorio en GitHub
- Haz clic en "Compare & pull request"
- Escribe una descripción breve y envíala.

## Hacer merge de un Pull Request

Una vez que tu pull request haya sido aprobada, podrás hacer *merge* a la rama principal ingresando los siguientes comandos en **cmd** o **powershell**:

```bash
git checkout main
git pull origin main
git merge nombre-de-tu-rama
git push origin main
```

> [!NOTE]
> Recuerda que puedes hacer *merge* en cualquier otra rama reemplazando `main` por el nombre de la rama


## ¿Te ha quedado alguna duda?

Si tienes dudas o sugerencias, por favor abre un issue o contáctanos directamente a través del repositorio.

<br>

***
<br>

GRACIAS POR TU AYUDA E INTERÉS EN ESTE PROYECTO! 🎉

<br>







