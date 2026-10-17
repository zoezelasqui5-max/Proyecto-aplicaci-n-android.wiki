# Proyecto de aplicación Android – Gestión de turnos de manicura

Este Wiki documenta el proyecto de desarrollo de una aplicación Android orientada a la gestión y reserva de turnos para servicios de manicura.

## Descripción del proyecto

La aplicación estará destinada tanto a las clientas como a la administradora del emprendimiento. Su objetivo será facilitar la reserva de citas y mejorar la organización de la agenda.

La propuesta surge a partir de una dificultad observada en el sistema de turnos utilizado actualmente: cuando una clienta desea reservar varios turnos futuros, debe realizar cada reserva individualmente, volver a seleccionar una fecha y calcular cuándo debería realizarse su próxima cita.

## Problema identificado

Los servicios de manicura suelen requerir citas periódicas. Sin embargo, reservar varios turnos futuros puede resultar repetitivo cuando cada cita debe gestionarse por separado.

Por este motivo, el proyecto busca reducir la cantidad de pasos necesarios para organizar varias citas.

## Solución propuesta

Una de las principales funciones de la aplicación será la **reserva de múltiples turnos**.

Después de seleccionar el primer turno, la clienta podrá elegir si desea reservar próximas citas y establecer una frecuencia, por ejemplo:

- Cada 15 días
- Cada 20 días
- Cada 30 días

La aplicación calculará las próximas fechas y mostrará los horarios disponibles para cada una.

## Funciones principales

La aplicación permitirá:

- Consultar servicios, precios y duración.
- Seleccionar una profesional.
- Consultar fechas y horarios disponibles.
- Reservar un turno.
- Programar varios turnos futuros.
- Consultar próximas citas.
- Cancelar turnos.
- Administrar servicios, horarios y reservas desde una interfaz administrativa.

## Diseño

El recorrido principal de la aplicación será:

**Inicio → Servicio → Profesional → Fecha y horario → Próximos turnos → Frecuencia → Resumen → Confirmación**

Se utilizarán wireframes para representar las principales pantallas antes de desarrollar la interfaz definitiva.

## Herramientas

Durante el desarrollo del proyecto se utilizarán herramientas relacionadas con el desarrollo y la documentación de aplicaciones Android, entre ellas:

- Android
- MIT App Inventor
- Android Studio
- GitHub

## Objetivo del proyecto

El objetivo es desarrollar una aplicación sencilla y organizada que mejore la experiencia de las clientas al reservar sus citas y facilite la gestión de la agenda del emprendimiento.

## Progreso del proyecto – Módulo 5

En este módulo se actualizó el proyecto de la aplicación Android de gestión de turnos, incorporando conceptos de almacenamiento de datos y SQLite. Estos conceptos permitirán organizar y almacenar información relacionada con los turnos de las clientas.

## Registro de cambios (Changelog)

### Cambios pasados
- Se definió el problema principal que busca resolver la aplicación.
- Se establecieron los objetivos y las funcionalidades principales.
- Se diseñaron los primeros wireframes de la aplicación.
- Se documentó el proyecto mediante GitHub y GitHub Wiki.

### Cambios actuales
- Se incorporaron conceptos de almacenamiento de datos y SQLite.
- Se actualizó la documentación del proyecto.
- Se mantiene la propuesta de permitir la reserva de varios turnos de manera más sencilla.

### Cambios futuros
- Continuar con el desarrollo de la aplicación en Android Studio.
- Implementar las funciones principales de reserva y gestión de turnos.
- Integrar el almacenamiento de los datos de los turnos.
- Realizar pruebas de funcionamiento y ajustes en la interfaz.
- Preparar la versión final del proyecto para el Módulo 8.

## Actualización final – Módulo 8

Durante las últimas semanas se completó el desarrollo de las funcionalidades principales de AgendaDeTurnos utilizando Android Studio y Kotlin.

### Funcionalidades implementadas

- Desarrollo de la pantalla principal de la aplicación.
- Incorporación de una pantalla para agregar nuevos turnos.
- Implementación de la consulta de disponibilidad.
- Desarrollo de la función de reservas recurrentes.
- Incorporación de una sección para visualizar los turnos registrados.
- Implementación de la opción para cancelar turnos.
- Almacenamiento persistente de la información de las reservas.

### Pruebas realizadas

- Ejecución de la aplicación en el emulador de Android Studio.
- Pruebas de registro y visualización de turnos.
- Verificación del funcionamiento de las reservas recurrentes.
- Comprobación del almacenamiento de los turnos.
- Pruebas de cancelación de reservas.

### Documentación final

- Actualización del repositorio de GitHub.
- Preparación de la presentación final del proyecto.
- Elaboración del informe final.
- Incorporación de los wireframes y documentación del desarrollo.
