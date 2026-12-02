# Game Design Document — Tiny Valor: Sixfold Oath

> Versión: 2.0 (pulido) · Estado: **borrador vivo** · Motor: Godot 4.3+
> Documento canónico de visión. Los números viven en `03-sistemas-y-balance.md`.

---

## 1. Concepto en una frase

**Eres el último escudero de una orden caída. Limpias patrullas malditas para forjar tu
equipo en tiempo real, o desafías ya a los Seis Guardianes corruptos — pero cada minuto que
sigues cazando sube el nivel de alarma de la región y te deja más lejos de una cura.**

## 2. Pitch extendido (60 segundos)

El reino de Aurelia del Ocaso fracturó su paz durante el Cisma del Sello. Seis llaves de
hierro estelar contenían la Hecatombe Sombría bajo la capital. Cuando el sello cedió, los
Seis Guardianes de la Orden del Alba absorbieron la corrupción en un intento desesperado
por contenerla, y se convirtieron en monstruos trágicos.

Tú eras un simple escudero, encargado de afilar hojas. Armado con una espada ceremonial rota
y la Linterna de Ceniza, absorbes la esencia de sus huestes para templar tu equipo y liberar
a tus antiguos maestros. Cada región que limpias te deja más fuerte — y más caro de
mantener.

**El juego es sobre una pregunta**: *"¿Puedo limpiar un campamento más?"*

## 3. Pilares de diseño

Cuatro pilares. Si una decisión de diseño no apoya al menos uno, se rechaza.

### Pilar 1 — El riesgo es visible, medible y reversible
La amenaza nunca es "el juego te mata". Es "el contador de alarma sube y tú lo estás viendo
subir". El jugador siempre sabe cuánto está apuesta y siempre puede decidir seguir.

### Pilar 2 — El poder es un recurso de flujo, no un menú
Las mejoras se reparten en el momento en que las mereces (subir de nivel) y en el momento en
que te hacen falta (morir). La build se forja *sobreviviendo*, no planificando en un menú.

### Pilar 3 — La escasez duele pero nunca ciega
Curación es scarsísima, pero el jugador siempre tiene al menos una salida: el Altar de
Sangre (paga con poder permanente) o el descarte de una build. Nunca hay un soft-lock.

### Pilar 4 — El boss rush tiene que ser un crescendo, no una lista
Cada guardián es una **prueba de lo que aprendiste**, no un jefe con más HP. Cada uno
introduce una idea nueva y los últimos los combinan.

### Pilar 5 — Cada guardián es una persona
Los seis se cuentan como tragedies. El jugador debería sentir que está *terminando* algo
trágico, no que está matando a un slime más grande.

---

## 4. Experiencia objetivo del jugador (3 sesiones)

**Sesión A — "el que quiere entender el juego" (0–20 min)**
Entra a Bosque Fronterizo. Empieza a matar. Sube de nivel, ve los 5 números, gasta un punto
en Fuerza, ve el cambio. Limpia un campamento, ve la barra de alarma subir. Sube al nivel 6,
elige una mutación, y de pronto su tajo tercero lanza una onda. Piensa: *"puedo hacer esto
más fuerte"*. A los 15 min llega a la puerta. Tiene la llave. Puede entrar o no. Entra.
Vorgath lo mata en 30 segundos. Vuelve a la puerta. Ahora sabe qué es la embestida.

**Sesión B — "el que está optimizando" (20–60 min)**
Vuelve a la puerta con el objetivo de subir a nivel 9 con una mutación concreta antes de
enfrentar a Vorgath. Calcula: 3 campamentos más = 2 niveles más. Asume +30% de daño enemigo.
Gana. Entra a la segunda región.

**Sesión C — "el que está contando historia" (60 min+)**
Ha visto las seis puertas en el mapa. Ha leído seis runas. Empieza a encajar por qué
Seraphiel, el sexto, es el que te está mirando desde el principio.

---

## 5. Estructura de la partida `[ABIERTO — ver 00-INDICE pregunta 1]`

### 5.1 Estructura de run actual (propuesta A — "run larga por regiones")
```
HUB (Vestíbulo de Ceniza)
  └─► REGIÓN 1 (Bosque Fronterizo)  ─┐
        ├─ Campamentos (3–5)          │  la cuota de almas
        ├─ Cuota cumplida → Llave      │  se cumple por región
        ├─ PUERTA → GUARDIÁN 1         │
        └─ Derrota guardian → Regreso a HUB con la Llave guardada
             └─► REGIÓN 2 (Pantano Tóxico) ──► ... ──► REGIÓN 6 (Trono del Eclipse)
```
- Al morir en un guardián: pierdes la run de esa región, **conservas** lo ya desbloqueado.
- La alarma es **por región** y se reinicia al entrar a una región nueva.
- **Lo que falta decidir**: si las 6 regiones son una run continua de 60–90 min, o si cada
  región es una run de 12–18 min con metajuego entre ellas (ver pregunta 1 del índice).

### 5.2 Estructura alternativa (propuesta B — "run corta por región")
Cada región es una run independiente de 12–18 min. Al vencer a un guardián se desbloquea
el siguiente. La progresión entre runs es **meta** (Ceniza, upgrades permanentes, nuevas
mutaciones en la pool).

> **Nota de diseño**: la propuesta A es la que produce "el crescendo" del Pilar 4. La B es
> más compatible con Steam Deck / sesiones cortas. **No escribir código de run hasta
> resolver esto** — afecta a `GameManager`, `SaveSystem` y al diseño del hub.

---

## 6. Bucle de gameplay

### 6.1 Bucle macro (región)
```
   ┌──────────────────────────────────────────────────────┐
   │  ENTRAR a región                                      │
   │      │                                                │
   │      ▼                                                │
   │  EXPLORAR ──► ver campamentos ──► ¿atacar?            │
   │      ▲                    │                           │
   │      │                    ▼                           │
   │      │            LUCHAR (5–12 enemigos)               │
   │      │                    │                           │
   │      │                    ▼                           │
   │      │            ABSORBER ESENCIA ──► +NIVEL         │
   │      │                    │      (3 puntos atributo)  │
   │      │                    │      (mutación cada 6)   │
   │      │                    ▼                           │
   │      │            ALARMA +1 (por reanimación)          │
   │      │                    │                           │
   │      │        ┌───────────┴───────────┐               │
   │      │        ▼                       ▼               │
   │      │   seguir cazando         IR A LA PUERTA        │
   │      │   (más nivel,             (Llave Rúnica)      │
   │      │    más alarma)                 │               │
   │      │        │                       ▼               │
   │      │        │                  GUARDIÁN              │
   │      │        │                       │               │
   │      └────────┴───────────────────────┘               │
   └──────────────────────────────────────────────────────┘
```

### 6.2 Bucle micro (segundo a segundo)
```
leer threat → decidir (esquivar / matar / curarse / huir)
   → ejecutar → ver feedback inmediato → leer consecuencia (alarma / HP / alarma)
   → decidir otra vez
```
El dash es la pieza que hace posible el bucle micro: cada amenaza debe ser **esquivable
con dash**, sin excepción. Si algo no se puede esquivar, tiene que matar de un golpe o
ser intratado con una Telegraph clara y larga.

### 6.3 El dilema central (esto es EL juego)
> **Cazar sube tu poder y sube tu deuda.**

Cada reanimación de campamento:
- **+15% daño y +15% velocidad** a los enemigos de esa región (acumulable).
- La **curación no vuelve**. Las pociones solo se restauran al matar a un guardián o
  sacrificando un punto de atributo en un Altar de Sangre.

El resultado buscado: el jugador entra a la región con 2 pociones y sale del último
campamento con 0 y la alarma al 40%. Esa es una buena partida.

---

## 7. Mecánicas centrales

*(Detalle completo y números en `03-sistemas-y-balance.md`. Resumen aquí.)*

### 7.1 Atributos (5)
`1` Fuerza · `2` Agilidad · `3` Destreza · `4` Vitalidad · `5` Reflejos

3 puntos por nivel. Asignables **en caliente** durante el combate (teclas 1–5, D-Pad en
mando). El cambio se aplica en el siguiente golpe — no se corta la acción.

### 7.2 Mutaciones (hitos de nivel 6, 12, 18)
Cada 6 niveles el jugador elige **1 de 3** mutaciones que alteran el ataque básico.
Mutaciones no se acumulan en una misma ranura: son cumulativas, cada una se suma a la
anterior. El objetivo es que a nivel 18 el jugador tenga un **combo identificable**.

### 7.3 Alarma regional
Escala por reanimación de campamento. Visible siempre en el HUD. Cuando sube:
- Los enemigos reanimados son **más fuertes**.
- Los enemigos **vivos** no escalan (solo los reanimados), lo que mantiene la lectura
  clara: "esto que peleo ahora es más fuerte de lo que era".

### 7.4 Curación estricta
- 0–2 pociones al inicio de región (según dificultad).
- Solo un guardián o un Altar de Sangre devuelven curas.
- El Altar de Sangre **consume un punto de atributo ya invertido** (permanente en la run).

### 7.5 La Linterna de Ceniza (mecánica de carga)
Ver `03-sistemas-y-balance.md` §4. La versión corta: la Linterna es tu **presupuesto de
riesgo**. La llenas con esencia (subir de nivel) o la gastas en **Foco de Ceniza**: un
destello que limpia proyectiles enemigos y empuja. La decisión "nivel ahora vs. una
pocion de emergencia" es el corazón del combate.

---

## 8. Controles

| Acción | Teclado + Ratón | Gamepad |
|---|---|---|
| Moverse | WASD | Stick izq. (deadzone 0.15) |
| Apuntar | Cursor | Stick der. / auto-aim suave |
| Combo (3 golpes) | Clic izq. | A / Cruz / RT |
| Dash (i-frames) | Clic der. o Espacio | B / Círculo / LT |
| Curar | Q | X / Cuadrado |
| Asignar atributo | 1–5 | LB/RB + D-Pad Arriba |
| Mutación | (aparece sola) | D-Pad izq/der |

Steam Deck: el cursor + teclado shortcuts son **secundarios**, nunca la vía principal.
Cada acción tiene equivalente de mando. El HUD no muestra keycaps si hay mando conectado.

---

## 9. Arquitectura de contenido (resumen; detalle en `04-region-y-jefes.md`)

| # | Región | Guardián | Idea de combate que introduce |
|---|--------|-----------|-------------------------------|
| 1 | Bosque Fronterizo | **Vorgath** | Embestida telegrafiada en línea recta. La Telegraph más simple del juego. |
| 2 | Pantano Tóxico | **Myrra** | Restringe el espacio: charcos de ácido quitan la opción de "esquivar hacia atrás". |
| 3 | Ruinas del Viento | **Kaelen** | Teletransporte + clones: **no puedes golpear lo que no sabes identificar**. |
| 4 | Minas Profundas | **Bram** | Objetivo múltiple: hay que *romper algo* además de golpearle. |
| 5 | Cripta Antigua | **Malakor** | Adds y rayo de área: hay que **elegir a quién golpeas primero**. |
| 6 | Trono del Eclipse | **Seraphiel** | Copia tu build: te pelea *con tus propias reglas*. |

**Progresión de dificultad de lectura**: telegraph simple → espacio restringido → identidad
→ objetivo dual → prioridad → espejo.

---

## 10. Alcance

### 10.1 MVP (v0.1) — debe salir de aquí
- 1 región jugable completa (Bosque Fronterizo) con 3–5 campamentos.
- 3 arquetipos de enemigos + 1 variante.
- Jugador completo: movimiento, combo de 3, dash con i-frames, 5 atributos, 1 mutación
  (nivel 6), curación, HUD completo.
- 1 guardián (Vorgath) con 2 patrones telegrafiados.
- Sistema de alarma + campamentos reanimables.
- Cuota de almas → Llave Rúnica → puerta.
- Bucle de victoria/derrota/reespuesta.

### 10.2 Post-MVP (v0.2–v0.5)
- Regiones 2–6 con sus 6 guardianes.
- Mutaciones completas (9+ en pool, 3 hitos).
- Los 5 atributos con efectos completos.
- Linterna de Ceniza (Foco de Ceniza).
- Hub, persistencia, metajuego de Ceniza.
- Audio: música por región, SFX de juice.

### 10.3 No-objetivos (lo que este juego NO va a ser)
- ❌ Plataformas / metroidvania / exploración libre con mapa grande. Las regiones son
  **compactas y densas**, no vastas.
- ❌ Campaña con 20 horas de diálogos. La historia es *ambiental*: runas, una frase de
  guardián, un altar.
- ❌ Multijugador online.
- ❌ Crafting de items / inventario con espacio limitado. La build es de atributos y
  mutaciones, no de loot.
- ❌ Clases o personajes jugables distintos. Un solo personaje, muchas builds.
- ❌ Campaña *-lineal sin elección*: siempre hay "más riesgo o puerta".

---

## 11. Dirección de arte y tono

*(Detalle en `05-game-feel-y-juice.md` y `02-HISTORIA-Y-MUNDO.md`.)*

- **Top-down 3/4**, sprites pequeños (Tiny RPG pack como base), sombras marcadas.
- **Oscuridad por defecto**: `CanvasModulate` oscurece la escena y la Linterna de Ceniza
  ilumina un cono. La luz es un recurso de lectura, no decoración.
- **Paleta**: carmesí (carnicería), cian (fuerza fría), dorado (sacro). El jugador brilla en
  el color de su estadística dominante (nivel 6/12/18).
- **Tono**: elegía sin heroísmo. El escudero no es elegido, hereda. Los guardianes no son
  villanos: son colegas que todavía cumplen su duty.

---

## 12. Métricas de diseño (a validar con telemetría/targets)

| Métrica | Target |
|---|---|
| Duración de una región | 12–18 min |
| Muertes por guardián en la 1ª región (jugador nuevo) | 3–6 |
| Tasa de uso de Altar de Sangre | 30–60% de las partidas |
| Build más frecuente en la 1ª región | 30–40% Fuerza / 20–30% Reflejos / resto repartido |
| Paciencia con la alarma | El jugador sube la alarma a >30% en el 60%+ de las partidas |

Si la tasa de Altar de Sangre baja del 15%, la escasez de curas está **demasiado dura**
→ hay que subir la probabilidad de reanimación de campamento. Ese es el knob de tuning #1.

---

## 13. Riesgos de diseño y mitigaciones

| # | Riesgo | Impacto | Mitigación |
|---|---|---|---|
| R1 | **La escasez de curas se siente como muro, no como tensión** | Alto | El Altar de Sangre siempre visible y con coste explícito en la UI. Monitorizar la métrica de uso. |
| R2 | **La build no se siente distinta** | Alto | Las mutaciones deben cambiar *la silueta del combo*, no sus números. Test de "ciego": ¿noto la diferencia sin leer números? |
| R3 | **La alarma es invisible para quien no lee el HUD** | Medio | El HUD la hace grande + flash rojo en el increment + sonido. |
| R4 | **Los 6 guardianes se sienten repetidos** | Alto | Cada uno introduce un verbo nuevo (§9). No se puede hacer un 7º "más grande". |
| R5 | **Seraphiel como espejo es frustrante si no es justo** | Alto | Usa la misma build base, no tu build optimizada. Si el jugador tiene una build extrema, el espejo debe usar una versión "del Guardian", no "tuCharacters". |
| R6 | **Run demasiado larga o demasiado corta** | Medio | `[ABIERTO]` — depende de pregunta 1 del índice. Instrumentar con tiempo de partida. |
| R7 | **Sin audio, el juego se siente plano** | Medio | El juice *sonoro* es tan importante como el visual. Budgetearlo desde el inicio. |
| R8 | **El mouse-aim se siente mal en Steam Deck** | Medio | Auto-aim suave por cono + stick derecho prioritario. Testear a 60fps en Deck. |

---

## 14. Changelog de este documento

- **2026-12-02** — v2.0 creado a partir del GDD v1 del usuario. Cambios principales:
  - Añadidos **5 pilares** (el v1 no tenía principios de diseño explícitos).
  - Añadido **Pilar 5 "cada guardián es una persona"** — conecta la narrativa con el diseño.
  - Fijada la **alarma como reanimación de campamento** (el v1 decía "+15% por reanimación"
    pero no definía cuándo se reanima).
  - La **Linterna de Ceniza** pasa de adorno narrativo a mecánica de carga.
  - **No-objetivos** explícitos por primera vez.
  - Riesgos de diseño con mitigaciones.
  - Estructura de run marcada `[ABIERTO]` en vez de asumida.
- **2026-12-02** — Corregida ambigüedad: "3 puntos por nivel" se aplica **por subida de
  nivel**, no al empezar (el v1 lo dejaba ambiguo).

---

*Ver también: `02-HISTORIA-Y-MUNDO.md`, `03-sistemas-y-balance.md`*
