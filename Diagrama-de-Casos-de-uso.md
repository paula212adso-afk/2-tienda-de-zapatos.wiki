# Diagrama de casos de uso

## Diagrama general del sistema

Actores (Cliente, Trabajador, Admin) y sus casos de uso principales, agrupados por rol.

```plantuml
@startuml
left to right direction

actor Cliente
actor Trabajador
actor Administrador as Admin

rectangle "Sistema zapatería" {
  usecase "Registrarse" as UC1
  usecase "Iniciar sesión" as UC2
  usecase "Ver catálogo" as UC3
  usecase "Gestionar stock" as UC4
  usecase "Crear cuentas" as UC5
  usecase "Eliminar cuenta" as UC6
  usecase "Eliminar stock" as UC7
}

Cliente --> UC1
Cliente --> UC2
Cliente --> UC3

Trabajador --> UC2
Trabajador --> UC3
Trabajador --> UC4

Admin --> UC5
Admin --> UC6
Admin --> UC7
Admin --> UC3
@enduml
```

## Diagrama detallado de RF01 (gestión de cuentas de clientes)

```plantuml
@startuml
left to right direction

actor Cliente
actor Administrador as Admin

rectangle "Sistema zapatería" {
  usecase "Crear cuenta de cliente" as UC1
  usecase "Registrarse" as UC2
  usecase "Iniciar sesión" as UC3
}

Admin --> UC1
Cliente --> UC2
Cliente --> UC3
UC1 .> UC3 : <<extend>>
UC2 .> UC3 : <<extend>>
@enduml
```

> Para visualizar estos diagramas, pega el código en [plantuml.com/plantuml](http://www.plantuml.com/plantuml/uml/) o usa la extensión de PlantUML en VS Code / StarUML.
