# Publicable

**Contenido listo para publicar.** `publicable-content-studio` es una skill para agentes de IA que planea, escribe y produce contenido para redes de cualquier marca: publicaciones, carruseles, reels, historias, explicativos, anuncios y guiones de voz en off.

- Sigue tu guía de marca (`DESIGN.md` o la que tengas) y, si no hay, la crea con cinco preguntas.
- Decide voz, pilar, gancho y extensión antes de diseñar.
- Arma las láminas en HTML al tamaño exacto de cada red, las revisa y las entrega como PNG.
- Escribe el texto de la publicación con la extensión de cada plataforma, listo para pegar.
- Para reels: guion con tiempos, storyboard, voz, subtítulos y mezcla con niveles de referencia.
- Verifica cada dato reciente y marca como «no confirmado» lo que no pudo comprobar.
- Pide aprobación con costo antes de cada generación de pago y nunca publica por ti.

Sigue el formato abierto de skills (una carpeta con `SKILL.md`), así que funciona con Kaná, Claude Code, Codex, Gemini CLI, Grok CLI, Hermes, Cursor, OpenCode y cualquier agente que lea ese formato. Es de la misma familia que [Citable](https://github.com/Sintergica-AI/citable-seo-geo-aeo).

## Instalación

### Para todos tus agentes (recomendado)
```bash
git clone https://github.com/Sintergica-AI/publicable-content-studio.git /tmp/publicable-content-studio && /tmp/publicable-content-studio/install.sh
```

El instalador deja la skill en `~/.agents/skills/publicable-content-studio` y crea un enlace en la carpeta de cada agente que tengas instalado:

| Agente | Dónde la encuentra |
|---|---|
| Kaná (Lattice) | En su carpeta de skills y en la de cada perfil (enlace) |
| Codex | `~/.agents/skills/` |
| Grok CLI | `~/.agents/skills/` (también lee `~/.claude/skills/`) |
| Claude Code | `~/.claude/skills/` (enlace) |
| Gemini CLI | `~/.gemini/skills/` (enlace) |
| Hermes | `~/.hermes/skills/` (enlace) |
| Cursor | `~/.cursor/skills/` (enlace) |
| OpenCode | `~/.config/opencode/skills/` (enlace) |

Opciones:
- `--project [carpeta]`: instala en un proyecto (`.agents/skills/` más enlaces en `.claude/`, `.gemini/` y `.cursor/` si existen) para versionarla con el repo.
- `--all`: crea los enlaces aunque el agente todavía no esté instalado.

En Windows, ejecútalo desde Git Bash o WSL, o copia la carpeta a mano en la ruta de tu agente.

### Con el gestor `skills`
```bash
npx skills add Sintergica-AI/publicable-content-studio
```

### Claude.ai o Claude Desktop
Descarga el repositorio como ZIP (Code → Download ZIP) y súbelo en Ajustes → Capacidades → Skills.

### Agentes sin soporte de skills
Agrega este bloque al archivo de instrucciones que lea tu agente (`AGENTS.md`, `GEMINI.md`, `.cursorrules`, prompt de sistema), con la ruta de tu instalación:

```markdown
## Contenido para redes
Cuando la tarea sea crear publicaciones, carruseles, reels, historias o guiones
de voz en off, lee ~/.agents/skills/publicable-content-studio/SKILL.md y sigue su proceso.
```

## Qué necesita

- **Para láminas:** un navegador o herramienta que renderice HTML y exporte PNG (en Kaná viene incluido; en otros agentes, por ejemplo Playwright).
- **Para imágenes, video, voz y música (opcional):** las herramientas de generación de tu agente o un plugin (en Kaná, las de Lattice; en otros, Higgsfield, ElevenLabs, Magnific u otro).
- **Para verificar datos:** búsqueda web. Sin ella, la skill marca los datos como «no confirmado».

## Uso

Pídelo con tus palabras: «hazme un carrusel de 7 láminas sobre…», «guion de reel de 30 segundos para…», «plan de contenido de un mes para…». O invócala por su nombre (`/publicable-content-studio` en los agentes con comandos de barra).

## Actualizar
```bash
git -C ~/.agents/skills/publicable-content-studio pull
```

## Licencia y autoría
Creada por [Sintérgica AI](https://www.sintergica.ai). Se distribuye con la [Licencia Apache 2.0](LICENSE): puedes usarla, modificarla y compartirla gratis, también con fines comerciales, siempre que:

- conserves el archivo [`NOTICE`](NOTICE) y los avisos de autoría en cada copia o versión modificada,
- indiques en los archivos que cambiaste que fueron modificados,
- no uses el nombre ni los logotipos de Sintérgica AI, Kaná o Lattice para presentar tu versión como oficial o respaldada por nosotros.

Si la mencionas o la publicas, agradecemos el crédito: «Publicable, de Sintérgica AI».
