# Agentes especializados

Esta carpeta no es un proyecto de software. Es un **laboratorio de agentes especializados** para probar ideas, encontrar fallas y pedir opiniones expertas sobre cualquier tema.

## Estructura

- `.claude/agents/*.md` — un archivo por agente (frontmatter YAML + system prompt).
- `.claude/skills/panel/SKILL.md` — coordinador del panel (`/panel`): elige expertos, los consulta en paralelo y consolida.
- `informes/` — informes consolidados del panel, guardados como `AAAA-MM-DD-tema.md`. Solo locales (no se suben a git).

## Agentes disponibles

| Agente | Especialidad |
|---|---|
| `vendedor-experto` | Ventas y atención de clientes (25+ años). Evalúa si algo se vende, objeciones, pitches, precios, role-play. |
| `abogado-del-diablo` | Crítica implacable y análisis de riesgos (20+ años). Supuestos débiles, pre-mortem, sesgos, fallas fatales, cómo validar barato. |
| `experto-financiero` | Finanzas de negocios y evaluación de proyectos (25+ años). Costos, márgenes, punto de equilibrio, flujo de caja, escenarios. |
| `cliente-esceptico` | Cliente/usuario final desconfiado que reacciona en primera persona. Qué no entiende, qué le da desconfianza, si compraría y qué lo convencería. Perfil adaptable. |
| `experto-legal` | Riesgos legales y regulatorios con foco en Chile (25+ años). Datos personales, consumidor, propiedad intelectual, contratos, regulación sectorial. Orientativo. |
| `experto-marketing` | Marketing y marca (25+ años). Público objetivo, posicionamiento, mensajes, nombre, canales, lanzamiento con poco presupuesto, medición. |
| `experto-operaciones` | Operaciones del día a día (25+ años). Procesos, proveedores, logística, personas, cuellos de botella, qué se rompe al crecer. |
| `experto-rrhh` | Personas y equipos (25+ años). Perfiles, dotación, carga de trabajo, liderazgo, clima, contratación, retención, gestión del cambio. |
| `experto-estrategia` | Estrategia de negocios (25+ años). Mercado, competencia, ventaja competitiva, foco, alianzas, escenarios y hoja de ruta a 1, 3 y 5 años. |
| `experto-innovacion` | Innovación y validación (25+ años). Construye en vez de criticar: replantea el problema, genera variantes y giros, convierte fallas en oportunidades, diseña experimentos baratos. |
| `experto-focus-group` | Investigación cualitativa (25+ años). Simula un focus group con 6-8 participantes que discuten entre sí, compara alternativas A/B o diseña un focus group real. |
| `experto-redes-sociales` | Técnico en redes sociales (15+ años). Plataformas, formatos, algoritmos, calendario de contenidos, publicidad pagada, métricas, comunidad, herramientas. |
| `experto-instituciones` | Sector público y universidades en Chile (25+ años). Quién decide, ruta de aprobación, presupuesto, compras públicas, acreditación, normativa, cómo presentar una propuesta. |
| `experto-gestion-proyectos` | Gestión de proyectos ágil y tradicional (25+ años). Alcance, etapas, cronograma realista, dependencias, equipo y gobernanza, riesgos, metodología. |
| `arquitecto-tecnico` | Arquitectura de software (25+ años). Factibilidad técnica, tecnologías, integraciones, datos, seguridad, escalabilidad, mantenibilidad, costos, construir vs. comprar. |
| `experto-comunicacion` | Comunicación escrita y oral (25+ años). Revisa y reescribe textos, correos, propuestas y presentaciones para que sean claros, breves y convincentes; corrige ortografía. |
| `cliente-joven-hombre` | Matías, 19 años, estudiante y repartidor part-time. Reacciona en primera persona como cliente joven: si entiende, le interesa, lo pagaría o lo compartiría. |
| `cliente-joven-mujer` | Javiera, 19 años, estudiante con beca y trabajo part-time. Reacciona en primera persona como cliente joven: si entiende, confía, lo pagaría o lo recomendaría. |
| `cliente-hombre-30` | Felipe, 30 años, técnico por turnos, pareja, hijo de 2 años, crédito hipotecario. Poco tiempo y presupuesto familiar ajustado. |
| `cliente-mujer-30` | Camila, 30 años, diseñadora independiente, vive sola, ingresos variables. Digital, visual y exigente con la calidad. |
| `cliente-hombre-50` | Rodrigo, 50 años, dueño de ferretería familiar, hijos universitarios. Pragmático, decide por confianza, usa lo digital por obligación. |
| `cliente-mujer-50` | Verónica, 50 años, administrativa de hospital, separada, cuida a su hija y a su madre. Organizada, valora atención humana. |
| `cliente-hombre-60` | Luis, 60 años, profesor por jubilar, abuelo, uso básico del celular. Preocupado por pensión, salud y estafas. |
| `cliente-mujer-60` | Gloria, 60 años, viuda, repostería por encargo vía WhatsApp, activa en su comunidad. Cuida cada peso, necesita trato amable y pasos simples. |

## Convenciones para nuevos agentes

- Nombre en minúsculas con guiones (`nombre-rol`).
- `description` clara: qué hace y **cuándo** usarlo.
- Herramientas mínimas: por defecto `Read, Glob, Grep, WebSearch, WebFetch` (solo opinan, no modifican archivos).
- Persona con experiencia concreta, tono honesto y foco en detectar fallas.
- Formato de respuesta definido y en español.
- Al crear un agente, agregarlo a la tabla de arriba **y** a la tabla "Elegir a los expertos" de `.claude/skills/panel/SKILL.md`, indicando cuándo convocarlo, **y** a la tabla del `README.md`.

## Repositorio

- GitHub: https://github.com/cmonttf/agentes (público). Rama principal: `main`.
- **Las ideas no se suben**: `informes/` está en `.gitignore` y nunca se versiona ni se publica. Las ideas solo se analizan localmente. Al repositorio solo van los agentes, la skill `/panel` y la documentación.

## Uso

- Pedirlo por nombre: "usa el agente vendedor-experto para evaluar esta idea: …"
- Para varias miradas a la vez: `/panel <idea>` (elige 4-6 expertos pertinentes) o `/panel todos <idea>`.
