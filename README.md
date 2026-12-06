# Agentes

Laboratorio de agentes especializados para [Claude Code](https://claude.com/claude-code): un panel de expertos virtuales para probar ideas, encontrar fallas y pedir opiniones antes de decidir.

## Uso

1. Clona el repositorio y abre Claude Code en la carpeta:

   ```bash
   git clone https://github.com/cmonttf/agentes.git
   ```

2. Pide un experto por nombre:

   > usa el agente abogado-del-diablo para evaluar esta idea: …

3. O consulta al panel completo con el coordinador:

   > /panel <idea>
   > /panel todos <idea>

   `/panel` elige a los expertos pertinentes, los consulta en paralelo y entrega un informe consolidado que guarda en `informes/`.

## Agentes

| Agente | Persona | Pregunta que responde |
|---|---|---|
| `vendedor-experto` | Raúl | ¿Alguien lo va a comprar? |
| `abogado-del-diablo` | Elena | ¿Por qué va a fallar? |
| `experto-financiero` | Andrés | ¿Los números dan? |
| `cliente-esceptico` | Patricia | ¿Yo lo compraría? |
| `experto-legal` | Carmen | ¿Es legal y qué tengo que cumplir? |
| `experto-marketing` | Diego | ¿Cómo lo doy a conocer? |
| `experto-operaciones` | Jorge | ¿Cómo lo hago funcionar en el día a día? |
| `experto-rrhh` | Mónica | ¿Tengo el equipo y lo va a aguantar? |
| `experto-estrategia` | Ricardo | ¿Hacia dónde lo llevo y por qué ganaría? |
| `experto-innovacion` | Valentina | ¿Cómo la mejoro y la pruebo rápido? |
| `experto-focus-group` | Claudia | ¿Qué opinan distintos tipos de personas? |
| `experto-redes-sociales` | Tomás | ¿Cómo lo muevo en redes sociales? |
| `experto-instituciones` | Hernán | ¿Cómo logro que la institución lo apruebe? |
| `experto-gestion-proyectos` | Francisca | ¿Cómo lo ejecuto y en cuánto tiempo? |
| `arquitecto-tecnico` | Sebastián | ¿Es técnicamente factible y qué se puede romper? |
| `experto-comunicacion` | Isabel | ¿Se entiende y convence lo que escribí? |
| `cliente-joven-hombre` | Matías (19) | ¿A un joven le interesa, lo pagaría y lo compartiría? |
| `cliente-joven-mujer` | Javiera (19) | ¿A una joven le interesa, confía y lo recomendaría? |

## Estructura

```
.claude/
  agents/        # un archivo .md por agente (frontmatter + system prompt)
  skills/panel/  # coordinador del panel (/panel)
informes/        # informes consolidados del panel
CLAUDE.md        # instrucciones y convenciones del laboratorio
```

## Agregar un agente

Ver las convenciones en [CLAUDE.md](CLAUDE.md). Cada agente nuevo debe agregarse a la tabla de `CLAUDE.md`, a la de `.claude/skills/panel/SKILL.md` y a la de este README.

> Los agentes entregan opiniones orientativas generadas por IA. No reemplazan la asesoría profesional (legal, financiera, etc.) ni la investigación con personas reales.
