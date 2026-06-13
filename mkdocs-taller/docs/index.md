# Studium Plus

**Studium Plus** es un aula virtual para los círculos de estudio de la
Universidad Centroamericana "José Simeón Cañas" (UCA). Centraliza la
interacción entre estudiantes, catedráticos y administradores: gestión de
cursos, recursos académicos, perfiles y comunicaciones desde una sola interfaz.

![Pantalla de inicio de sesión de Studium Plus](img/studium-login.png)

## Roles de usuario

La aplicación muestra vistas y permisos distintos según el tipo de usuario:

| Rol                   | Identificador | Cómo se asigna                                      |
| --------------------- | ------------- | --------------------------------------------------- |
| Estudiante (tutorado) | `tipo = 2`    | Correo que empieza con 8 dígitos (carnet UCA)       |
| Catedrático / Tutor   | `tipo = 3`    | Cualquier otro correo de un dominio permitido       |
| Administrador         | `tipo = 1`    | Asignado manualmente desde el backend               |

!!! note "Proyecto de software libre"
    Studium Plus es de código abierto bajo licencia **AGPL v3**. El frontend
    está construido como una SPA con React y delega la autenticación a Keycloak.

## ¿Por dónde empiezo?

Si vas a levantar el proyecto, sigue la [guía de instalación](instalacion.md).
Para entender cómo está construido, revisa la [arquitectura](arquitectura.md).