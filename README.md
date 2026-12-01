# Diseño de interfaces · Pantallas que se entienden solas

Material abierto del curso de [JMD Learning](https://jmd-learn.online): cada sesión en orden, con su grabación, sus videos y el material de la clase.

> Tres sesiones en vivo para diseñar interfaces que la gente usa sin preguntar: jerarquía, tipografía, espacio y color con criterio; componentes con todos sus estados y un prototipo que se recorre; y el paso del diseño al código con tokens, responsive y accesibilidad, con un agente de IA al lado que propone variantes y escribe el CSS. Martes 17 y 24 de noviembre y 1 de diciembre de 2026, de 9:15 a 10:45 p. m. (Lima).

**3 sesiones** · 2 dictadas · 2 con grabación · 2 con video resumen

## Sesiones

| # | Grupo | Fecha (hora de Lima) | Sesión | Grabación | Videos |
|---|---|---|---|---|---|
| 1 | Grupo 1 | mar 17 nov 2026, 9:15 p. m. | [Sesión 1 · Fundamentos que se ven: jerarquía, tipografía, espacio y color](#di-01) | [▶ ver](https://us06web.zoom.us/rec/share/BMxA_ma336t-hzdVZ85igDXYc6mgvYnRG_zqRu-y_Z5FkHQmdXrGzXY5gCK2Wfo.OtmpF19P5PdVo9jz?pwd=DK67mg5Xvv_aELeqGAAAIAAAAGOV87RvOXEv-0CpFBBeZu_BbeSImi4afXwlYYyE7Zx4UmzETzWPiQC2e4NOehrqGDAwMDAwNA) | 1 |
| 2 | Grupo 1 | mar 24 nov 2026, 9:15 p. m. | [Sesión 2 · Componentes, estados y flujos: el prototipo que se recorre](#di-02) | [▶ ver](https://us06web.zoom.us/rec/share/kY1gkWdtSC6rEPAz3hwvl6RtC-Abxdsis02KjQZeA4qOfu7oBVnGXhKgN6Wqa9Fo.VWMHeqcya7leQ7pt?pwd=DOXdu4CfGbs_gsvtLwAAIAAAAFmD0XnNT75nGDPtHN71O92oLZI2ATfNVTKGCvPV5nVQfO1wPEYGlC9MFuPifEhZtTAwMDAwNA) | 1 |
| 3 | Grupo 1 | mar 1 dic 2026, 9:15 p. m. | [Sesión 3 · Del diseño al código: tokens, responsive y accesibilidad](#di-03) | próxima | — |

<a id="di-01"></a>
### Grupo 1 · Sesión 1 · Fundamentos que se ven: jerarquía, tipografía, espacio y color

**mar 17 nov 2026, 9:15 p. m.** · guía: [diseno-interfaces/lessons/01-fundamentos-visuales.md](diseno-interfaces/lessons/01-fundamentos-visuales.md)

Lo que aprendes:
- Diagnosticar una pantalla real con la prueba de los 5 segundos y la prueba de entrecerrar los ojos, y nombrar sus tres problemas principales
- Construir una escala tipográfica (1.25) y una retícula de 8 pt, y aplicarlas a la pantalla
- Elegir una paleta de 1 acento + 1 neutro + 3 semánticos que pase contraste AA (4.5:1) y comprobarla
- Escribir los tokens del sistema (color, tipografía, espacio, radio, sombra) en un archivo que el agente pueda leer

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/BMxA_ma336t-hzdVZ85igDXYc6mgvYnRG_zqRu-y_Z5FkHQmdXrGzXY5gCK2Wfo.OtmpF19P5PdVo9jz?pwd=DK67mg5Xvv_aELeqGAAAIAAAAGOV87RvOXEv-0CpFBBeZu_BbeSImi4afXwlYYyE7Zx4UmzETzWPiQC2e4NOehrqGDAwMDAwNA) · código `V*dSyB3j`

🎬 **Videos:**
- [Resumen de la sesión](https://github.com/davrv93/curso-diseno-de-interfaces/releases/download/videos/di-01-resumen.mp4)

🖥️ **Escenas de la clase en vivo:** [diseno-interfaces/live/di-01/](diseno-interfaces/live/di-01/)

<a id="di-02"></a>
### Grupo 1 · Sesión 2 · Componentes, estados y flujos: el prototipo que se recorre

**mar 24 nov 2026, 9:15 p. m.** · guía: [diseno-interfaces/lessons/02-componentes-estados-prototipo.md](diseno-interfaces/lessons/02-componentes-estados-prototipo.md)

Lo que aprendes:
- Construir una biblioteca mínima de componentes (botón, campo, selector, tabla, modal, aviso) con variantes y tamaños
- Diseñar los cinco estados de cada pantalla: vacío, cargando, error, éxito y sin permiso
- Dibujar el flujo lista → detalle → formulario y conectarlo en un prototipo navegable
- Probar el prototipo con tres personas, con una tarea y un cronómetro, y anotar dónde dudan

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/kY1gkWdtSC6rEPAz3hwvl6RtC-Abxdsis02KjQZeA4qOfu7oBVnGXhKgN6Wqa9Fo.VWMHeqcya7leQ7pt?pwd=DOXdu4CfGbs_gsvtLwAAIAAAAFmD0XnNT75nGDPtHN71O92oLZI2ATfNVTKGCvPV5nVQfO1wPEYGlC9MFuPifEhZtTAwMDAwNA) · código `R^*Ea9f5`

🎬 **Videos:**
- [Resumen en 1 minuto](https://github.com/davrv93/curso-diseno-de-interfaces/releases/download/videos/di-02-resumen-1min.mp4)

🖥️ **Escenas de la clase en vivo:** [diseno-interfaces/live/di-02/](diseno-interfaces/live/di-02/)

<a id="di-03"></a>
### Grupo 1 · Sesión 3 · Del diseño al código: tokens, responsive y accesibilidad

**mar 1 dic 2026, 9:15 p. m.** · guía: [diseno-interfaces/lessons/03-del-diseno-al-codigo.md](diseno-interfaces/lessons/03-del-diseno-al-codigo.md)

Lo que aprendes:
- Convertir tokens.json en variables CSS y en un tema claro / oscuro sin tocar los componentes
- Pedir al agente los componentes en HTML + CSS (o React) a partir del diseño y corregir lo que no coincide con el prototipo
- Hacer que las tres pantallas quepan en 393 px, 768 px y 1280 px sin desborde horizontal
- Pasar la revisión de accesibilidad: contraste AA, foco visible, orden de tabulación, etiquetas y nombres accesibles

## Bajar todos los videos

```bash
gh release download videos -R davrv93/curso-diseno-de-interfaces
```

O desde la pestaña **Releases** de este repositorio.

## De dónde sale

El material de cada grupo está en su carpeta (`diseno-interfaces/`), copiado del LMS de JMD Learning ([davrv93/jmd](https://github.com/davrv93/jmd), commit `c0f75fd4`).
