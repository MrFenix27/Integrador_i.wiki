# Descripción General
El archivo flota.php es una página PHP que gestiona la administración de la flota de vehículos de una organización. Permite realizar las operaciones CRUD (Crear, Leer, Actualizar, y Eliminar) para los registros de vehículos en la base de datos. Incluye formularios y modales que interactúan con una base de datos y responden a eventos de botón.

# Funcionalidades Principales

## Registrar Datos

Cuando se activa el botón de registro (btn_registrar), se capturan los valores ingresados en los campos de formulario relacionados con la información del vehículo (tipo de flota, estado, sede, marca, modelo, serie, placa, descripción).
Se verifica si el nombre del vehículo ya existe en la base de datos. Si ya existe, se muestra un mensaje de alerta.
Si no existe, se inserta un nuevo registro en la tabla flota.

## Actualizar Datos

Cuando se activa el botón de edición (btn_editar), se capturan los valores del formulario de edición para modificar los datos de un vehículo específico.
La operación de actualización modifica el registro correspondiente en la base de datos según el identificador del vehículo.
Se muestra una alerta para informar el éxito o fallo de la actualización.

## Eliminar Datos

Al activar el botón de eliminación (btn_eliminar), se elimina el registro de la base de datos según el identificador proporcionado.
Una alerta indica si la eliminación fue exitosa o no.

## Listar Datos

La tabla muestra todos los vehículos registrados en la base de datos, con columnas para N°, Descripción, Marca, Modelo, Estado, Sede y Acciones.
La columna de Acciones contiene botones para editar y eliminar cada registro, integrados con modales para editar o confirmar la eliminación.
Estructura del Código

## Dependencias y Archivos Incluidos

conexion.php: se usa para gestionar la conexión a la base de datos.
header.php: archivo de encabezado para la plantilla de la página.

## Sección de Registro y Validación de Vehículos

La sección Registrar datos verifica la existencia de un vehículo con el mismo nombre antes de agregar uno nuevo.
Se utiliza una consulta INSERT INTO para registrar un nuevo vehículo en la tabla flota.

## Modales para Edición

Se incluyen modales en el HTML para actualizar y eliminar registros sin salir de la página.
El formulario de edición permite modificar cada campo de información de un vehículo en la base de datos.

## JavaScript y Alertas

Utiliza alertas de JavaScript para notificar al usuario sobre el éxito o fracaso de las operaciones (registro, actualización, eliminación).
Incluye scripts para activar funciones de la tabla y agregar interactividad.
