# cv — sitio de currículum

> Sigue los estándares de GarroLab: https://github.com/garrolab/infra/tree/main/estandares. Las excepciones de este repo están en la sección "Excepciones a los estándares".
>
> Al empezar cada sesión, lee https://github.com/garrolab/infra/blob/main/estandares/NOVEDADES.md y aplica lo que sea más nuevo que esta fecha; al ponerte al día, actualiza la fecha. Novedades revisadas hasta: 2026-11-27

Idioma de trabajo: **español**. El detalle del proyecto está en el `README.md`.

## Excepciones a los estándares

Ninguna registrada todavía. Si este repo se aparta de algún estándar de GarroLab, anótalo aquí con el motivo.

## Uso del plan Max de Claude (estándar 08 de garrolab/infra)

Las sesiones de Claude Code gastan del plan Max de Fabio. Se frenan solas:

- Al empezar y antes de cada tarea larga, leer `curl -s https://gist.githubusercontent.com/Syk0v/3f685715ce0100bd75d1637bf2f1203a/raw/plan.json` (`semanal.pct`, `cinco_horas.pct`; `reinicia` y `actualizado` en segundos Unix).
- **Semanal ≥ 85 %:** no empezar trabajo nuevo; terminar lo que está a medias, commit y push, y parar avisando a Fabio el porcentaje y cuándo se reinicia.
- **Cinco horas ≥ 90 %:** pausar hasta `cinco_horas.reinicia` y decirlo.
- Si `actualizado` tiene más de 1 h o el archivo no se puede leer: seguir trabajando y mencionarlo una vez.
