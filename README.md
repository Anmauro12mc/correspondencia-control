# Correspondencia · control

Repositorio **público** de control de la plataforma Correspondencia.

- **`estado.json`**: encender y apagar la plataforma.
  - `"activo": false` la apaga para todos en unos 5 minutos y muestra el `"mensaje"`.
  - `"administradores"`: usuarios que ven el panel de Administración (crear usuarios, prender/apagar).
  - `"dominios_permitidos"`, `"usuarios_permitidos"`, `"usuarios_bloqueados"`: filtros opcionales sobre el correo de Outlook.
- **`index.html`**: la pantalla de la aplicación. Cada PC descarga la última versión al abrir el programa.
- **`version.json`** y **Releases**: el `.exe` más reciente. Lo publica GitHub Actions; cada PC se actualiza solo.

Descarga para instalar en un PC nuevo: https://github.com/Anmauro12mc/correspondencia-control/releases/latest/download/Correspondencia.exe

**Apagado total:** si vuelves **privado** este repositorio, los programas se bloquean en unos 5 minutos.
