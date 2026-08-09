# MykSqlitecontacto

Aplicación Android nativa desarrollada en Kotlin para gestionar contactos de forma local mediante SQLite. El proyecto implementa un flujo básico de CRUD (crear, leer, actualizar y eliminar) a través de tres pantallas: una para navegar, otra para registrar o modificar contactos y otra para listarlos.

## Objetivo del proyecto

Este repositorio resuelve el problema de almacenar y consultar información de contactos dentro de una aplicación Android sin depender de un backend externo. La lógica de negocio y el almacenamiento se resuelven completamente en la propia app, usando una base de datos SQLite local.

## Funcionalidades reales implementadas

La aplicación actualmente permite:

- Agregar contactos con los campos: nombre, alias y código.
- Listar los contactos almacenados.
- Editar un contacto existente reutilizando el formulario de registro.
- Eliminar un contacto mediante una acción de pulsación larga sobre un elemento de la lista.
- Navegar entre pantallas desde un menú de la barra de herramientas.

## Cómo funciona el sistema

El flujo principal es el siguiente:

1. La app inicia en la actividad principal, donde se muestra una barra de herramientas y un menú.
2. Desde ese menú, el usuario puede abrir la pantalla de agregar o la pantalla de listar.
3. En la pantalla de agregar, el usuario ingresa los datos del contacto y el sistema los guarda en la base de datos SQLite.
4. En la pantalla de listar, se leen los contactos desde la base de datos y se muestran en una lista.
5. Al tocar un contacto de la lista, se abre el formulario con sus datos cargados para poder modificarlos.
6. Al mantener presionado un contacto, se muestra un cuadro de confirmación para eliminarlo.

### Diagrama del flujo principal

```mermaid
flowchart TD
    A[MainActivity] --> B[MainAgregar]
    A --> C[MainListar]
    B --> D[Conexion]
    C --> D
    D --> E[(SQLite: ContactoBD)]
    C --> F[MyAdapter]
    B --> G[Contacto]
    C --> G
```

## Arquitectura y componentes principales

El proyecto sigue una estructura sencilla de aplicación Android con separación entre interfaz, modelo y acceso a datos.

### Componentes principales

- MainActivity
  - Pantalla inicial de la app.
  - Configura la barra de herramientas y el menú de navegación.

- MainAgregar
  - Pantalla para registrar o modificar contactos.
  - Recibe datos mediante extras de Intent para cargar un contacto existente.
  - Valida que los campos no estén vacíos antes de guardar.

- MainListar
  - Pantalla que muestra todos los contactos en un ListView.
  - Permite abrir un contacto para editarlo o eliminarlo mediante una acción de larga pulsación.

- Conexion
  - Clase que maneja la base de datos local usando SQLiteOpenHelper.
  - Implementa operaciones para insertar, listar, actualizar y eliminar contactos.

- Contacto
  - Modelo de datos con los campos: idcontacto, nombre, alias y codigo.

- MyAdapter
  - Adaptador personalizado para mostrar cada contacto en la lista.

- MiGlobal
  - Almacena de forma temporal la lista de contactos compartida entre pantallas.

## Estructura del proyecto

```text
app/
├── src/
│   ├── main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/example/myksqlitecontacto/
│   │   │   ├── Conexion.kt
│   │   │   ├── Contacto.kt
│   │   │   ├── MainActivity.kt
│   │   │   ├── MainAgregar.kt
│   │   │   ├── MainListar.kt
│   │   │   ├── MiGlobal.kt
│   │   │   └── MyAdapter.kt
│   │   └── res/
│   │       ├── layout/
│   │       ├── menu/
│   │       ├── values/
│   │       └── drawable/
├── build.gradle.kts
└── proguard-rules.pro
build.gradle.kts
settings.gradle.kts
gradle.properties
gradlew
gradlew.bat
```

## Tecnologías utilizadas

El proyecto está construido con:

- Kotlin como lenguaje principal.
- Android SDK con Activities y AppCompat.
- ViewBinding para enlazar vistas de forma más directa.
- SQLiteOpenHelper para persistencia local.
- ListView y BaseAdapter para mostrar datos en la interfaz.
- Gradle con Kotlin DSL para la configuración de compilación.

## Base de datos y almacenamiento

No existe un backend ni una API remota. La persistencia está implementada localmente con SQLite.

### Base de datos

- Nombre: ContactoBD
- Versión: 5

### Tabla

La base de datos contiene una tabla llamada Contacto con esta estructura:

- idcontacto: INTEGER PRIMARY KEY AUTOINCREMENT
- nombre: VARCHAR(256)
- alias: VARCHAR(256)
- codigo: VARCHAR(256)

### Operaciones soportadas

El acceso a datos está encapsulado en la clase Conexion y soporta:

- insertar
- listar
- actualizar
- eliminar

## API

No hay una API REST, SOAP ni HTTP en este proyecto. La comunicación entre pantallas se realiza mediante Intents de Android y el acceso a datos se resuelve localmente en la base de datos SQLite.

## Instalación y ejecución

### Requisitos

- Android Studio
- JDK 11 o superior
- Un emulador o dispositivo Android

> Se verificó una compilación de ejemplo del proyecto y la misma requiere Java 11 o superior. Con Java 8, Gradle falla en la resolución del plugin de Android.

### Pasos

1. Clona o descarga este repositorio.
2. Abre la carpeta en Android Studio.
3. Espera a que Gradle sincronice el proyecto.
4. Selecciona un dispositivo o emulador.
5. Ejecuta la app desde Android Studio.

### Compilar desde la terminal

En Windows:

```powershell
./gradlew.bat assembleDebug
```

## Ejemplo de uso

1. Inicia la aplicación.
2. Abre el menú y selecciona "Agregar".
3. Completa los campos de nombre, alias y código.
4. Presiona "Agregar" para guardar el contacto.
5. Ve a "Listar" para visualizarlo.
6. Toca un contacto para modificarlo o mantén pulsado para eliminarlo.

## Notas de implementación

El proyecto es un ejemplo clásico de manejo de datos locales en Android. Su enfoque es educativo y práctico, con una arquitectura mínima y directa, ideal para comprender cómo trabajar con:

- Activities
- Intents
- SQLite
- ViewBinding
- ListView y adaptadores custom
