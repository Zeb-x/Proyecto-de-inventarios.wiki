# Manual de usuario - App de Gestión de Inventarios

## Introducción

La Aplicación de Gestión de Inventarios permite controlar entradas, salidas y stock de productos en tiempo real. Está diseñada para ser ejecutada localmente en equipos con Windows 10 o superior, sin necesidad de navegador ni conexión a Internet (salvo para accesar a la base de datos/API).

## Requisitos Previos

Antes de usar la aplicación asegurarse de que:

- Esté instalada correctamente en el equipo (ver manual de instalación)
- Se cuente con un usuario y contraseña válidos (solo para administradores)
- La conexión con la base de datos y API esté funcionando correctamente.

## Inicio de la Aplicación

1. Hacer doble clic en `AppInventarioLauncher.exe`
2. Esperar que cargue la interfaz principal
3. Iniciar sesión o comenzar a operar (inicio de sesión solo para administradores).

## Pantalla Principal

La pantalla principal muestra **Menú** con las siguientes secciones:

- Productos
- Entradas
- Salidas
- Cerrar sesión (solo para administradores)
- Resumen de inventario actual
- Notificaciones o alertas (ejemplo: stock bajo).

## Gestión de Productos

### Ver productos existentes

1. Ir a **Productos** en el menú
2. Se mostrará una lista con:
- Código
- Nombre
- Categoría
- Cantidad en stock.

### Agregar nuevo producto (solo para administradores)

1. Hacer clic en **Agregar producto**
2. Completar los campos requeridos:
- Código
- Nombre
- Descripción
- Categoría
3. Hacer clic en **Guardar** para guardar los cambios.

### Editar o eliminar un producto

- Selecciona un producto en la lista
- Clic en **Editar** o **Eliminar**

> [!WARNING]
> Solo los administradores pueden realizar cambios.

## Entradas de Inventario

1. Ir a **Entradas**
2. Hacer clic en **Nueva entrada**
3. Seleccionar producto, cantidad y motivo de ingreso
5. Hacer clic en **Guardar**.

## Salidas de Inventario

1. Ir a **Salidas**
2. Hacer clic en **Nueva salida**
3. Seleccionar producto, cantidad y motivo de egreso (ej. venta, consumo)
5. Hacer clic en **Guardar**

> [!NOTE]
> La app verificará que haya suficiente stock antes de autorizar la salida.

## Cerrar sesión y salir

- Hacer clic en **Cerrar sesión** (solo para administradores)
- Para salir de la app por completo, cerrar la ventana o usar el botón **Salir**


## Preguntas Frecuentes (FAQ)

### ¿Qué hacer en caso de que la aplicación no abra?
- Verificar que Java esté instalado **_Revisar [Manual de instalación](https://github.com/Zeb-x/Proyecto-de-inventarios/wiki/Manual-de-instalaci%C3%B3n) sección_ Instalación de la Aplicación**
- Intentar ejecutar como administrador

### ¿Qué pasa si se pierde la conexión con la base de datos?
- La aplicación mostrará un mensaje de error
- Verificar conexión de red o consulta con soporte técnico

### ¿Se puede deshacer una entrada o salida?
- No directamente. Se deberá registrar una operación inversa (salida por error, entrada de corrección)

### ¿Como desinstalar la aplicación?
- Revisar [Manual de instalación](https://github.com/Zeb-x/Proyecto-de-inventarios/wiki/Manual-de-instalaci%C3%B3n) sección **Desinstalación**






