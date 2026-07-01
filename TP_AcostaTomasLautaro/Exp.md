# Documentación Funcional – Sistema Bancario Integrado

## Descripción

El proyecto consiste en una solución compuesta por una aplicación administrativa y un portal web que operan sobre una misma base de datos.

La finalidad es administrar clientes, asociar tarjetas y permitir la consulta posterior desde una interfaz web.

---

## Tecnologías utilizadas

* C#
* .NET
* PHP
* HTML
* Tailwind CSS
* MySQL
* GitHub

---

## Componentes del sistema

### Módulo Administrativo

Desarrollado en C#.

Permite:

* Registrar clientes.
* Crear tarjetas.
* Consultar registros.
* Generar liquidaciones.

---

### Módulo Web

Desarrollado con PHP.

Permite:

* Activar acceso del usuario.
* Iniciar sesión.
* Consultar información vinculada a la cuenta.

---

## Funcionamiento General

### Alta de Información

Desde el módulo administrativo se registran los datos necesarios para habilitar la operación del sistema.

### Activación

El usuario completa sus datos y habilita su acceso.

### Autenticación

El sistema valida usuario y contraseña.

### Consulta

Una vez dentro del portal se muestran datos asociados a la cuenta y resúmenes registrados.

---

## Organización de Datos

### usuarios

Información general del cliente.

### tarjetas

Datos asociados a la cuenta emitida.

### liquidaciones

Información económica registrada por período.

---

## Funcionalidades disponibles

Menú administrativo:

1. Registrar tarjeta.
2. Consultar registros.
3. Visualizar información.
4. Eliminar datos.
5. Generar liquidaciones.
6. Finalizar ejecución.

---

## Validaciones realizadas

Se comprobó el flujo completo:

* Registro.
* Emisión.
* Activación.
* Inicio de sesión.
* Consulta.
* Generación de liquidaciones.

---

## Consideraciones

El sistema fue desarrollado con fines académicos y se mantuvo una estructura simplificada para facilitar pruebas e integración entre tecnologías.
