# Proyecto

## Diagrama de flujo

![Diagrama de flujo](https://raw.githubusercontent.com/Diexpxd/consultorio-citas-java/master/docs/diagrama_flujo.png)

El programa primero lee la configuración y revisa que existan los CSV. Luego carga los datos, pide usuario y contraseña con un número máximo de intentos y muestra el menú hasta que se elige salir. Cualquier error se muestra en pantalla y se regresa al menú.

## Diagrama de clases

![Diagrama de clases](https://raw.githubusercontent.com/Diexpxd/consultorio-citas-java/master/docs/diagrama_clases.png)

El código está en `src/main/java/consultorio` y se divide en cinco paquetes.

## Paquete `modelo`

### Identificable (interfaz)
Lo implementan todas las clases que se guardan en CSV.

| Método | Descripción |
|---|---|
| `String getId()` | Regresa el identificador único. |
| `String[] aCampos()` | Regresa los datos del objeto como arreglo, en el orden de las columnas del CSV. |

### Persona (clase abstracta, implementa Identificable)
Base de Doctor, Paciente y Administrador.

| Variable | Tipo | Descripción |
|---|---|---|
| `id` | String | Identificador único. No puede estar vacío. |
| `nombreCompleto` | String | Nombre completo. No puede estar vacío. |

| Método | Descripción |
|---|---|
| `getId()`, `getNombreCompleto()` | Getters. |
| `abstract String getTipo()` | Cada hija regresa su tipo ("Doctor", "Paciente", "Administrador"). |
| `toString()` | Formato `[Tipo] id - nombre`. |

### Doctor (hereda de Persona)
| Variable | Tipo | Descripción |
|---|---|---|
| `especialidad` | String | Especialidad médica. No puede estar vacía. |

Métodos: `getEspecialidad()`, `getTipo()`, `aCampos()` (id, nombre, especialidad) y `toString()`, que agrega la especialidad entre paréntesis.

### Paciente (hereda de Persona)
Solo usa el id y el nombre. Métodos: `getTipo()` y `aCampos()` (id, nombre).

### Administrador (hereda de Persona)
| Variable | Tipo | Descripción |
|---|---|---|
| `hashContrasena` | String | Hash SHA-256 de la contraseña. La contraseña no se guarda directa. |

Métodos: `getHashContrasena()`, `getTipo()` y `aCampos()` (id, nombre, hash).

### Cita (implementa Identificable)
| Variable | Tipo | Descripción |
|---|---|---|
| `FORMATO` | DateTimeFormatter (static) | Formato `dd/MM/yyyy HH:mm` para leer y guardar fechas. |
| `id` | String | Identificador de la cita. |
| `fechaHora` | LocalDateTime | Fecha y hora. |
| `motivo` | String | Motivo de la cita. |
| `doctor` | Doctor | Doctor que atiende. |
| `paciente` | Paciente | Paciente de la cita. |

Métodos: getters de cada variable, `aCampos()` (guarda solo los ids del doctor y del paciente) y `toString()`.

## Paquete `datos`

### Repositorio&lt;T&gt; (interfaz)
| Método | Descripción |
|---|---|
| `void guardar(T elemento)` | Guarda un elemento nuevo. Lanza error si el id ya existe. |
| `Optional<T> buscarPorId(String id)` | Busca por id. |
| `List<T> listar()` | Todos los elementos. |
| `boolean existe(String id)` | Indica si el id ya está registrado. |

### RepositorioCsv&lt;T&gt; (clase abstracta, implementa Repositorio)
Maneja un archivo CSV dentro de la carpeta `db`.

| Variable | Tipo | Descripción |
|---|---|---|
| `archivo` | Path | Ruta del CSV. |
| `encabezado` | String | Primera línea del CSV. |
| `elementos` | Map&lt;String, T&gt; | Elementos cargados en memoria, por id. |

| Método | Descripción |
|---|---|
| `prepararArchivo()` | Crea la carpeta y el archivo con su encabezado si no existen. |
| `cargar()` | Lee el archivo línea por línea. Las líneas con error se ignoran y se registran en el log. |
| `escribir()` | Vuelve a escribir el archivo completo después de cada alta. |
| `abstract T desdeCampos(String[] campos)` | Cada hija convierte una línea en su objeto. |

### DoctorRepositorio, PacienteRepositorio, AdministradorRepositorio, CitaRepositorio
Heredan de RepositorioCsv y manejan `doctores.csv`, `pacientes.csv`, `administradores.csv` y `citas.csv`.

- `AdministradorRepositorio.crearAdministradorPorDefecto(usuario, contrasena)`: crea el administrador inicial si no hay ninguno.
- `CitaRepositorio` recibe los repositorios de doctores y pacientes, y al cargar busca a cada uno por su id para armar la relación.

## Paquete `servicio`

### Consultorio
Junta los cuatro repositorios y tiene las reglas del sistema.

| Método | Descripción |
|---|---|
| `Consultorio(Configuracion)` | Crea los repositorios y carga los datos. Las citas se cargan al final porque necesitan a los doctores y pacientes. |
| `altaDoctor(id, nombre, especialidad)` | Registra un doctor. |
| `altaPaciente(id, nombre)` | Registra un paciente. |
| `crearCita(id, fechaHora, motivo, idDoctor, idPaciente)` | Valida que existan el doctor y el paciente, que la fecha no haya pasado y que ninguno de los dos tenga otra cita a esa hora. |
| `listarDoctores()`, `listarPacientes()`, `listarCitas()` | Listas completas. Las citas salen ordenadas por fecha. |
| `buscarDoctoresPorEspecialidad(texto)` | Doctores cuya especialidad contiene el texto. |
| `buscarPacientesPorNombre(texto)` | Pacientes cuyo nombre contiene el texto. |
| `citasDe(id)` | Citas de un doctor o de un paciente. |
| `getControlAcceso()` | Regresa el ControlAcceso. |

### ControlAcceso
| Variable | Tipo | Descripción |
|---|---|---|
| `administradores` | Repositorio&lt;Administrador&gt; | Usuarios registrados. |
| `intentosMaximos` | int | Intentos permitidos, sale de la configuración. |

| Método | Descripción |
|---|---|
| `autenticar(id, contrasena)` | Compara el hash de la contraseña. Registra en el log los intentos correctos y fallidos. |
| `altaAdministrador(id, nombre, contrasena)` | Registra otro administrador. La contraseña debe tener mínimo 6 caracteres. |
| `getIntentosMaximos()` | Getter. |

## Paquete `config`

### Configuracion
Lee `config/config.properties`. Si no existe, lo crea con valores por defecto.

| Método | Propiedad | Valor por defecto |
|---|---|---|
| `getRutaDb()` | `ruta.db` | `db` |
| `getAdminUsuario()` | `admin.usuario` | `admin` |
| `getAdminContrasenaInicial()` | `admin.contrasena.inicial` | `admin123` |
| `getIntentosMaximos()` | `acceso.intentos.maximos` | `3` |

## Paquete `util`

- **Csv**: `unir(campos)` arma una línea CSV poniendo entre comillas los campos que traen comas; `separar(linea)` hace lo contrario.
- **Seguridad**: `hash(texto)` regresa el SHA-256 en hexadecimal.

## Clase principal `Main`

Tiene el método `main`, el inicio de sesión (`iniciarSesion`), el menú (`mostrarMenu`) y la lectura del teclado: `leer`, `leerFecha`, que repite hasta que la fecha tenga el formato correcto, y `leerContrasena`, que oculta la contraseña cuando hay consola. Todas las opciones están dentro de un `try-catch`, así que si ocurre una excepción se muestra el mensaje y el programa sigue.
