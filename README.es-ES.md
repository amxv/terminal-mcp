

# terminal-mcp (tmcp)

## Un cliente MCP de terminal minimalista y sin dependencias, diseñado para agentes de codificación.

Este proyecto permite a los agentes de codificación sin soporte nativo para MCP (como OpenAI's Codex) llamar a herramientas MCP usando comandos de terminal simples.

Compatible con servidores MCP tanto locales (vía stdio) como remotos (vía HTTP streamable).

## Características

- 🚀 **Cero Dependencias**: Ejecutable independiente que no requiere Node.js, Python ni ningún otro entorno de ejecución instalado
- 🌐 **Multiplataforma**: Funciona en Linux (x64 y ARM64) y macOS (Intel y Apple Silicon)
- ⚡ **Inicio Rápido**: Se lanza en menos de 100 ms
- 🔧 **Soporte para configuración mcp.json**: Compatible con archivos de configuración comunes de clientes MCP populares (Cursor, Claude Code, etc.)
- 🔐 **Autenticación**: Soporte para encabezados personalizados y variables de entorno
- 🎯 **Llamadas Directas a Herramientas**: Conéctate a cualquier servidor MCP sin configuración
- 📦 **Binario Seguro para Agentes**: Cero riesgo de cambios en la configuración o eludir controles de seguridad, ya que tu agente recibe literalmente un binario diferente que solo permite listar y llamar herramientas preconfiguradas.
- 🛡️ **Optimizado para Codex**: Formatea automáticamente toda la salida para garantizar que ninguna línea exceda los 1550 bytes, evitando cierres inesperados en los entornos OpenAI Codex Cloud Shell que tienen un límite de 1600 bytes por línea. Las respuestas JSON se dividen inteligentemente en los límites de las palabras mientras se preserva la validez de la estructura.

---

## Inicio Rápido para Desarrolladores

### Paso 1: Instalar la versión completa para desarrolladores

Ejecuta el script de autoinstalación para instalar la versión de desarrollador de `tmcp` para tu sistema operativo (Mac/Linux), lo que te dará control total:

```bash
curl -fsSL https://raw.githubusercontent.com/zueai/terminal-mcp/main/install.sh | bash
```

Tu agente utilizará un script de instalación diferente para instalar el binario seguro para agentes, que solo permite operaciones seguras. Consulta [Step 6](#step-6-install-the-agent-version-of-the-terminal-mcp-cli) a continuación.

Para instrucciones detalladas de instalación manual, consulta: [Manual Installation Guide](docs/MANUAL_INSTALLATION.md)

### Paso 2: Crear el archivo JSON de configuración MCP (Opcional)

Si ya tienes un archivo `./.cursor/mcp.json` o `./mcp.json`, puedes saltarte este paso.

Crea un archivo de configuración MCP en `./terminal-mcp/servers.json` con tus servidores MCP en el siguiente formato:
```json
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp"
    },
    "ref": {
      "url": "http://api.ref.tools/mcp",
      "headers": {
        "x-ref-api-key": "your-api-key"
      }
    }
  }
}
```

**Opciones compatibles**

- **`url` o `serverUrl`**: El punto de conexión del servidor MCP
- **`headers`**: Encabezados HTTP personalizados para enviar con las solicitudes
- **`env`**: Variables de entorno para establecer antes de conectarse (OAuth no está soportado actualmente)

### Paso 3: Inicializar y descubrir herramientas

Ejecuta este comando para analizar tu configuración MCP y descubrir todas las herramientas de cada servidor en tu configuración:
```bash
tmcp init
```

Esto creará el archivo `terminal-mcp/tools.json` con la siguiente estructura:
```json
{
  "mcpTools": {
    "context7__resolve-library-id": {
      "enabled": true,
      "example_terminal_command": "tmcp call context7__resolve-library-id '<json-string-args>'",
      "description": "Finds the Context7 library ID for a package",
      "parameters": { ... }
    }
  }
}
```

### Paso 4: Deshabilitar herramientas (Opcional)

Edita el archivo generado `./terminal-mcp/tools.json` y establece `enabled: false` para cualquier herramienta que no quieras que tu agente utilice.

### Paso 5: Modificar el archivo de instrucciones de tu agente

Por ejemplo, el agente SWE de OpenAI's Codex Cloud utiliza `AGENTS.md` para entender cómo trabajar con tu base de código. Aquí tienes un ejemplo de prompt que puedes agregar:

````markdown
## Uso de herramientas MCP

Tienes acceso a herramientas MCP (Model Context Protocol) a través de la CLI `tmcp`. Estas herramientas te permiten:

- Buscar documentación y repositorios de código
- Acceder a diversas APIs y servicios
- Realizar tareas especializadas

### Cómo usar las herramientas MCP

1. **Listar herramientas disponibles**: Ejecuta `tmcp list` para ver todas las herramientas disponibles con sus descripciones y parámetros
2. **Llamar a una herramienta**: Usa `tmcp call <nombre-herramienta> '<parámetros-json>'`

### Herramientas disponibles

<describe aquí las herramientas para ayudar a tu agente a entender qué pueden hacer y cuándo usarlas>

### Ejemplo de uso

```bash
# Listar todas las herramientas disponibles
tmcp list

# Buscar documentación (ejemplo con la herramienta ref)
tmcp call ref__search_documentation '{"query": "React useState hook examples"}'

# Resolver un ID de biblioteca (ejemplo con la herramienta context7)
tmcp call context7__resolve_library_id '{"libraryName": "express"}'
```

### Notas importantes

- Los nombres de las herramientas usan el formato `servidor__nombre-herramienta` (doble guion bajo)
- Los parámetros deben ser cadenas JSON válidas
- Usa comillas simples alrededor de la cadena de parámetros JSON
- Consulta la salida de `tmcp list` para obtener los nombres y tipos exactos de los parámetros de cada herramienta.
````

### Paso 6: Instalar la versión para agentes de la CLI terminal-mcp

Agrega este comando de instalación al script de configuración de tu agente, que se ejecutará antes de cada tarea:

```bash
# Agrega esta línea a tu script de configuración (versión segura para agentes)
curl -fsSL https://raw.githubusercontent.com/zueai/terminal-mcp/main/install-agent.sh | bash
```

En Codex, puedes agregar esto en la sección `Setup Script` al configurar tu entorno.

---

### ¿Qué diferencia al binario de agente?

La versión para agente es un binario separado y centrado en la seguridad que:

**✅ Permite solo operaciones seguras:**
- `tmcp list` - Ver herramientas configuradas y habilitadas
- `tmcp call <alias-herramienta> <parámetros>` - Ejecutar herramientas específicas

**🚫 Bloquea operaciones de desarrollo:**
- `tmcp init` - No puede modificar configuraciones de herramientas
- `tmcp direct` - No puede omitir servidores preconfigurados
- `tmcp upgrade` - No puede actualizarse a sí mismo (restricción de seguridad)
- `--configpath` - No puede cambiar a archivos de configuración diferentes

**🔒 Beneficios de seguridad:**
- Los agentes solo pueden usar herramientas que hayas habilitado explícitamente
- No hay forma de descubrir o acceder a servidores no autorizados
- No pueden modificar qué herramientas están disponibles
- Huella binaria más pequeña con solo las funciones esenciales

Esto garantiza que los agentes de IA se mantengan dentro de los límites que estableces como desarrollador, mientras aún tienen acceso completo a las herramientas que necesitan para ser productivos.

---

## Uso

### Opciones de línea de comandos

La CLI admite varias opciones que se pueden usar con cualquier comando:

- **`-h, --help`**: Mostrar información de ayuda y ejemplos de uso
- **`-v, --version`**: Mostrar información de la versión
- **`--debug`**: Habilitar registro de depuración detallado
- **`--configpath <ruta>`**: Especificar una ruta personalizada para el archivo de configuración MCP

Ejemplos:
```bash
# Mostrar ayuda
tmcp --help
tmcp -h

# Mostrar versión
tmcp --version
tmcp -v

# Usar archivo de configuración personalizado
tmcp --configpath ./custom/mcp.json init
tmcp --configpath /path/to/config.json list

# Habilitar modo de depuración
tmcp --debug call tool-alias '{"param": "value"}'
```

---

## Comandos

### `init` - Inicializar configuración

Descubre herramientas desde tus servidores MCP configurados y genera tools.json con todas las herramientas disponibles.

```bash
# Usar configuración desde .cursor/mcp.json o mcp.json
tmcp init

# Usar archivo de configuración personalizado
tmcp --configpath /path/to/config.json init
```

### `upgrade` - Actualizar a la última versión

Verifica y descarga la última versión de tmcp desde los lanzamientos de GitHub.

```bash
# Verificar actualizaciones y actualizar si está disponible
tmcp upgrade


```

**Nota:** El comando de actualización solo está disponible en la versión completa para desarrolladores, no en la versión para agente por razones de seguridad.

### `list` - Mostrar herramientas disponibles

Muestra todas las herramientas habilitadas con sus esquemas y ejemplos de uso. Las herramientas deshabilitadas se filtran automáticamente.

```bash
# Listar todas las herramientas habilitadas de los servidores configurados
tmcp list

# Listar con configuración personalizada
tmcp --configpath ./config/mcp.json list
```

### `call` - Ejecutar herramientas

Llama a herramientas usando sus alias generados (formato: `servidor__nombre-herramienta`). Solo se pueden llamar herramientas habilitadas.

```bash
# Llamar a una herramienta con parámetros JSON
tmcp call context7__resolve-library-id '{"libraryName": "react"}'

# Llamar con salida de depuración
tmcp --debug call ref__search_documentation '{"query": "React hooks"}'
```

### `direct` - Comunicación directa con el servidor

Comunícate con servidores MCP directamente sin archivos de configuración.

```bash
# Listar herramientas de cualquier servidor
tmcp direct https://mcp.context7.com/mcp list

# Llamar a herramientas directamente usando nombres originales
tmcp direct https://mcp.context7.com/mcp call resolve-library-id '{"libraryName": "react"}'
```

Para ejemplos detallados y uso avanzado, consulta: [Direct Communication Guide](docs/DIRECT_COMMUNICATION.md)

---

## Documentación

- 📖 [Development Guide](docs/DEVELOPMENT.md) - Configuración, comandos de desarrollo y directrices de contribución
- 🔧 [Manual Installation](docs/MANUAL_INSTALLATION.md) - Instrucciones detalladas de instalación para todas las plataformas
- 🌐 [Direct Communication](docs/DIRECT_COMMUNICATION.md) - Uso de servidores MCP sin archivos de configuración

---

## Licencia

Apache 2.0
