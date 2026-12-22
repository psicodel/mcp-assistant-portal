# MCP Assistant — Documento Ejecutivo de Proyección y Modelo de Negocio

**Versión:** 1.0 (Fase de Proyección)  
**Fecha:** Diciembre 2026  
**Ubicación del proyecto:** `F:\mcp-assistant`  
**Plataformas objetivo:** Windows (`.msi` / `.exe`), macOS (`.dmg`), Linux (`.AppImage` / `.deb`)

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

## 1. Resumen Ejecutivo

### El Problema
La adopción de asistentes de desarrollo con IA basados en **Model Context Protocol (MCP)** enfrenta una fricción operativa crítica:
1. Los usuarios deben instalar manualmente múltiples herramientas y dependencias (`Node.js`, `uv`/`Python`, `Git`, CLIs y aplicaciones de escritorio).
2. Cada plataforma (**OpenCode**, **GitHub Copilot / VS Code** y **Antigravity**) utiliza rutas de archivo, claves JSON/JSONC y convenciones distintas para configurar exactamente los mismos servidores MCP.
3. No existe un proceso guiado de diagnóstico ni de respaldo seguro: un error de sintaxis o de token rompe la integración sin explicaciones claras.

### La Solución
**MCP Assistant** es una aplicación de escritorio multiplataforma que automatiza de extremo a extremo la **detección del entorno, descarga, instalación, configuración unificada y diagnóstico** de **OpenCode**, **GitHub Copilot** y **Antigravity** junto con sus respectivos servidores MCP.

### Propuesta de Valor
* **Para desarrolladores y agencias:** pasa de horas de configuración manual y depuración de JSON a un flujo guiado de pocos clics con respaldo automático.
* **Para equipos:** estandariza entornos y perfiles MCP entre Windows, macOS y Linux sin depender de soporte técnico individual.

---

## 2. Estudio de Antecedentes y Análisis de Mercado

Existen herramientas de gestión MCP en el mercado, pero la mayoría se concentran en **Claude Desktop, Cursor o Windsurf** y no resuelven el ciclo completo (instalación + traducción de esquemas + diagnóstico) para **OpenCode + GitHub Copilot + Antigravity**:

| Producto / Proyecto | Enfoque Principal | Plataformas | Brecha frente a MCP Assistant |
| :--- | :--- | :--- | :--- |
| **McpMux** | Gateway y gestor open-source de MCPs con credenciales cifradas | Windows (`.exe`), macOS, Linux (`.AppImage`/`.deb`/`.rpm`) | Orientado a Cursor/Claude/VS Code; no instala las herramientas base ni integra Antigravity |
| **MCP Manager** | Escanea y sincroniza archivos JSON de MCP entre IDEs | Windows (Microsoft Store) / multiplataforma | Solo sincroniza configs; no descarga binarios ni adapta `opencode.jsonc` vs `serverUrl` |
| **MCP Playground Desktop** | Banco de pruebas e inspector JSON-RPC para servidores `stdio`/HTTP | Windows / multiplataforma | Es una herramienta de depuración técnica, no un asistente de onboarding |
| **vinkius-labs/mcp-desktop** | Catálogo Tauri + Vue para descubrir e instalar MCPs | Multiplataforma | No gestiona perfiles unificados para OpenCode + Copilot + Antigravity |
| **OpenCode-Config-Manager / Bridges** | Utilidades comunitarias puntuales | CLI / scripts | Sin instalador comercial, sin interfaz guiada ni diagnóstico visual |

### Ventaja Competitiva Diferencial
Un único asistente que:
1. **Instala y actualiza** las tres herramientas base y sus prerequisitos.
2. **Traduce automáticamente** cada servidor MCP al esquema exacto de cada cliente:
   * **OpenCode:** clave `mcp` en `~/.config/opencode/opencode.jsonc` (o raíz del proyecto).
   * **Antigravity:** clave `mcpServers` con `serverUrl` en `~/.gemini/antigravity/mcp_config.json` (`%USERPROFILE%\.gemini\antigravity\mcp_config.json` en Windows).
   * **GitHub Copilot / VS Code:** configuración MCP correspondiente en el espacio de usuario o workspace.
3. **Protege el entorno existente:** backups automáticos previos, *merge* no destructivo y almacenamiento seguro de tokens en el llavero del sistema operativo.

---

## 3. Arquitectura Técnica y Stack Recomendado

### Stack Principal: **Tauri 2 + React + TypeScript + Rust**
* **Por qué Tauri 2 sobre Electron:** instaladores livianos (~5–15 MB frente a 100+ MB), menor consumo de RAM, acceso nativo seguro al sistema de archivos y shell, y empaquetado nativo para Windows, macOS y Linux.
* **Frontend:** React + TypeScript (interfaz moderna, modular y rápida).
* **Backend nativo:** Rust (ejecución controlada de comandos, manejo seguro de JSON/JSONC, verificación de checksums e integración con el llavero del SO).
* **Plugins clave de Tauri 2:**
  * `tauri-plugin-shell` — detección y ejecución de CLIs e instaladores.
  * `tauri-plugin-fs` — lectura, respaldo y *merge* de archivos de configuración.
  * `tauri-plugin-os` — detección de SO y arquitectura.
  * `tauri-plugin-updater` — auto-actualizaciones desde GitHub Releases o servidor propio.

### Gestión de Espacio en Disco (Entorno de Desarrollo)
* Disco `C:` tiene espacio limitado (~15 GB libres).
* Todo el repositorio, documentación y compilaciones se ubican en **`F:\mcp-assistant`** (~289 GB libres).
* En la fase de desarrollo/compilación se recomienda redirigir `CARGO_HOME`, `RUSTUP_HOME` y la caché de `npm` a `F:\`.

---

## 4. Flujo de Datos y Pipeline de Ejecución

```mermaid
flowchart LR
    A["1. Escáner SO\n(Node, uv, Git, CLIs)"] --> B["2. Instalador\n(OpenCode, Copilot, Antigravity)"]
    B --> C["3. Registro Unificado\n(Catálogo + Tokens en Keychain)"]
    C --> D["4. Traductor de Esquemas\n(opencode.jsonc / mcp_config.json / VS Code)"]
    D --> E["5. Backup + Merge Seguro\n(Sin sobrescribir claves)"]
    E --> F["6. Panel Doctor\n(Test de conexión y Reparación)"]
```

1. **Escáner del sistema:** detecta SO, arquitectura, `node`/`npx`, `python`/`uv`, `git` y estado de instalación/versión de las 3 herramientas.
2. **Instalador guiado:** descarga o ejecuta los instaladores oficiales con verificación de integridad y registro de logs en tiempo real.
3. **Registro unificado:** el usuario selecciona servidores MCP de un catálogo y guarda tokens/API keys de forma cifrada (Windows Credential Manager / macOS Keychain / Linux libsecret).
4. **Traductor de esquemas:** convierte la definición neutral de cada servidor al formato específico de OpenCode, Copilot y Antigravity.
5. **Backup y *merge* seguro:** crea una copia de seguridad fechada antes de modificar cualquier archivo y fusiona únicamente las entradas gestionadas.
6. **Panel Doctor:** comprueba que cada CLI responda y que cada servidor MCP se conecte correctamente; muestra errores legibles y ofrece botón de reparación o rollback.

---

## 5. Diseño Conceptual de la Interfaz (4 Pantallas)

1. **Inicio / Diagnóstico del equipo**
   * Tarjetas de estado para *Entorno base*, *OpenCode*, *GitHub Copilot* y *Antigravity* (`Instalado` / `Desactualizado` / `Falta`).
   * Acción principal única: **"Preparar todo"**.
2. **Asistente de instalación (Wizard)**
   * Progreso paso a paso por herramienta.
   * Consola colapsable de logs en tiempo real.
   * Opción para omitir componentes ya instalados.
3. **Centro de Servidores MCP**
   * Catálogo visual con interruptores (*toggle*) para activar/desactivar servidores.
   * Matriz de sincronización por herramienta (OpenCode / Copilot / Antigravity).
   * Formulario seguro de credenciales vinculado al llavero del SO.
4. **Doctor & Respaldos**
   * Semáforo de salud por servidor MCP.
   * Diagnóstico claro del error + botón **"Reparar"**.
   * Historial de backups con restauración en un clic.

---

## 6. Modelo de Negocio y Comercialización

### Estrategia de Monetización (Freemium + Pro + Teams)
| Plan | Público Objetivo | Incluye |
| :--- | :--- | :--- |
| **Community (Gratis)** | Desarrolladores individuales | Detección del entorno, instalación base y 1 perfil de servidores MCP |
| **Pro (Pago único o suscripción baja)** | Power users y freelancers | Perfiles ilimitados, sincronización en 1 clic entre las 3 herramientas, backups/rollback y packs MCP por rol (Web, Video, Automatización) |
| **Teams / Agencias** | Equipos de desarrollo y consultoras | Perfiles compartibles, configuración estandarizada para onboarding e instaladores preconfigurados |

### Requisitos para Comercialización
* **Firma de código:** certificado de firma en Windows (EV/OV) y Apple Developer ID (notarización) en macOS para evitar alertas de seguridad del sistema operativo.
* **Facturación y licencias:** proveedor Merchant of Record (ej. Lemon Squeezy, Paddle o Polar.sh) para gestión global de impuestos y validación de claves de licencia.
* **Distribución:** releases firmados con `tauri-plugin-updater` para actualizaciones automáticas y landing page orientada a conversión.

---

## 7. Aspectos Legales, Propiedad Intelectual y Cumplimiento

Para proteger el proyecto y presentarlo con solidez ante inversionistas, se contemplan cinco frentes legales:

### 7.1 Registro de Nombre y Marca
* **Búsqueda de anterioridad:** antes de fijar el nombre comercial definitivo, realizar búsqueda de marcas registradas (USPTO en EE. UU., EUIPO en Europa y oficina local), dominios web (`.com` / `.app`) y usuarios en redes/GitHub.
* **Clasificación de Niza:** registrar la marca en **Clase 9** (software descargable / instaladores) y **Clase 42** (servicios de software y herramientas de desarrollo).
* **Uso de marcas de terceros:** **no** incluir *"OpenCode"*, *"GitHub Copilot"* ni *"Antigravity"* dentro del nombre principal de la marca comercial. Incluir un descargo claro (*disclaimer*) indicando que MCP Assistant es una herramienta independiente y no está afiliada ni patrocinada por dichos proveedores.

### 7.2 Derechos de Autor (Copyright) y Licencias Open Source
* **Código y activos propios:** registrar o documentar la titularidad del código fuente, interfaz, logotipo, textos y arquitectura desde el primer commit (y, si participan colaboradores, firmar acuerdos de cesión de derechos / *IP Assignment*).
* **Auditoría de dependencias:** mantener un inventario de licencias de terceros (ej. MIT, Apache 2.0 en Tauri/React/Rust) y evitar dependencias con licencias *copyleft* restrictivas (como GPL) si se comercializa como software propietario.

### 7.3 Patentes y Secreto Comercial
* En software utilitario, la protección principal más ágil y económica es el **copyright + secreto comercial** (por ejemplo, lógica de traducción de esquemas, packs curados y validadores internos).
* Evaluar con un abogado de propiedad intelectual si algún mecanismo técnico novedoso de sincronización o resolución de conflictos amerita una **solicitud provisional de patente** antes de hacerlo público.

### 7.4 Cumplimiento con Terceros y Privacidad
* **Distribución de instaladores:** descargar herramientas de terceros directamente desde sus **fuentes oficiales** (en vez de empaquetar o redistribuir binarios ajenos sin permiso explícito).
* **Términos de Uso (EULA) y Política de Privacidad:** definir claramente que los tokens/credenciales se almacenan **localmente** en el llavero cifrado del usuario, y cumplir con **GDPR / CCPA** si se añade telemetría opcional o portal de licencias.

### 7.5 Entidad Legal y Firma de Código
* Constituir la entidad jurídica (por ejemplo LLC o sociedad local) para facturar, contratar el *Merchant of Record* y emitir los certificados de firma digital (**Windows Code Signing** y **Apple Developer ID**).

### 7.6 Consideraciones Específicas para Operar desde Venezuela
Dado que el proyecto se gestiona desde Venezuela, es clave planificar desde el inicio la operación internacional, el cobro y la protección legal:

* **Cobros, pasarelas y *Merchant of Record*:**
  * Plataformas como **Stripe**, **Paddle** o **Lemon Squeezy** suelen restringir cuentas registradas directamente con residencia fiscal/bancaria en Venezuela por políticas internas y cumplimiento internacional (OFAC).
  * **Estrategia habitual y transparente:** constituir una **entidad en el exterior** (ej. LLC en EE. UU. — Delaware, Wyoming o Nuevo México — u otra jurisdicción compatible) con asesoría legal/contable especializada, cuenta bancaria empresarial y **cumplimiento estricto** de sus requisitos de identidad (*KYC/KYB*), o bien complementar con métodos de pago globales accesibles (ej. **criptomonedas/stablecoins** en USDT/USDC o **GitHub Sponsors / licencias manuales B2B** para clientes directos mientras se estructura la entidad).
* **Propiedad intelectual local e internacional:**
  * A nivel local, los derechos de autor y marcas en Venezuela se tramitan ante el **SAPI** (Servicio Autónomo de la Propiedad Intelectual).
  * Para proteger la marca en el mercado global (donde estará la mayoría de los clientes), se recomienda priorizar también el registro internacional (ej. **USPTO** en EE. UU. o **EUIPO** en Europa) una vez validado el nombre comercial.
* **Firma de código y cuentas de desarrollador:**
  * La compra de **Apple Developer Program** y certificados **Windows Code Signing (OV/EV)** exige verificación de identidad y método de pago internacional; planificar la compra a través de la entidad legal o representante autorizado evita bloqueos durante el lanzamiento.
* **Resiliencia técnica y conectividad:**
  * Alojamiento del repositorio, *releases* y auto-actualizador en **GitHub Releases / CDNs globales** (bajo consumo de ancho de banda desde el equipo de desarrollo).
  * Compilación cruzada para Windows, macOS y Linux usando **GitHub Actions** en la nube, evitando depender de hardware local costoso o de tener una Mac física desde el día uno.

---

## 8. Hoja de Ruta (Roadmap)

* **Fase 0 — Proyección y Validación (Actual):** estudio de mercado, documento ejecutivo, arquitectura, flujo de datos y diseño de pantallas.
* **Fase 1 — MVP Interno (Windows):** scaffold Tauri 2 + React + Rust en `F:\mcp-assistant`, escáner de entorno y traductor de esquemas para OpenCode y Antigravity.
* **Fase 2 — Sincronización y Doctor:** integración con Copilot/VS Code, backups automáticos, almacenamiento en llavero del SO y pruebas de salud de MCPs.
* **Fase 3 — Multiplataforma (macOS y Linux):** builds `.dmg`, `.AppImage` y `.deb`, firma de código y auto-updater.
* **Fase 4 — Lanzamiento Comercial:** licenciamiento, planes Pro/Teams, packs MCP curados y landing page.
