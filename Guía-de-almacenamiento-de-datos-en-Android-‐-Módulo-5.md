El desarrollo de una aplicación móvil requiere no solo diseñar las pantallas que utilizará el usuario, sino también determinar cómo se almacenará y administrará la información generada dentro de ellas. En esta guía se explica la relación entre los wireframes, el almacenamiento de datos y SQLite en Android.

1. Del wireframe a los datos

Un wireframe permite representar visualmente cómo estará organizada una pantalla y qué acciones podrá realizar el usuario. Sin embargo, muchas de esas acciones generan información que debe ser almacenada.

En mi proyecto de gestión de turnos, por ejemplo, una clienta puede seleccionar una fecha, un horario y un servicio. El wireframe representa visualmente este proceso, mientras que la base de datos permite guardar la información seleccionada.

El proceso puede entenderse de esta manera:

Usuario selecciona un turno → la aplicación recibe los datos → los datos se almacenan → la aplicación puede recuperarlos posteriormente.

2. ¿Qué es SQLite?

SQLite es una herramienta que permite almacenar datos estructurados en una base de datos local dentro del dispositivo. Android permite trabajar con SQLite para guardar información que posteriormente puede ser consultada, modificada o eliminada.

En una aplicación de turnos se podrían guardar datos como:

| ID | Fecha | Hora | Servicio |
| --- | --- | --- | --- |
| 1 | 25/09/2026 | 14:00 | Semipermanente |
| 2 | 10/10/2026 | 14:00 | Semipermanente |

Cada fila representa un turno y las columnas representan los diferentes datos asociados a ese turno.

3. Operaciones con los datos

Una aplicación necesita realizar distintas operaciones sobre la información almacenada.

Insertar: permite guardar un nuevo turno.

Consultar: permite recuperar y mostrar los turnos almacenados.

Actualizar: permite modificar un turno existente.

Eliminar: permite borrar un turno, por ejemplo, cuando una clienta cancela una reserva.

Aplicado al proyecto:

La clienta toca “Agregar turno” → INSERTAR

La clienta consulta sus próximos turnos → CONSULTAR

La clienta cambia un horario → ACTUALIZAR

La clienta cancela un turno → ELIMINAR

4. Relación con los wireframes

Los wireframes muestran la parte de la aplicación con la que interactúa el usuario, mientras que la base de datos administra la información necesaria para que esas pantallas funcionen.

Por ejemplo:

Pantalla de calendario
↓
La clienta selecciona fecha y horario.
↓
Agregar turno
↓
La aplicación procesa la selección.
↓
Base de datos
↓
Se almacena la información del turno.
↓
Pantalla de confirmación
↓
La aplicación muestra la información guardada.

Por esta razón, el diseño de una aplicación no consiste solamente en determinar cómo se verá cada pantalla. También es necesario pensar qué datos necesitará cada una y cómo serán almacenados y recuperados.

5. Ejemplo aplicado al proyecto

Supongamos que una clienta selecciona un turno para el 25 de septiembre a las 14:00. Al confirmar la selección, la aplicación deberá almacenar esa información para poder recuperarla posteriormente.

Si además se implementa la posibilidad de reservar varios turnos consecutivos, la aplicación deberá administrar cada una de esas reservas y conservar los datos correspondientes.

Esto demuestra cómo una función que inicialmente aparece representada de manera visual en un wireframe necesita una estructura de almacenamiento para poder funcionar realmente.

Conclusión

Los wireframes y las bases de datos cumplen funciones diferentes pero complementarias. El wireframe permite planificar la interacción del usuario con la aplicación, mientras que SQLite permite almacenar y administrar la información generada durante esas interacciones.

Comprender esta relación permite pasar del diseño visual de una aplicación a la planificación de su funcionamiento interno.

### Referencia

Android Developers. (s. f.). *Cómo guardar datos con SQLite*. Google.  
https://developer.android.com/training/data-storage/sqlite?hl=es-419

