> Machine-translated from [README.md](README.md) into Español — corrections welcome.

# KimiVibe

<div align="center">
  <img src="packages/desktop/build/README-images/KimiVibe_en.png" alt="KimiVibe screenshot" width="auto" />
</div>

<p align="right">
  <a href="https://deepvibe.eu/kimivibe">kimivibe.eu</a>
</p>

KimiVibe es la **build de Kimi** de la familia *Vibe* — una aplicación independiente y local-first construida sobre el motor de código abierto ZCode (Apache-2.0), centrada en un único proveedor: **Kimi (Moonshot AI)**. Comenzó como un fork de ZCode y desde entonces ha crecido hasta convertirse en su propio espacio de trabajo enfocado: un modelo, un espacio de trabajo, un socio — no un agente.

La familia *Vibe* ofrece una aplicación enfocada por proveedor — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) y TwinVibe (Gemini) — cada una con su propia personalidad, directorio de datos, base de datos de sesiones y flujo de trabajo. Las aplicaciones conviven **junto a** ZCode: ZCode para el flujo de trabajo multiproveedor, las aplicaciones Vibe para un modelo, un espacio de trabajo, un socio.

## Aspectos destacados

- **Identidad y datos propios:** personalidad, directorio de datos y base de datos de sesiones separados por cada aplicación Vibe — sin chats, tareas ni credenciales compartidos con aplicaciones hermanas.
- **Muévete sin perder el historial:** vuelve a vincular una carpeta de espacio de trabajo o mueve una sola tarea entre proyectos; las sesiones, tareas, grupos, automatizaciones, estado de archivo y memoria del proyecto se mantienen intactos.
- **Vista de archivo:** archiva tareas y restáuralas desde la vista de Archivo.
- **Compatible con automatizaciones:** las tareas programadas creadas sin un hilo de destino se vinculan a su primer hilo y lo reutilizan.
- **Interfaz pulida:** fuentes Ubuntu, JetBrains Mono, Noto CJK y Noto Color Emoji incluidas; selector de emojis en el compositor (`Shift+Alt+E`); seis idiomas de interfaz.

## Descargas

Los instaladores para macOS, Windows y Linux se publican en [Releases](../../releases). El actualizador integrado comprueba este repositorio.

## Compilación desde el código fuente

Requiere Git, Node.js **24.14.0** y pnpm **10.33.2** (consulta `mise.toml`).

```bash
pnpm bootstrap
# run the KimiVibe flavor in dev
pnpm dev:desktop:kimi
# package (KimiVibe flavor)
ZCODE_KIMI_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Licencia y atribución

Construido sobre ZCode (Apache-2.0); la licencia y el NOTICE se conservan. KimiVibe es un proyecto independiente y no está afiliado a ZCode/Z.ai, Kimi/Moonshot ni a sus respectivos propietarios. Kimi es una marca registrada de su propietario; el logotipo se utiliza con el permiso del operador.
