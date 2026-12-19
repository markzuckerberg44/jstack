# jstack

Colección de skills para agentes de IA en el formato abierto [Agent Skills](https://agentskills.io/specification).

## Skills disponibles

| Skill | Qué hace |
| --- | --- |
| [Tutor personal](skills/tutor-personal/SKILL.md) | Organiza el estudio en un plan con tiempos estimados y enseña paso a paso con ejemplos de cuándo funciona una idea y cuándo falla. Adapta la práctica a la teoría, los ejercicios de desarrollo y la programación. |

## Instalación

Con Node.js 22.20 o superior, ejecuta este comando desde el proyecto donde quieras usar la skill.

```sh
npx skills add markzuckerberg44/jstack
```

El instalador te permite elegir las skills y los agentes de destino. Para instalar solo el tutor en Codex, usa este comando. Agrega `-g` si quieres usarlo en todos tus proyectos. [Documentación de la CLI de skills](https://github.com/vercel-labs/skills#quick-start)

```sh
npx skills add markzuckerberg44/jstack --skill tutor-personal -a codex
```

## Uso en Codex

Invoca la skill con `$tutor-personal` y dile qué quieres aprender. Si tienes un temario o apuntes, compártelos para que el tutor ajuste el plan de estudio.

> $tutor-personal Ayúdame a estudiar integrales por partes. Tengo dos horas y quiero practicar ejercicios de desarrollo.
