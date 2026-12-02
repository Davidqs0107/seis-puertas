# 05 — Game Feel y Juice

> Dirección de "juice": hitstop, shake, flash, knockback, cámara, feedback.
> Este documento define **qué se siente** el golpe. No define cuánto daño hace
> (eso es `03-SISTEMAS-Y-BALANCE.md`).

---

## 1. El principio

> **El juice no es decoración. Es información.**

Cada efecto de juice responde a una pregunta del jugador:

| Pregunta | Efecto que la responde |
|---|---|
| ¿He conectado? | Hitstop + flash del enemigo + número de daño + sonido |
| ¿Me han conectado? | Flash rojo + shake + hurt + sonido + i-frames visibles |
| ¿Cuánto ha valido? | El número de daño sube con la build. Si no sube, la build no existe |
| ¿He hecho algo risky? | La pantalla se ralentiza 0.2s en el golpe 3 |
| ¿He perdido? | Todo se apaga: sin sonido, sin luz, freeze-frame |

**Regla de descarte**: si un efecto no responde a ninguna pregunta, se quita. El
juice que no informa es ruido, y el ruido tapa el juice que sí informa.

---

## 2. Presupuesto de efectos

El juego **no puede** usar todos los efectos a la vez. Cada evento tiene un presupuesto:

| Nivel de evento | Efectos permitidos | Duración total máx. |
|---|---|---|
| **Golpe normal** (1 y 2) | hitstop corto + flash + número + sonido | 0.1s |
| **Golpe fuerte** (3er) | + shake pequeño + partículas + hitstop largo | 0.25s |
| **Golpe crítico** | + shake + número grande + sonido especial | 0.3s |
| **Muerte de enemigo** | + flash de desintegración + caída de la ceniza | 0.4s |
| **Muerte de guardián** | + slow-mo + flash de pantalla + silencio | 1.5s |
| **Subida de nivel** | + aura + partículas + sonido ascendente | 1.0s |
| **Elección de mutación** | + pausa del juego + foco en las 3 opciones | hasta que elijas |

> **Regla dura**: nunca dos efectos "grandes" a la vez. Si el golpe 3 hace hitstop
> largo Y shake Y flash de pantalla, el jugador no sabe qué pasó.

---

## 3. Efectos uno por uno

### 3.1 Hitstop (congelación de impacto)

- **Qué es**: el mundo se congela 2–6 frames en el impacto. Solo el jugador y las
  partículas siguen.
- **Valores**:
  | Impacto | Duración | `time_scale` |
  |---|---|---|
  | Golpe 1 / 2 | 0.025s | 0.15 |
  | Golpe 3 (remate) | 0.045s | 0.05 |
  | Crítico | 0.045s | 0.05 |
  | Muerte de enemigo | 0.060s | 0.10 |
  | Muerte de guardián | 0.200s | 0.02 |
- **Regla**: el hitstop **solo** ocurre en el frame del impacto, nunca durante la
  anticipación. Si congelas antes del golpe, el jugador no ve el golpe.
- **Trampa documentada** (`06` §8.1): el hitstop **no puede implementarse con
  `Engine.time_scale` directo**, porque frena los `Timer` del juego y desincroniza el
  cooldown del dash. Lo resuelve `JuiceManager` con un contador.

### 3.2 Flash del enemigo (confirmación de impacto)

- **Qué es**: el sprite del enemigo se vuelve **blanco puro 1 frame** al recibir daño.
- **Duración**: 0.06s (≈4 frames a 60fps).
- **Por qué 1 frame y no un tween**: el flash tiene que ser **instantáneo**. Un
  destello largo se lee como "el enemigo brilló", no como "le pegué".
- **Se acumula con el hitstop**: durante el hitstop, el enemigo queda blanco. Es la
  combinación que produce el "punch".

### 3.3 Screen shake

- **Qué es**: desplazamiento de cámara con **dirección opuesta al golpe** (la
  cámara "recibió" el impacto desde el otro lado).
- **Modelo**: ruido con **decaimiento exponencial**, NO un offset sinusoidal. El
  offset puro se siente electrónico; el ruido se siente orgánico.
- **Valores**:
  | Evento | Intensidad | Duración |
  |---|---|---|
  | Golpe 1 / 2 | 3 px | 0.10s |
  | Golpe 3 / crítico | 7 px | 0.18s |
  | Jugador recibe daño | 9 px | 0.25s |
  | Guardián golpea / death | 14 px | 0.40s |
  | Alarma +1 | 5 px | 0.15s |
- **Regla**: la cámara **nunca** se aleja más de 1.5% de la altura de la ventana.
  Un shake de 20 px en un juego de 540 px de alto es un **`earthquake`**, no un golpe.
- **Regla de accesibilidad**: la intensidad es un **ajuste de usuario** (0 / 50 / 100 /
  150%). En 0%, el feedback de daño se sustituye por flash + sonido.

### 3.4 Flash de daño recibido

- **Qué es**: destello **rojo** (no blanco) en la pantalla, 0.08s, más un **destello
  blanco en el sprite del jugador** 0.12s.
- **Por qué rojo y no blanco**: el blanco ya significa "yo he golpeado" (flash del
  enemigo). Si el blanco significara las dos cosas, el jugador no distingue quién ha
  pegado a quién. **El rojo es exclusivo de "me han pegado a mí"**.
- **Intensidad**: el overlay rojo usa un 25% de opacidad, no un 60%. Si tapa el juego,
  el jugador no puede reaccionar y el feedback se vuelve un castigo.

### 3.5 Knockback

- **Qué es**: empuje del enemigo al recibir el golpe.
- **Valores** (de `03` §9.1): golpe 1–2 → 150 px/s; golpe 3 → 260 px/s.
- **Regla**: el knockback **siempre** es perpendicular a la línea entre atacante y
  golpeado, en un ángulo de ±20°. Nunca empuja **hacia atrás** en línea recta: eso
  empuja al enemigo contra un muro y lo deja pegado (y el jugador no puede pasar).
- **Regla**: los enemigos knocked back **no pueden dañarse entre sí** (no hay daño por
  contacto). El empuje es para crear espacio, no para matar por contacto.
- **Trampa documentada** (`06` §7): el empuje se aplica con **velocity override
  breve**, no con `move_and_slide` acumulado, o el enemigo "resbala" y el impacto
  pierde toda la fuerza.

### 3.6 Números de daño

- **Fuente**: fuente propia, tamaño por tipo de impacto.
  | Tipo | Tamaño | Color | Comportamiento |
  |---|---|---|---|
  | Normal | 14 px | blanco | sube 30 px y desaparece en 0.5s |
  | Golpe 3 | 18 px | blanco | sube 40 px, 0.6s |
  | Crítico | 22 px | **dorado** | sube 45 px, 0.7s, **shake extra** |
  | Daño recibido (jugador) | 16 px | **rojo** | aparece en el centro, 0.8s |
- **Regla**: el número de daño **debe** ser el único lugar donde se ve el número. No
  hay barra de vida flotante sobre los enemigos: el número + el flash bastan.
  (Excepción: el guardián sí tiene barra en el HUD.)
- **Regla**: si el daño es 0 (golpe a un clon), se muestra **"0" en gris**. Es
  información, no un bug: el jugador necesita saber que acertó y que no era el
  objetivo.

### 3.7 Feedback deDash

- **Estela**: 4 copias fantasma del sprite, 60% alpha, desvanecimiento en 0.25s.
- **Polvo**: 6 partículas en la dirección **opuesta** al dash (en la salida, no en la
  llegada).
- **Cámara**: un mini-zoom out (1.02 → 1.00) en el frame del dash, 0.08s.
- **Sonido**: un "whoosh" grave, 0.15s.

### 3.8 Feedback de subida de nivel

- **Flash dorado** de pantalla (0.15s, 20% alpha).
- **Aura**: el aura del color de la estadística dominante aparece (nivel 6/12/18) o se
  intensifica (niveles intermedios).
- **Partículas**: 12 chispas ascendentes desde el jugador.
- **Sonido**: un acorde ascendente. Es el sonido más positivo del juego: tiene que
  pegarse.

### 3.9 Feedback de la alarma

- **Barra**: la barra de alarma **parpadea en carmesí** 0.15s al subir.
- **Pantalla**: viñeta carmesí breve (0.2s) en los bordes, no un flash de pantalla
  completa.
- **Sonido**: un golpe grave + un tictac. El sonido tiene que **recordar que el
  enemigo es más fuerte ahora**, no solo que "subió un número".
- **Enemigos reanimados**: **tinte carmesí** + aura más densa. Este es el feedback
  más importante: permite al jugador ver la escalada **sin mirar el HUD**.

### 3.10 Feedback de muerte del jugador

- **Freeze-frame** de 0.4s (time_scale 0.02).
- **Desaturación** gradual a 0 en 0.8s.
- **Silencio**: todos los sonidos se cortan en el frame del hit. El silencio ES el
  efecto.
- **La Linterna se apaga**: la luz del jugador se reduce a 0 en 0.5s. Es el final de
  la partida escrito en el único asset que el jugador siempre ve.

### 3.11 Feedback de muerte de guardián

- **Slow-mo** a `time_scale` 0.02 durante 0.2s, luego vuelve a 1.0 en 0.4s.
- **Flash blanco** de pantalla completa (0.3s).
- **Cámara**: push-in a 1.08 durante 1.2s, luego vuelve.
- **Partículas**: el guardián se deshace en 40 partículas de su color dominante.
- **Sonido**: un golpe grave + un acorde de la Orden del Alba (3 notas).

---

## 4. Cámara

| Parámetro | Valor | Nota |
|---|---|---|
| Tipo | `Camera2D` como hijo del jugador | follows con smoothing |
| Smoothing | 8.0 (media) | Suficiente para que no se sienta pegada ni flotante |
| Offset (anticipación) | 25% de la velocidad del jugador, máx 48 px | La cámara "mira" a dónde vas |
| Límites | Ajustados a los límites de la región | Nunca se ve fuera del mapa |
| Zoom base | 1.0 (a 1920×1080) | Se calcula por resolución |
| Zoom en guardián | 1.04 al entrar, 1.00 tras 2s | sutil |
| Posición en el hub | Cámara fija, sin follow | El hub se ve entero |

> **Detalle**: el offset de anticipación es lo que separa "la cámara me sigue" de
> "estoy en control". Sin anticipación, el dash se siente como que la cámara va
> detrás. Con ella, el dash se siente como que **tú** vas delante.

---

## 5. Animación y timings del jugador

| Acción | Duración | Notas |
|---|---|---|
| Idle | bucle 1.2s | Respiración: el sprite sube 1 px |
| Walk | bucle 0.55s | 2 px de bob vertical |
| Ataque 1 | 0.18s | Anticipación 40%, golpe 40%, recuperación 20% |
| Ataque 2 | 0.18s | inverso del 1 |
| Ataque 3 (remate) | 0.26s | Anticipación 50% (es el golpe importante) |
| Dash | 0.16s | 0.22s de i-frames (14 px más largo que el dash) |
| Hurt | 0.16s | El jugador NO se detiene del todo (pierde control, no control) |
| Muerte | 0.8s | Se apaga de pie |

**Regla de la anticipación**: todo golpe tiene al menos **40% de su duración en
anticipación**. Los golpes del jugador son cortos (0.18s) → anticipación de 0.07s.
Es poco tiempo, pero es **lo justo** para que el jugador controle el ritmo sin que el
juego se sienta lento.

> **El jugador controla el ritmo del combo**: la ventana de encadenado (0.65s) es
> 3.6× la duración del golpe. Hay margen de sobra para encadenar. El input buffer
> (0.12s) hace que un clic un poco antes del golpe **no se pierda**.

---

## 6. Accesibilidad (no es un extra, es diseño)

| Ajuste | Opciones | Default |
|---|---|---|
| Intensidad de screen shake | 0 / 50 / 100 / 150% | 100% |
| Flash de daño | Full / Reduced / Off | Full |
| Duración del hitstop | Normal / Reduced / Off | Normal |
| Contraste de telegrafía | Alto / Normal / Colorblind-safe | Normal |
| Tamaño de fuente | 100 / 115 / 130% | 100% |
| Retardo de input (opcional) | 0–150ms | 0 |
| Auto-aim | On / Off / Solo-mando | On (solo mando) |
| Auto-asignación de atributo | On / Off | Off |

**Modo colorblind-safe**: las telegrafías no cambian de color, cambian de **patrón**
(línea continua / discontinua / en zigzag) y el enemigo reanimado usa un **contorno**
en vez de un tinte.

> **Regla**: todo el juego debe ser jugable con el **color completamente apagado**.
> El color es información redundante, nunca la única vía.

---

## 7. Audio (dirección, no lista)

- **Sin música en el combate**: el sonido ES latelegrafía. Si hay música, el jugador
  no oye el telegrafía.
- **3 capas de sonido de combate**: (1) impacto, (2) peligro, (3) entorno. El
  jugador aprende a separar las tres.
- **El sonido de "me han golpeado"** es el más fuerte del juego. Debe **cantar** por
  encima de todo.
- **Música solo**: hub, exploración entre campamentos, y un tema de guardián que
  **sube de tempo** cuando el guardián entra en Fase 2.
- **Silencio**: en la muerte del jugador y en el momento entre la muerte de un
  guardián y la forja de la llave. El silencio es un efecto de diseño.

---

## 8. Checklist de "esto se siente bien"

Antes de pasar de la Fase 1 a la Fase 2, esto debe ser **sí** en todas:

- [ ] El golpe 3 se siente **distinto** del golpe 1 (no solo más daño)
- [ ] El hitstop se **nota** (≥ 3 frames de congelación perceptible)
- [ ] El knockback **mueve** al enemigo de forma visible
- [ ] Los números de daño se leen en 1/4 de segundo
- [ ] El flash blanco del enemigo es instantáneo (1 frame, no un tween)
- [ ] El shake **no** tapa la acción
- [ ] El dash deja estela y polvo
- [ ] El feedback de "me han pegado" es inconfundible
- [ ] Subir de nivel se siente **bien** (es el momento más positivo del juego)
- [ ] La alarma al subir se siente **mal** (es el momento más negativo)
- [ ] El juego es jugable sin sonido (la telegrafía es visual)
- [ ] El juego es jugable sin color (los patrones sustituyen a los colores)

---

## 9. Changelog

- **2026-12-02** — Creado. Presupuesto de efectos por nivel de evento, 11 efectos
  con valores, modelo de cámara, timings de animación del jugador, checklist de
  "esto se siente bien" y ajustes de accesibilidad.
- **2026-12-02** — Decisión: **flash rojo = "me han pegado", flash blanco = "he
  golpeado"**. Antes de fijarlo, los dos roles compartían blanco y el jugador no
  distinguía quién pegó a quién.
- **2026-12-02** — Decisión: **el knockback nunca empuja en línea recta hacia atrás**
  (±20° de perpendicular), porque empuja al enemigo contra el muro y el jugador
  queda enganchado detrás.
- **2026-12-02** — El shake tiene **techo del 1.5% de la altura de ventana**. Un
  golpe no puede ser un terremoto.

---

*Ver también: `03-SISTEMAS-Y-BALANCE.md`, `04-REGION-Y-JEFES.md`, `06-GUIA-DE-IMPLEMENTACION.md`, `08-CHECKLISTS-Y-QA.md`*
