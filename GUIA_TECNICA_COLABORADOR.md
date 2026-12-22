# MCP Assistant — Guía Técnica para Colaboradores (Onboarding)

**Documento para:** Desarrolladores / Colaboradores técnicos  
**Referencia de negocio:** [PROYECTO_EJECUTIVO_MCP_ASSISTANT.md](./PROYECTO_EJECUTIVO_MCP_ASSISTANT.md)  
**Repositorio local objetivo:** `F:\mcp-assistant`

---

## Propósito, Metas y Objetivos

* **Razón de ser:** Eliminar la barrera técnica de instalar, mantener y sincronizar manualmente asistentes de desarrollo con IA (**OpenCode**, **GitHub Copilot** y **Antigravity**) y sus servidores **MCP**, permitiendo que cualquier desarrollador, equipo o agencia trabaje con un entorno unificado en minutos y sin errores de configuración.
* **Meta principal:** Construir y comercializar el asistente de escritorio multiplataforma de referencia para la instalación guiada, traducción de esquemas MCP y diagnóstico automático entre las tres plataformas.
* **Objetivos clave:**
  1. Reducir el tiempo de puesta en marcha de un entorno MCP completo de horas a menos de 5 minutos.
  2. Garantizar seguridad e integridad mediante descargas oficiales, respaldos automáticos y almacenamiento cifrado de credenciales.
  3. Estandarizar perfiles reutilizables para equipos y agencias con un modelo comercial sostenible (Community, Pro y Teams).
  4. Operar de forma resiliente y legalmente protegida desde Venezuela hacia el mercado global.

---

## 1. ¿Qué estamos construyendo?
Una aplicación de escritorio multiplataforma (Windows, macOS y Linux) que:
1. Detecta prerequisitos del sistema (`node`/`npx`, `python`/`uv`, `git`, CLIs).
2. Descarga/actualiza **OpenCode**, **GitHub Copilot / VS Code** y **Antigravity** desde sus fuentes oficiales.
3. Mantiene un **registro unificado de servidores MCP** y lo traduce al formato exacto de cada herramienta.
4. Ejecuta **backups automáticos + *merge* no destructivo** y valida la conexión desde un panel **Doctor**.

---

## 2. Stack Técnico
* **Shell / Empaquetado:** Tauri 2 (`.msi`/`.exe`, `.dmg`, `.AppImage`/`.deb`)
* **Frontend:** React + TypeScript + Vite
* **Backend nativo:** Rust (`src-tauri/src/`)
* **CI/CD Multiplataforma:** GitHub Actions (runners para Windows, macOS y Linux)
* **Plugins Tauri 2 previstos:**
  * `tauri-plugin-shell` — ejecución controlada de CLIs y lectura de versiones.
  * `tauri-plugin-fs` — lectura, backup y escritura atómica de configs.
  * `tauri-plugin-os` — detección de SO y arquitectura.
  * `tauri-plugin-updater` — auto-actualización vía GitHub Releases.
  * Almacenamiento seguro de secretos (keyring del SO: Credential Manager / Keychain / libsecret).

---

## 3. Configuración del Entorno (Windows, cuidando disco `C:`)
Como el disco `C:` suele tener poco espacio, redirige las cachés pesadas al disco `F:` antes de compilar:

```powershell
# Variables de entorno de sesión (o permanentes en Sistema)
$env:RUSTUP_HOME = "F:\.rustup"
$env:CARGO_HOME  = "F:\.cargo"
$env:npm_config_cache = "F:\.npm-cache"
```

### Prerequisitos
1. **Node.js LTS** (`node -v`, `npm -v`)
2. **Rust via `rustup`** (`rustc --version`, `cargo --version`)
3. **Microsoft C++ Build Tools** (carga *Desktop development with C++*)
4. **WebView2** (incluido en Windows 10/11)

---

## 4. Estructura Propuesta del Repositorio

```text
F:\mcp-assistant/
├── docs/                          # Documentación ejecutiva y técnica
├── .github/workflows/             # Builds cruzados (Windows, macOS, Linux)
├── src/                           # Frontend React + TypeScript
│   ├── components/                # UI reutilizable (tarjetas, consola de logs, toggles)
│   ├── pages/                     # 4 vistas: Inicio, Wizard, MCPs, Doctor/Backups
│   └── types/                     # Tipos compartidos del registro unificado
└── src-tauri/                     # Backend nativo Rust
    ├── capabilities/              # Permisos explícitos Tauri 2 (mínimo privilegio)
    ├── tauri.conf.json            # Configuración de app, ventana y bundling
    └── src/
        ├── scanner.rs             # Detección de SO, Node, uv, Git y CLIs
        ├── installer.rs           # Descarga/instalación + stream de logs
        ├── schema_adapter.rs      # Traductor neutral -> OpenCode / Antigravity / Copilot
        ├── config_manager.rs      # Backup fechado + merge seguro JSON/JSONC
        └── doctor.rs              # Pruebas de conexión MCP y diagnóstico
```

---

## 5. Esquemas de Configuración MCP a Soportar

El corazón del proyecto es traducir un **esquema interno neutral** hacia cada cliente:

| Herramienta | Ruta típica | Clave raíz | Particularidades |
| :--- | :--- | :--- | :--- |
| **OpenCode** | `~/.config/opencode/opencode.jsonc` (o raíz del proyecto) | `mcp` | Soporta JSONC (comentarios); campos `type: "remote"`, `url`, `enabled`, `headers` con `{env:VAR}` |
| **Antigravity** | `~/.gemini/antigravity/mcp_config.json` (`%USERPROFILE%\.gemini\antigravity\mcp_config.json` en Windows) | `mcpServers` | En servidores HTTP/remotos suele usar **`serverUrl`** en lugar de `url` |
| **GitHub Copilot / VS Code** | Config de usuario o workspace de VS Code | `mcp.servers` / `servers` | Adaptar según `stdio` o `http`/`sse` |

---

## 6. Backlog Inicial del MVP (Orden Sugerido)

- [ ] **Scaffold base:** inicializar `Tauri 2 + React + TS` en `F:\mcp-assistant`.
- [ ] **Módulo `scanner.rs`:** detectar SO, arquitectura, `node`, `npm`, `python`/`uv`, `git`, `opencode`, `code`/Copilot y Antigravity.
- [ ] **Módulo `schema_adapter.rs`:** pruebas unitarias de conversión para un servidor MCP `stdio` y uno `remote/http` hacia OpenCode y Antigravity.
- [ ] **Módulo `config_manager.rs`:** lectura segura, creación de backup con timestamp (`*.bak.YYYYMMDD-HHMMSS`) y *merge* sin borrar claves del usuario.
- [ ] **UI de Inicio + Centro MCP:** mostrar estado real detectado y lista de servidores con toggle de sincronización.
- [ ] **Módulo `doctor.rs`:** test básico de conectividad y captura de errores legibles.
- [ ] **CI/CD en GitHub Actions:** workflow para generar `.msi`/`.exe`, `.dmg` y `.AppImage`/`.deb`.

---

## 7. Reglas de Seguridad y Colaboración
1. **Nunca sobrescribir configs sin backup previo.**
2. **No guardar tokens en texto plano** ni subir credenciales al repositorio (usar `.env` local ignorado y llavero del SO en producción).
3. **Descargar instaladores de terceros solo desde URLs oficiales** (no redistribuir binarios ajenos sin permiso).
4. **Propiedad intelectual:** si colaboras en el código, acordar por escrito el esquema de propiedad/cesión de derechos (*IP Assignment*) y participación en el proyecto desde el inicio.
