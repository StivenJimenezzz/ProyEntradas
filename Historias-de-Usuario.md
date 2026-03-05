# Historias de Usuario

Vinni - edited just now · **1 revision**

Esta página documenta las historias de usuario para el proyecto, siguiendo las mejores prácticas ágiles y el criterio **INVEST** (Independent, Negotiable, Valuable, Estimable, Small, Testable).

## Lista de Historias de Usuario

| Código | Nombre | Descripción (Como... quiero... para...) | PU (Talla) | Prioridad | Responsable |
|--------|--------|------------------------------------------|------------|-----------|-------------|
| HU001 | Crear álbum | **Como** usuario registrado, **quiero** crear nuevos álbumes para organizar mis fotos por categorías. | xs | Baja | @Vinni |
| HU005 | Gestionar perfil | **Como** usuario, **quiero** editar mi perfil para actualizar mi información personal y contraseña. | s | Media | @Vinni |
| HU00N | Recuperar contraseña | **Como** usuario, **quiero** poder recuperar mi contraseña para acceder a mi cuenta si la olvido. | s | Media | @Vinni |
| HU00M | Listar clientes | **Como** administrador, **quiero** ver un listado completo de clientes para gestionar su información y estado. | m | Alta | @Vinni |

> **Nota:** **PU = Talla de camisetas** (XS, S, M, L, XL). Esta técnica nos ayuda a estimar el esfuerzo de forma relativa, donde XS es una tarea muy pequeña y XL una muy grande o compleja.

---

## Información complementaria

### Criterios de Aceptación (Definition of Done)

Para que una historia de usuario se considere "terminada", debe cumplir con los siguientes criterios:
- El código ha sido desarrollado y sigue los estándares del proyecto.
- Se han creado y pasado las pruebas unitarias correspondientes.
- La funcionalidad ha sido probada en un entorno de integración.
- La documentación necesaria ha sido actualizada.
- El Product Owner ha revisado y aceptado la funcionalidad.

### Criterios de Validación (Ejemplo con Gherkin)

Los criterios de validación son fundamentales para detallar el comportamiento esperado. Se recomienda escribirlos usando la sintaxis **Gherkin** (Dado-Cuando-Entonces) para mayor claridad.

**Ejemplo para HU001 - Crear álbum:**

```gherkin
Escenario: Crear un álbum con nombre válido
  Dado que el usuario "Vinni" ha iniciado sesión
    Y está en la sección "Mis Álbumes"
  Cuando hace clic en el botón "Crear álbum"
    Y ingresa el nombre "Vacaciones 2024"
  Entonces se crea un nuevo álbum con el nombre "Vacaciones 2024"
    Y es visible en la lista de álbumes del usuario.

Escenario: Crear un álbum sin nombre
  Dado que el usuario "Vinni" ha iniciado sesión
    Y está en la sección "Mis Álbumes"
  Cuando hace clic en el botón "Crear álbum"
    Y deja el campo de nombre vacío
  Entonces el sistema muestra un mensaje de error: "El nombre del álbum es obligatorio"
    Y el álbum no es creado.