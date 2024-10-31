A continuación se muestran las interfaces que se han desarrollado para que se muestren en la interfaz grafica de nuestro proyecto. En pocas palabras son las vistas que van a interactuar con el usuario.

# 1. Introducción
Este proyecto es una aplicación web en PHP que permite realizar operaciones de mantenimiento sobre un registro de "Estado". Las funcionalidades incluidas son registrar, actualizar, listar y eliminar estados, con una interfaz de usuario diseñada para la gestión fácil de los registros de la base de datos.

# 2. Configuración Inicial

## 2.1 Requisitos

Servidor web (Apache recomendado)
PHP 7.4 o superior
Base de datos MySQL
Bootstrap y jQuery (para estilos y scripts de UI)

## 2.2 Configuración de Base de Datos
Crear una base de datos llamada mantenimiento.

Crear una tabla estado con las columnas:

idestado (int, auto_increment, primary key)
nombre_estado (varchar)
fechareg_estado (datetime, default CURRENT_TIMESTAMP)
Cargar los datos de conexión en el archivo conexion.php.

# 3. Funcionalidades

## 3.1 Registrar Estado
Formulario para agregar un nuevo estado a la base de datos, que incluye:

Validación para evitar duplicados.
Mensajes de confirmación o error para el usuario.

![image](https://github.com/user-attachments/assets/b272d44c-b036-4ce1-aa0a-7f6a16a4674f)

## 3.2 Editar Estado
Formulario de edición que permite actualizar el nombre de un estado existente.

Los datos se cargan en un modal mediante PHP y se editan desde allí.
![image](https://github.com/user-attachments/assets/2fa7c05b-f54e-44b4-8b14-684df95ee019)

## 3.3 Eliminar Estado
Permite eliminar un registro de la tabla estado.

Incluye mensajes de confirmación o error.

![image](https://github.com/user-attachments/assets/53bb5c04-3446-4c34-924b-a2cac899bf36)

# 4. Interfaz de Usuario (UI)

## 4.1 Estructura de la UI

La interfaz está organizada en secciones:

Cabecera de Contenido: Muestra la navegación principal.
Listado de Estados: Presenta los estados en una tabla, donde cada fila tiene opciones para editar o eliminar.
Registro de Estados: Formulario para crear nuevos estados.

## 4.2 Componentes

DataTable: Utilizado para mejorar la presentación de la lista de estados.
Bootstrap Modal: Modal usado para editar o eliminar estados.

## 4.3 Scripts

Incluye un script jQuery para inicializar DataTable y mostrar los datos de manera interactiva.

![image](https://github.com/user-attachments/assets/26205abe-f5d4-4dde-b0c4-e00bac769ab5)

# 5. Seguridad y Validación

## 5.1 Validación de Entrada

Se utiliza una validación mínima en el lado del servidor para evitar la inserción de entradas duplicadas en el campo nombre_estado.

## 5.2 Manejo de Errores

Se presentan alertas para los usuarios en caso de éxito o fallo en el registro, actualización o eliminación de datos.