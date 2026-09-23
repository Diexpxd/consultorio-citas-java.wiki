# Guías

## 1. Requisitos

- Java 11 o superior para ejecutar el programa.
- Para compilarlo: JDK 11 y Maven 3.9, o IntelliJ IDEA, que ya trae Maven.
- Git para clonar el repositorio.

## 2. Descargar el proyecto

```
git clone https://github.com/Diexpxd/consultorio-citas-java.git
cd consultorio-citas-java
```

La rama `master` tiene la versión estable, marcada con el tag `v1.0`. Para bajar exactamente esa versión:

```
git checkout v1.0
```

## 3. Configurar

La configuración está en `config/config.properties`:

```
# Carpeta donde se guardan los CSV
ruta.db=db
# Usuario que se crea si no hay ningun administrador
admin.usuario=admin
admin.contrasena.inicial=admin123
# Intentos para iniciar sesion
acceso.intentos.maximos=3
```

- `ruta.db`: carpeta de los CSV. Puede ser relativa a la carpeta del proyecto o una ruta completa.
- `admin.usuario` y `admin.contrasena.inicial`: solo se usan la primera vez, cuando `administradores.csv` está vacío. Se recomienda cambiarlos antes de la primera ejecución.
- `acceso.intentos.maximos`: cuántas veces se puede equivocar el usuario antes de que el programa se cierre.

Si el archivo se borra, el programa lo vuelve a crear con los valores de arriba.

## 4. Ejecutar

Siempre desde la carpeta del proyecto, porque ahí busca `config`, `db` y `logs`:

```
java -jar bin/consultorio-citas.jar
```

También se pueden usar `ejecutar.bat` en Windows o `ejecutar.sh` en Linux y Mac (`chmod +x ejecutar.sh` la primera vez).

Pasos para probarlo:

1. Entrar con `admin` / `admin123`.
2. Opción 1 para dar de alta un doctor, por ejemplo `D01`, `Laura Martinez Garza`, `Pediatria`.
3. Opción 2 para dar de alta un paciente, por ejemplo `P01`, `Carlos Perez Lopez`.
4. Opción 3 para crear una cita: id `C01`, fecha `05/10/2026 16:30`, motivo, `D01` y `P01`.
5. Opción 6 para ver las citas.
6. Opción 0 para salir.

Lo que pasa en el sistema se guarda en `logs/consultorio.log`.

## 5. Generar el JAR ejecutable

El proyecto usa Maven. El `pom.xml` tiene dos plugins configurados en la fase `package`:

- `maven-assembly-plugin` con `jar-with-dependencies`: genera un FAT JAR con Log4J2 adentro y con `consultorio.Main` como clase principal en el manifiesto. Lo deja en `bin/consultorio-citas.jar`.
- `maven-dependency-plugin`: copia las dependencias a `lib/`.

Desde la terminal:

```
mvn clean package
```

Desde IntelliJ IDEA: abrir el panel Maven, que está a la derecha, y dar doble clic en Lifecycle > package.

Para comprobar que funcionó:

```
java -jar bin/consultorio-citas.jar
```

## 6. Estructura del repositorio

```
bin/        JAR ejecutable
lib/        dependencias (log4j-api, log4j-core)
config/     config.properties
db/         CSV con los datos (ignorados por git)
logs/       consultorio.log (ignorado por git)
docs/       diagramas
src/main/java/consultorio   código fuente
src/main/resources          log4j2.xml
```

## 7. Ramas

- `master`: versión estable con el tag `v1.0`.
- `develop`: todos los commits del desarrollo.
- Una rama por funcionalidad, cada una unida a `develop` con merge: `estructura_base`, `diagramas`, `fat_jar`, `configuracion`, `logs`, `alta_doctores`, `alta_pacientes`, `crear_cita`, `control_acceso` y `documentacion`.
