# Pruebas de autenticación y roles (Guía 05)

Fecha: 30/11/2026 · Responsable: Bruno Manuel Pauccar Condori

| Caso | Resultado | Observación |
|------|-----------|-------------|
| CP01 | OK | Ingreso exitoso como admin@posta.test; muestra «Administrador · Administrador» y botón Salir. |
| CP02 | OK | Muestra «Correo o contraseña incorrectos.» y conserva el correo ingresado. |
| CP03 | OK | Muestra el mismo mensaje genérico de error sin revelar si el correo existe. |
| CP04 | OK | Valida y muestra los mensajes de campo obligatorio para correo y contraseña. |
| CP05 | OK | Al sexto intento fallido seguido responde 429 Too Many Requests por throttle:5,1. |
| CP06 | OK | Sin sesión redirige a /login y tras autenticarse vuelve automáticamente a /pacientes. |
| CP07 | OK | Con sesión activa, el middleware guest redirige de /login hacia inicio (/). |
| CP08 | OK | Al cerrar sesión invalida el token y vuelve a exigir login al intentar abrir /pacientes. |
| CP09 | OK | Recepción registra un nuevo paciente y muestra el aviso verde de confirmación. |
| CP10 | OK | Recepción recibe 403 · Acceso denegado al intentar ingresar por URL a /personal-medico y /usuarios. |
| CP11 | OK | En la ficha del paciente, recepción ve el botón Editar pero no el formulario Eliminar. |
| CP12 | OK | Médico accede en modo solo lectura a /pacientes y sus fichas (sin botones de acción). |
| CP13 | OK | Médico recibe 403 · Acceso denegado al escribir /pacientes/create en la barra de direcciones. |
| CP14 | OK | Administrador elimina un paciente sin citas registradas y recibe aviso de confirmación. |
| CP15 | OK | Valida longitud mínima y muestra «La contraseña debe tener al menos 8 caracteres.». |
| CP16 | OK | Usuario creado inicia sesión correctamente y el menú muestra solo las opciones de su rol. |
| CP17 | OK | Al editar un usuario dejando la contraseña en blanco, conserva su clave anterior sin alterar. |
| CP18 | OK | Impide cambiar el propio rol con mensaje de error y oculta el botón Eliminar en la propia cuenta. |
| CP19 | OK | php artisan route:list -v confirma la asignación de RolMiddleware según la matriz de permisos. |

## Cuentas de prueba (Guía 05)

Después de ejecutar `php artisan migrate:fresh --seed`, el sistema cuenta con los siguientes usuarios de prueba (contraseña para todos: `password`):

| Rol | Correo electrónico | Contraseña |
|-----|--------------------|------------|
| Administrador | `admin@posta.test` | `password` |
| Personal médico | `medico@posta.test` | `password` |
| Recepción | `recepcion@posta.test` | `password` |

## Matriz de permisos por rol

| Acción | Administrador | Personal médico | Recepción | Requerimiento |
|--------|:-------------:|:---------------:|:---------:|:-------------:|
| Iniciar y cerrar sesión | ✔ | ✔ | ✔ | RF01 |
| Listar y ver pacientes | ✔ | ✔ | ✔ | RF05 |
| Registrar y editar pacientes | ✔ | ✖ | ✔ | RF04, RF06 |
| Eliminar pacientes | ✔ | ✖ | ✖ | RF07 |
| Gestionar personal médico | ✔ | ✖ | ✖ | RF08, RF09 |
| Gestionar usuarios y roles | ✔ | ✖ | ✖ | RF02 |