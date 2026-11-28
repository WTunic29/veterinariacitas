# VeterinariaCitas

Aplicación de escritorio desarrollada en Java para gestionar citas veterinarias. Esta versión permite registrar citas asociadas a una mascota y un veterinario, consultar las citas almacenadas y visualizar una sección de historial médico de ejemplo.

> **Alcance de esta versión:** este repositorio corresponde a una versión anterior y básica del proyecto. El historial médico mostrado es simulado y no está conectado a MongoDB. El código incluye algunas clases de patrones de diseño, pero no representa una implementación completa de todos los flujos de gestión veterinaria.

## Funcionalidades implementadas

- **Menú principal:** acceso a las opciones de agendamiento, listado de citas, historial médico y salida.
- **Agendamiento de citas:** formulario para ingresar el identificador de la mascota, el identificador del veterinario, la fecha y la hora.
- **Persistencia de citas:** inserción de las citas en la colección `citas` de MongoDB.
- **Listado de citas:** consulta de los documentos de la colección `citas` y presentación de sus datos en una ventana.
- **Historial médico de ejemplo:** ventana con información estática de dos mascotas, utilizada como demostración visual.

## Tecnologías

| Tecnología | Uso |
|---|---|
| Java 17 | Lenguaje y plataforma de desarrollo |
| Apache Maven | Gestión del proyecto y dependencias |
| Java Swing | Interfaz gráfica de escritorio |
| MongoDB | Persistencia de las citas |
| MongoDB Java Sync Driver 4.11.1 | Conexión y operaciones con MongoDB |

## Arquitectura y organización

El proyecto utiliza una organización sencilla por paquetes:

```text
src/main/java/
├── modelo/
│   ├── Cita.java
│   └── ConexionMongoDB.java
├── patrones/
│   ├── command/
│   │   ├── AgendarCitaComando.java
│   │   └── ComandoCita.java
│   ├── observer/
│   │   ├── DueñoObservador.java
│   │   ├── Notificador.java
│   │   └── Observador.java
│   └── state/
│       ├── EstadoAgendada.java
│       ├── EstadoCancelada.java
│       └── EstadoCita.java
├── vistas/
│   ├── FormularioCitas.java
│   ├── HistorialMedico.java
│   └── ListadoCitas.java
└── wtunic29/veterinariacitas/
    ├── MenuPrincipal.java
    └── Veterinariacitas.java
```

### Patrones de diseño presentes en el código

- **Command:** define la interfaz `ComandoCita` y una implementación `AgendarCitaComando` para encapsular la acción de agendar una cita.
- **Observer:** define observadores y un notificador que distribuye mensajes a los observadores registrados.
- **State:** modela estados de cita mediante `EstadoCita`, `EstadoAgendada` y `EstadoCancelada`.

Estas clases muestran una aproximación académica a los patrones indicados. En esta versión, no todos están integrados con las acciones de la interfaz gráfica ni con la persistencia de MongoDB.

## Requisitos

- JDK 17.
- Apache Maven.
- MongoDB en ejecución local, accesible mediante `mongodb://localhost:27017`.

La aplicación utiliza la base de datos `veterinariaDB` y la colección `citas`. La conexión está configurada directamente en `modelo/ConexionMongoDB.java`.

## Ejecución

1. Clona o descarga este repositorio.
2. Verifica que Java 17 y Maven estén instalados.
3. Inicia MongoDB localmente.
4. Abre el proyecto desde un IDE compatible con Maven, como Apache NetBeans, o ejecútalo desde una terminal.
5. Desde la raíz del proyecto, ejecuta:

```bash
mvn clean compile
mvn exec:java
```

La clase principal está configurada en el `pom.xml` como:

```text
wtunic29.veterinariacitas.Veterinariacitas
```

Si el complemento `exec-maven-plugin` no está configurado en el entorno, ejecuta la clase principal desde el IDE después de compilar el proyecto.

## Modelo de datos utilizado

La colección `citas` almacena documentos con los siguientes campos:

```json
{
  "idMascota": "ID_MASCOTA",
  "idVeterinario": "ID_VETERINARIO",
  "fecha": "YYYY-MM-DD",
  "hora": "HH:MM",
  "estado": "Agendada"
}
```

Los identificadores se manejan como cadenas de texto en esta versión.

## Consideraciones y limitaciones conocidas

- La conexión de MongoDB utiliza una URI local fija; no se incluye configuración externa mediante variables de entorno.
- El historial médico presenta datos estáticos de ejemplo y no consulta una colección de MongoDB.
- El flujo de agendamiento inserta directamente el documento en MongoDB desde el formulario.
- No se observa en esta versión una validación completa de fechas, horas o existencia de los identificadores de mascota y veterinario.
- Aunque existen clases para Command, Observer y State, su integración funcional con el flujo principal es parcial.
- El proyecto no incluye en este ZIP pruebas automatizadas ni instrucciones para desplegarlo como servicio.

## Propósito académico

El proyecto sirve como ejercicio de desarrollo de una aplicación Java de escritorio, conexión con una base de datos NoSQL y exploración de patrones de diseño orientados a la gestión de citas veterinarias.
