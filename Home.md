# Acerca de

**Sistema de citas para consultorio** es un programa de consola hecho en Java 11 para la evidencia de la materia Computación en Java de la Universidad Tecmilenio.

Simula la administración de citas de un consultorio clínico:

- Dar de alta doctores con su id, nombre completo y especialidad.
- Dar de alta pacientes con su id y nombre completo.
- Crear citas con fecha, hora y motivo. Cada cita queda relacionada con un doctor y un paciente.
- Control de acceso: solo los administradores registrados pueden entrar, con su usuario y contraseña.
- Búsquedas de doctores por especialidad, de pacientes por nombre y de las citas de un doctor o paciente.

Toda la información se guarda en archivos CSV en la carpeta `db`. Si faltan, el programa los vuelve a crear al iniciar. La configuración está en `config/config.properties` y lo que pasa en el sistema (inicios de sesión, altas, errores) se registra en `logs/consultorio.log` usando Log4J2.

El programa se distribuye como un FAT JAR en `bin/consultorio-citas.jar`, así que corre en cualquier sistema operativo que tenga Java 11 o superior.

## Páginas

- [Proyecto](Proyecto): diagramas y descripción de cada clase.
- [Guías](Guias): cómo configurarlo, ejecutarlo y generar el JAR.

## Autor

Diego González Rodríguez. Versión estable: `v1.0`.
