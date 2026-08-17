# Proyecto Final - Taller de Reparaciones TI

## Descripción

Sistema web desarrollado en ASP.NET Core Razor Pages para la gestión de un taller de reparaciones de equipos tecnológicos.

El sistema permite administrar usuarios, equipos, técnicos, reparaciones, asignaciones y detalles de reparación, utilizando una base de datos relacional en SQL Server.

## Funcionalidades

### Login

- Inicio de sesión mediante usuario y contraseña.
- Validación de credenciales almacenadas en la base de datos.

### Gestión de Usuarios

- Agregar usuarios.
- Consultar usuarios.
- Actualizar usuarios.
- Eliminar usuarios.

### Gestión de Equipos

- Agregar equipos.
- Consultar equipos.
- Actualizar equipos.
- Eliminar equipos.

### Gestión de Técnicos

- Agregar técnicos.
- Consultar técnicos.
- Actualizar técnicos.
- Eliminar técnicos.

### Gestión de Reparaciones

- Agregar reparaciones.
- Consultar reparaciones.
- Actualizar reparaciones.
- Eliminar reparaciones.

### Gestión de Asignaciones

- Agregar asignaciones.
- Consultar asignaciones.
- Actualizar asignaciones.
- Eliminar asignaciones.

### Gestión de Detalles de Reparación

- Agregar detalles de reparación.
- Consultar detalles.
- Actualizar detalles.
- Eliminar detalles.

## Base de Datos

Tablas utilizadas:

- Usuarios
- Equipos
- Tecnicos
- Reparaciones
- Asignaciones
- DetallesReparacion
- UsuariosLogin

La base de datos implementa:

- Llaves Primarias (PK)
- Llaves Foráneas (FK)
- Relaciones entre tablas
- Integridad referencial

## Procedimientos Almacenados

Se implementaron procedimientos almacenados para reemplazar consultas SQL directas.

Ejemplos:

- SP_AgregarUsuario
- SP_ListarUsuarios
- SP_ActualizarUsuario
- SP_EliminarUsuario

## Tecnologías Utilizadas

- C#
- ASP.NET Core Razor Pages
- SQL Server
- SQL Server Management Studio
- HTML
- CSS
- GitHub

Anthony Steven Bonilla Araya

Universidad Hispanoamericana

Programación II
