# 03 · Formatos de video

> Para Claude: estos son los formatos que la usuaria quiere ver. El detalle técnico y las referencias originales están en `Manual de formatos audiovisuales y referencias de edición`. Las reglas generales (9:16, sin logo, subtítulos, no inventar) están en `01_contexto_cuenta.md`.

## Resumen
| Código | Formato | Duración | Qué entrega Claude |
|---|---|---|---|
| **F1-V** | Audio motivacional sobre fondo de ejercicio | ≤ 15 s | Tramo exacto del audio, `.srt` y fondo armado |
| **F4** | Editorial: texto clásico con resaltado | ≤ 15 s | Video completo, a partir de texto verificado |
| **F5** | Entrevista (español o inglés) | 30 s ideal, 45 s máx. | Tramo exacto, corte en 9:16 y `.srt` (en español si el original es en inglés) |
| **F2/F3** | Archivo vintage (cuadrado o vertical) | 30–60 s | Búsqueda, tramo y subtítulos |
| **F6** | Stickman | 15–30 s | Referencias, guion y escenas (la producción está por definir) |
| — | Carrusel (opcional) | 5–7 láminas | Textos y diseño |

## F1-V · Audio motivacional + fondo (lo que la cuenta ya hacía)
- **Audio:** fragmento de ≤ 15 s de un discurso o podcast con voz potente y una idea completa, con gancho al inicio y una frase que se pueda citar al final. Preferir oradores hispanohablantes, o discursos famosos con la voz original y subtítulos en español. **Verificar el canal oficial**, porque hay canales que imitan voces con IA.
- **Fondo:** 4–6 clips de **Mixkit** (licencia gratuita) de personas corriendo, entrenando, boxeando, siluetas… Cortes cada ~2,5 s, mismo etalonaje oscuro y frío (contraste alto, saturación baja, viñeta) y fundido suave al inicio y al final.
- **Subtítulos:** en MAYÚSCULAS, Oswald Medium, blancos y pequeños, a ~60% de la altura, por frases cortas.
- **Herramienta:** `herramientas/render_f1v.py config.json salida.mp4`. El config lleva la lista de planos (`src`, `ss` = segundo de inicio, `cx` = centro horizontal del recorte).

## F4 · Editorial
- Página color papel en EB Garamond, dentro de una ventana con esquinas redondeadas sobre negro. Zoom y desplazamiento lentos. **Resaltado amarillo `#FFDE3C`** que avanza palabra por palabra en 1–2 frases. Crédito pequeño debajo (autor · obra, capítulo).
- **Solo textos verificados**, copiados literalmente de una edición de dominio público (textos.info). Si el texto está recompuesto tipográficamente, no se presenta como foto de un libro real.
- **Herramienta:** `herramientas/render_f4.py config.json salida.mp4`. El config lleva `texto`, `resaltes` (frases exactas), `credito` y `duracion`.

## F5 · Entrevista
- Persona real a cámara: una sola idea completa, gancho en los primeros 3 s y cierre con una frase que se pueda citar.
- Cortar antes de cualquier llamada a la acción del orador.
- Pasos: la usuaria sube el video → Claude transcribe (faster-whisper) → elige el tramo → corte vertical → `.srt`.

## F2/F3 · Archivo vintage
- **F2:** el clip va en un cuadro casi cuadrado, centrado, con márgenes negros y esquinas redondeadas.
- **F3:** el clip ocupa casi todo el lienzo vertical.
- Se conserva la textura original. No se degrada artificialmente.

## F6 · Stickman
Siluetas blancas o grises sobre fondo negro o azul marino, comparaciones de conceptos (disciplina contra motivación, el que duda contra el que actúa), texto corto en mayúsculas. **Está muy visto:** usarlo solo como experimento y mejor con el personaje.

## Las 3 ideas para ser originales: el personaje
Hay miles de cuentas motivacionales con los mismos clips. Lo que nos diferencia es **un personaje propio: un cerebro que habla** (su diseño, color y voz se definen en la sesión de identidad). Se prueba con reels de prueba en la fase 1.
1. **El cerebro abre:** sale los primeros ~2 s y dice el gancho mirando a cámara; después entra el clip. Ejemplo: «Oye, tú. Sí, tú. Esto que va a decir te va a doler.»
2. **El cerebro cierra:** al final deja una reflexión o una pregunta propia que invita a comentar. Ejemplo: «¿Y tú cuántas veces dijiste "mañana empiezo"?»
3. **Sentimientos encontrados:** el cerebro duda o lleva la contraria y el orador le responde; primero el golpe y después el giro. Ejemplo: «Yo creo que no puedo…» → orador: «Cuando otros te dicen que no puedes…»

## Material ya producido (en `produccion/`)
| Carpeta | Contenido | Estado |
|---|---|---|
| `2026-11-25_F1V_miedo-al-fracaso` | Fondo de 15 s (boxeo y siluetas), audio A (0:23.85–0:33.75 «no hay techo», 9,9 s) y audio B (1:20.05–1:34.45 «Cuando otros te dicen que no puedes», 14,4 s), con sus `.srt` y la transcripción | Listo para editar. El audio es un "Discurso Motivacional" de autor por confirmar |
| `2026-11-25_F1V_disciplina-habif` | Fondo de 15 s | Falta el audio de Daniel Habif (verificar canal oficial): https://www.youtube.com/watch?v=6oX7uxvJRFU |
| `2026-12-03_F1V_no-hay-techo` | Fondo de 10 s (corredor sin aire, boxeador en silueta) | Para el audio A |
| `2026-11-25_F4_seneca-tiempo` | Editorial de Séneca, *De la brevedad de la vida*, cap. I | Listo |
| `2026-12-04_F4_maquiavelo` | Editorial de *El Príncipe*, cap. XVII: «los amigos que se adquieren a costa de dinero… rara vez se conservan durante los contratiempos de la fortuna» | Listo |

## Candidatos de búsqueda pendientes (falta que la usuaria suba el video)
- F5 español: Marian Rojas Estapé, "Somos adictos a la irrelevancia" — https://www.youtube.com/watch?v=zEZZk-e8s-E
- F5 español: Oso Trava, "A veces rendirse es lo mejor que podemos hacer" — https://startupeable.substack.com/p/oso-trava-a-veces-rendirse-es-lo
- F5 inglés: Alex Hormozi, Modern Wisdom #830 (constancia) — https://podcasts.happyscribe.com/modern-wisdom/830-alex-hormozi-24-controversial-truths-about-success-failure
