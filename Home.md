# Casos de uso

## CU-01: Gestión de cuentas de clientes (RF01)

**Descripción:** Permite administrar el acceso de los clientes al sistema, ya sea porque el administrador crea la cuenta o porque el propio cliente se autoregistra, y posteriormente inicia sesión para acceder al catálogo.

**Actores:** Cliente, Administrador

**Precondición:**
- El sistema debe estar disponible.
- No debe existir una cuenta previa con el mismo correo (para registro o creación).
- El cliente debe tener una cuenta creada previamente para poder iniciar sesión.

**Secuencia normal:**
1. El actor selecciona la opción "crear cuenta" o "iniciar sesión".
2. *(Camino A - Admin)* El administrador ingresa los datos del nuevo cliente (nombre, correo, contraseña temporal) y el sistema los guarda.
3. *(Camino B - Cliente)* El cliente ingresa sus propios datos (nombre, correo, contraseña) y el sistema crea la cuenta.
4. El cliente ingresa sus credenciales (correo y contraseña) en el formulario de login.
5. El sistema valida las credenciales contra la base de datos.
6. El sistema concede el acceso y redirige al cliente al catálogo de zapatos.

**Postcondición:** La cuenta del cliente queda registrada en el sistema, y/o el cliente queda autenticado con una sesión activa.

**Alternativas:**
- **A1:** Datos inválidos o correo ya registrado → el sistema muestra un mensaje de error y solicita corrección (vuelve al paso 2 o 3).
- **A2:** Credenciales incorrectas en el login → el sistema deniega el acceso y muestra un mensaje de error (vuelve al paso 4).

**Adicional:** Las contraseñas deben almacenarse cifradas (hash) en la base de datos; se recomienda validar el formato del correo antes de guardar.

---

## Otros casos de uso (pendientes de detallar)

- CU-02: Gestión de cuentas de trabajadores (RF02)
- CU-03: Consulta de catálogo (RF03, RF04)
- CU-04: Gestión de inventario (RF05, RF06)
- CU-05: Eliminación de cuentas (RF07, RF08)

Ver el diagrama general en [[Diagrama de Casos de Uso]].


