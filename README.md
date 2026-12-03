# Correspondencia · control

Repositorio **público** de control de la plataforma Correspondencia. Solo contiene dos archivos:

- **`estado.json`**: encender y apagar la plataforma, y decidir qué correos pueden usarla.
  - `"activo": false` la apaga para todos en unos 5 minutos y muestra el `"mensaje"`.
  - `"dominios_permitidos"`: por ejemplo `["bakertilly.co"]`. Vacío permite cualquier correo.
  - `"usuarios_permitidos"` / `"usuarios_bloqueados"`: listas de correos.
- **`index.html`**: la pantalla de la aplicación. Cada PC descarga la última versión al abrir el programa.

**Apagado total:** si vuelves **privado** este repositorio, los programas se bloquean en unos 5 minutos.
