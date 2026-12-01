# Neuroemprendimiento — instrucciones para Claude

Esta carpeta sirve para revivir la cuenta de Instagram **@neuroemprendimiento.ml**: búsqueda de clips, edición de Reels y plan de publicación. Antes de cualquier tarea, lee:

1. `docs/01_contexto_cuenta.md`: la cuenta, la marca, su historia, el diagnóstico y las reglas fijas.
2. `docs/02_plan_operacion_resurreccion.md`: el plan de 4 semanas (30 nov – 27 dic 2026), el calendario, el semáforo y los ganchos.
3. `docs/03_formatos_de_video.md`: los formatos, el personaje (las 3 ideas), el material ya producido y los pendientes.
4. `docs/04_plan_primeros_9_reels.md`: los 9 reels de reserva para el 3, 4 y 5 de diciembre.

## Reglas rápidas
- Responder en español. La usuaria hace la edición final; Claude busca, planifica, transcribe, corta tramos, hace fondos, editoriales y `.srt` **solo cuando ella lo pide**.
- Sin logo ni marca de agua. 9:16. Subtítulos siempre. Nunca inventar citas, enlaces ni datos.
- Llevar `registro_de_clips.md` (estados: propuesto / elegido / publicado).

## Estructura
- `.claude/skills/buscar-clips/`: skill de búsqueda por categoría (F1–F6).
- `herramientas/`: `render_f1v.py` (fondos y audio), `render_f4.py` (editoriales) y `brand/` (fuentes).
- `produccion/<fecha>_<formato>_<tema>/`: material de cada reel, con su `fuentes.md`.
- `plan/operacion-resurreccion.html`: la versión visual del plan.
- Referencias originales: `guia_identidad_neuroemprendimiento`, `Manual de formatos audiovisuales y referencias de edición`, `Analisis de videos publicados.md`, `diagnostico_cuenta.md`.

## Herramientas locales (instalar una vez)
- `ffmpeg`, Python 3 con `pip install faster-whisper pillow fonttools numpy`, y `yt-dlp` (en local sí descarga de YouTube).
- Los fondos se descargan de Mixkit: `https://assets.mixkit.co/videos/<ID>/<ID>-1080.mp4` (o `-720.mp4` si no existe).
