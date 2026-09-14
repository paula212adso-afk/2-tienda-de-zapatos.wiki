# Zapatería - PMV

Proyecto académico (SENA) para un sistema de gestión de una zapatería, desarrollado en **Node.js + MySQL + JavaScript**, basado en el proyecto base de peluquería asignado por el profesor.

## Descripción general

El sistema permite administrar el acceso de **clientes**, **trabajadores** y un **administrador**, así como la consulta y gestión del **inventario de calzado**. Es un Producto Mínimo Viable (PMV): cubre solo lo esencial para el ejercicio académico, sin módulos adicionales de pagos, facturación o reportes.

## Roles del sistema

| Rol | Descripción |
|---|---|
| **Cliente** | Se registra, inicia sesión y consulta el catálogo de zapatos disponibles. |
| **Trabajador** | Inicia sesión, consulta el inventario y gestiona (agrega, edita, elimina) los productos. |
| **Administrador** | Crea cuentas de clientes y trabajadores, gestiona el inventario y elimina cuentas. |

## Contenido de la wiki

- [[Requisitos Funcionales]]
- [[Casos de Uso]]
- [[Diagrama de Casos de Uso]]

## Base del proyecto

Este proyecto parte del ejercicio base **peluquería-SENA** (Node/MySQL/JavaScript), donde el profesor definió la estructura de roles (Admin - Cliente - Trabajador) y la lógica de citas/horarios. Para la zapatería, esa lógica se adaptó al **inventario de calzado**, ya que se trata de un negocio de venta y no de servicios por cita.
