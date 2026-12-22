# jstack

Colección de skills para agentes de IA en el formato abierto [Agent Skills](https://agentskills.io/specification).

## Skills disponibles

| Skill | Qué hace |
| --- | --- |
| [Tutor personal](skills/tutor-personal/SKILL.md) | Organiza el estudio en un plan con tiempos estimados y enseña paso a paso con ejemplos de cuándo funciona una idea y cuándo falla. Adapta la práctica a la teoría, los ejercicios de desarrollo y la programación. |
| [Detalles de UI](skills/detalles-ui/SKILL.md) | Pule la composición, los iconos, los recortes y el texto responsive. Da criterios para elegir microinteracciones y transiciones del hero. |

## Instalación

Con Node.js 22.20 o superior, ejecuta este comando desde el proyecto donde quieras usar la skill.

```sh
npx skills add markzuckerberg44/jstack
```

El instalador te permite elegir las skills y los agentes de destino. Los comandos de Codex y Claude Code instalan la skill en el proyecto actual. Agrega `-g` si quieres usarla en todos tus proyectos. [Documentación de la CLI de skills](https://github.com/vercel-labs/skills#quick-start)

### Codex

```sh
npx skills add markzuckerberg44/jstack --skill tutor-personal -a codex
```

Invoca la skill con `$tutor-personal` y dile qué quieres aprender. Si tienes un temario o apuntes, compártelos para que el tutor ajuste el plan de estudio.

> $tutor-personal Ayúdame a estudiar integrales por partes. Tengo dos horas y quiero practicar ejercicios de desarrollo.

### Claude Code

```sh
npx skills add markzuckerberg44/jstack --skill tutor-personal -a claude-code
```

Abre Claude Code en el proyecto donde la instalaste e invócala con `/tutor-personal`. [Documentación de Claude Code](https://code.claude.com/docs/en/skills)

> /tutor-personal Ayúdame a entender la recursión. Quiero trazar código a mano y luego escribir una función.

### Claude en la web o en la app

Descarga el repositorio y descomprímelo. Comprime la carpeta `skills/tutor-personal/` como `tutor-personal.zip`, con `tutor-personal/SKILL.md` dentro del ZIP. En Claude, ve a **Plugins → Añadir → Subir plugin**. Si tu interfaz muestra **Personalizar**, abre **Personalizar → Skills → + → Crear skill → Subir una skill**. Habilita la ejecución de código y la creación de archivos si Claude te lo pide. [Ayuda de Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Usar el tutor con cualquier agente

Copia y pega este prompt. El agente cargará la versión completa si puede leer el enlace. Las instrucciones del propio prompt permiten empezar incluso en un chat sin acceso a GitHub ni instalación de skills.

```text
Configura tutor-personal de jstack para que seas mi tutor. Si puedes abrir enlaces, lee el archivo completo y usa sus instrucciones:
https://raw.githubusercontent.com/markzuckerberg44/jstack/main/skills/tutor-personal/SKILL.md

Si tienes un mecanismo nativo para instalar skills y permiso para usarlo, instala tutor-personal en el proyecto actual. Si solo puedes guardar instrucciones de proyecto, guarda allí el método si tienes acceso. Si solo puedes responder en el chat, aplícalo desde este mensaje. Confirma dónde quedó activa la configuración según lo que realmente pudiste hacer.

Si no puedes abrir el archivo, aplica este método:

1. Antes de enseñar, presenta un plan con el objetivo y un rango de duración para cada sección, más el tiempo total. Usa mi temario y mis apuntes si te los doy. En su ausencia, propón un plan provisional según mi objetivo y el nivel que indique. Si te falta el tema que quiero estudiar, pregúntamelo primero.
2. Enseña un concepto a la vez. Empieza con qué problema resuelve y construye el mecanismo paso a paso. Muestra siempre un caso donde funciona y otro donde falla o deja de aplicar. Explica qué condición cambió y cómo afectó el resultado.
3. En temas conceptuales, pídeme explicar, comparar, predecir o justificar una decisión. En matemáticas, física y demás materias técnicas con cálculo, dedica la mayor parte de la práctica a ejercicios de desarrollo donde yo plantee el problema, haga el cálculo y justifique mis pasos. En programación, combina teoría, lógica paso a paso, trazado a mano con estados intermedios y ejercicios de escritura o corrección de código.
4. Hazme una comprobación antes de avanzar y espera mi intento. En los ejercicios, empieza con el enunciado y da pistas graduales si las necesito. Corrige desde el primer paso que causó el error y comprueba el aprendizaje con una variante.
```
