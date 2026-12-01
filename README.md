# Entrega_Proyecto_Main2.py_TPI_FINAL_C26206
Este es la culminación del proyecto Main2.py para Talento Tech


Sistema de gestión de inventario por consola en Python con persistencia en **SQLite** (`inventario.db`) y soporte opcional de colores en terminal mediante **colorama**.

## Estructura del repositorio

* `main2.py`: Programa principal con el menú interactivo, validaciones de entrada, operaciones CRUD, búsquedas y reporte de bajo stock.
* `menu.bat`: Lanzador para Windows que permite verificar/instalar dependencias desde `requirements.txt` y ejecutar `main2.py`.
* `requirements.txt`: Dependencias externas del proyecto (como `colorama`).
* `inventario.db`: Base de datos SQLite generada automáticamente al iniciar la aplicación si no existe.

## Base de datos (`inventario.db`)

Al conectarse, la aplicación crea la base de datos `inventario.db` y la tabla `productos` con la siguiente estructura:

| Columna | Tipo SQLite | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Identificador único del producto |
| `nombre` | `TEXT` | `NOT NULL` | Nombre del producto |
| `descripcion` | `TEXT` | — | Breve descripción opcional |
| `cantidad` | `INTEGER` | `NOT NULL` | Stock disponible (entero mayor o igual a 0) |
| `precio` | `REAL` | `NOT NULL` | Precio unitario redondeado a 2 decimales (>= 0) |
| `categoria` | `TEXT` | — | Categoría opcional del producto |

## Funcionalidades

Desde el menú principal de `main2.py` podés acceder a:

1. **Registrar nuevo producto:** Solicita y valida nombre, descripción, categoría, cantidad y precio, guardando el registro con `INSERT`.
2. **Visualizar productos registrados:** Lista todos los productos ordenados por `id`.
3. **Actualizar producto por ID:** Busca el producto por `id` y permite modificar sus datos o conservar los actuales presionando `Enter`.
4. **Eliminar producto por ID:** Muestra el producto encontrado y solicita confirmación (`s/n`) antes de borrarlo.
5. **Buscar producto:** Permite buscar por **ID**, **nombre** o **categoría** (sin distinguir mayúsculas/minúsculas en texto).
6. **Reporte de stock bajo:** Muestra los productos cuya `cantidad` es menor o igual al límite indicado.
7. **Salir:** Cierra la conexión a la base de datos y finaliza el programa.

## Ejecución

### Opción 1: Usando `menu.bat` en Windows

1. Colocá `main2.py`, `menu.bat` y `requirements.txt` en la misma carpeta.
2. Ejecutá `menu.bat` (si lo corrés desde el Escritorio u otra ruta protegida de Windows, usá **Ejecutar como administrador**).
3. Seleccioná la opción `1` para verificar o instalar librerías y luego la opción `2` para ejecutar `main2.py`.

### Opción 2: Desde terminal con Python

```bash
pip install -r requirements.txt
python main2.py
