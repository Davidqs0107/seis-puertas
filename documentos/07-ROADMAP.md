# 07 — Roadmap

> Hitos, orden de trabajo y **criterios de aceptación**. Cada hito termina con algo
> **jugable**, no con "el sistema está hecho".
>
> Regla: **un hito que no se puede jugar no es un hito, es una tarea**. Si el jugador
> no puede pulsar F5 y divertirse un poco, el hito no está cerrado.

---

## 1. Principios del roadmap

1. **Vertical slice primero, contenido después.** El juego tiene que *sentirse* bien
   con 1 enemigo antes de tener 6 regiones.
2. **El juice va antes que el contenido.** El paso 3 no se puede atrasar.
3. **Ningún hito dura más de 2 semanas.** Si un hito se alarga, es que se ha divided
   en dos sin querer.
4. **Cada hito cierra con un commit** y una nota de qué se ha decidido.
5. **Si un hito rompe un balance documentado, se actualiza `03` primero.**

---

## 2. Vista de conjunto

| Hito | Nombre | Depende de | Resultado |
|---|---|---|---|
| 0 | **Andamiaje** | — | El proyecto abre y el bucle de escenas funciona |
| 1 | **El escudero se mueve** | 0 | Mover, dash con i-frames, combo de 3 |
| 2 | **El primer enemigo** | 1 | 1 hostigador que pelea, con daño y knockback |
| 3 | **El juice** | 2 | **El juego se siente bien** (P0 completo) |
| 4 | **La build** | 3 | 5 atributos, HUD, asignación en caliente |
| 5 | **El dilema** | 4 | Campamentos, alarma, cuota, hito de ceniza |
| 6 | **La puerta y el jefe** | 5 | Vorgath, barra de jefe, victoria/derrota |
| 7 | **Las mutaciones** | 6 | 9 mutaciones con silueta propia |
| 8 | **Las tres salidas** | 6 | Linterna (Foco), Altar de Sangre, huida |
| 9 | **El Vestíbulo** | 6 | Hub, 6 puertas, runas, final de partida |
| 10 | **El contenido** | 9 | Regiones 2–6 y sus 6 guardianes |
| 11 | **El envoltorio** | 10 | Metajuego, guardado, audio, menús, exportación |

```
0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 ─┐
              ↑                ├→ 9 → 10 → 11
              └────── 8 ───────┘
```

---

## 3. Detalle por hito

### Hito 0 — Andamiaje
**Objetivo**: que el proyecto arranque.

| Entregable | Detalle |
|---|---|
| `Main.tscn` | Escena raíz con `WorldRoot`, `UILayer`, `AudioHosts` |
| `Boot` | Carga lo mínimo y pide la primera escena |
| `SceneRouter` (autoload) | Cambia de escena con cortina |
| Escena de prueba | Un `Node2D` con un rectángulo que se mueve, para comprobar el bucle |
| Input map | Las 11 acciones lógicas de `06` §6.1 (aunque no hagan nada todavía) |
| Capas de colisión | Las 10 capas de `06` §5, con nombre |

**Criterios de aceptación**
- [ ] F5 abre el juego sin errores ni warnings
- [ ] La escena de prueba se puede cambiar por otra sin tocar código
- [ ] El `SceneRouter` mantiene el `UILayer` vivo entre escenas
- [ ] `git status` limpio después de cada cambio

> **Trampa**: si el `UILayer` se destruye al cambiar de escena, el HUD "se reinicia" en
> cada transición. Ver `06` §2.

---

### Hito 1 — El escudero se mueve
**Objetivo**: que el control **se sienta bien**. Es el hito donde se decide si el
juego es jugable.

| Entregable | Detalle |
|---|---|
| `Player.tscn` | Árbol completo de `06` §3.1 |
| Estados | Idle, Move, Attack (3 pasos), Dash, Hurt |
| Combo | 3 golpes, ventana 0.65 s, buffer 0.12 s, daño ×1.00/×1.15/×1.55 |
| Dash | 620 px/s, 0.16 s, 0.75 s de cooldown, i-frames 0.22 s |
| Hurtbox | Area2D con `monitorable` que se desactiva en i-frames |
| Apuntado | Ratón + stick derecho, con auto-aim suave |
| Feedback mínimo | Flash blanco + knockback + números de daño (**sin hitstop todavía**) |

**Criterios de aceptación**
- [ ] El combo se encadena de forma fiable: 3 pulsaciones = 3 golpes, sin perder el 3º
- [ ] El dash da i-frames **perceptibles** (flash visible en el frame de invuln)
- [ ] El dash **cancela** la recuperación de un ataque
- [ ] Se puede apuntar con ratón y con stick sin que uno anule al otro de forma rara
- [ ] El jugador no "se pega" a las paredes (colisión suave)
- [ ] **Test de los ojos cerrados**: un tester sabe cuándo ha conectado un golpe

> **Trampa**: el combo se rompe si hay **dos dueños** del estado de combo (el estado de
> ataque y un Timer). Ver `06` §8.4.

---

### Hito 2 — El primer enemigo
**Objetivo**: que exista un ciclo de combate real.

| Entregable | Detalle |
|---|---|
| `EnemyBase.tscn` | Árbol de `06` §3.2 |
| `Hostigador` | 30 HP, 140 px/s, 8 de daño, flanquea al atacar el jugador |
| Estados enemigos | Idle, Chase, Windup, Attack, Hurt, Dead |
| Telegraph | 0.35 s en carmesí + forma en el suelo + sonido |
| `EnemyData_Hostigador.tres` | Todos los stats **en el .tres**, no en el código |
| Daño mutuo | Jugador → enemigo y enemigo → jugador, con knockback en ambos sentidos |

**Criterios de aceptación**
- [ ] El enemigo **telegraph antes de golpear**, siempre, sin excepción
- [ ] El golpe del enemigo **se puede esquivar con dash**
- [ ] El jugador **no puede morir en cadena** por 1 solo enemigo (i-frames post-daño)
- [ ] Los stats del enemigo se cambian **editando el `.tres`**, sin tocar `.gd`
- [ ] El enemigo no se solapa con otros enemigos (separación)

> **Trampa**: si el enemigo usa `body_entered` contra el cuerpo del jugador, los
> i-frames no lo detienen. Ver `06` §5.1 y §8.7.

---

### Hito 3 — El juice ⭐
**Objetivo**: **que el combate se sienta bien**. Es el hito más importante del
proyecto y el que más se salta la gente.

| Entregable | Detalle |
|---|---|
| `JuiceManager` (autoload) | **Único dueño de `Engine.time_scale`**, con contador de congelamientos apilados |
| Hitstop | 0.045 s en 3er golpe y crítico; 0.055 s en muerte |
| Flash blanco | 1 frame en el enemigo al recibir daño; 0.08 s en el jugador |
| Screen shake | Amortiguado exponencial, direccional, con intensidad configurable |
| Números de daño | Flotantes, con variante grande/dorada para crítico |
| Partículas | Impacto, muerte, dash, pasos |
| Zoom de cámara | +3.5% en remate, +5% en crítico |
| Slow-mo de muerte | 1.2 s a `time_scale` 0.25 |

**Criterios de aceptación**
- [ ] Los **20 efectos P0** de `05` §2 están implementados
- [ ] **No hay dos efectos que congelen el tiempo a la vez** (test: pegar a 2 enemigos
      en el mismo frame → el tiempo seRestore una sola vez)
- [ ] El cooldown del dash **no se desincroniza** durante el hitstop
- [ ] El HUD **no se congela** durante el hitstop
- [ ] Con el shake al 0% el combate sigue siendo legible
- [ ] Un tester externo dice "esto se siente bien" sin que se le explique nada

> **Trampa principal del proyecto**: `Engine.time_scale` no es reentrante y frena los
> `Timer`. Ver `06` §8.1. Si el dash "se atasca" después de un hitstop, el bug está aquí.

---

### Hito 4 — La build
**Objetivo**: que subir de nivel **importe**.

| Entregable | Detalle |
|---|---|
| `GameManager` (autoload) | Nivel, esencia, atributos, puntos disponibles |
| `BalanceDB.tres` | **Todos** los números de `03` |
| 5 atributos | Asignación en caliente con teclas 1–5, **sin pausa** |
| Techos blandos | 8 puntos por atributo, con el efecto reducido después |
| HUD | HP, pociones, barra de alarma, barra de XP, muescas de atributo |
| Atribuição en mando | LB/RB + D-Pad Arriba |
| `Atributos` (system) | Calcula los valores finales (daño, velocidad, etc.) |

**Criterios de aceptación**
- [ ] Asignar un punto se aplica **en el siguiente golpe**, sin reiniciar la acción
- [ ] Los 5 atributos tienen un **efecto observable** sin consultar la UI
- [ ] El techo blando funciona: 15 puntos en Fuerza **no** dan ×2.2 de daño
- [ ] Todos los números vienen del `.tres` — `grep` de números mágicos en `scripts/`
      no devuelve nada relevante
- [ ] El HUD no tapa la zona de juego (padding correcto en 16:9 y en Steam Deck 16:10)

---

### Hito 5 — El dilema ⭐
**Objetivo**: que exista **la pregunta del juego**.

| Entregable | Detalle |
|---|---|
| `Campamento.tscn` | Enemigos + `HitoCeniza` + punto de reanimación |
| `CampSpawner` | Genera el campamento según `RegionData_*.tres` |
| Sistema de alarma | +1 por reanimación, con la tabla de `03` §2.2 |
| Hito de Ceniza | Se pisa → reanima → +1 alarma |
| Cuota de almas | Contador, forja de la Llave Rúnica, aviso en el HUD |
| Reanimación por región | Alerta carmesí + sonido de alarma |
| Enmigos reanimados | **Tinte carmesí distinguible** sin mirar el HUD |

**Criterios de aceptación**
- [ ] Un enemigo reanimado **se distingue a simple vista** de uno normal
- [ ] La alarma sube **solo** cuando el jugador lo decide (nunca por reloj)
- [ ] El jugador puede **ver** la subida de alarma (barra + flash + sonido)
- [ ] El hito de ceniza **invita** a pulsarlo (pulso visible al acercarse)
- [ ] Limpiar un campamento **deja** un hito; el hito **se consume** al reanimar
- [ ] El test de 5 minutos: el jugador **sabe decir** por qué no fue a la puerta

> **Trampa**: si la alarma sube por tiempo, el juego se convierte en un castigo en vez
> de una decisión. Ver `03` §2.3.

---

### Hito 6 — La puerta y el jefe
**Objetivo**: cerrar el ciclo de la región.

| Entregable | Detalle |
|---|---|
| `PuertaGuardián.tscn` | Puerta con runa, estado bloqueada/abierta |
| `BossBase.tscn` + `PatternRunner` | Máquina de patrones con telegraph/hitbox/recarga/cast |
| `Vorgath.tscn` | 3 patrones de `04` §3.2 + Fase 2 |
| Barra de jefe | En el HUD, aparece con tween, con nombre y fase |
| Muerte y reintento | El jugador vuelve a la puerta con la llave **intacta** |
| Victoria de región | Cierre de partida (por ahora: al hub) |
| Audio de la runa | 1 frase de Vorbath al entrar |

**Criterios de aceptación**
- [ ] La runa de la puerta es **legible** y dice la tragedia de ese guardián
- [ ] Cada patrón de Vorgath tiene **cast ≥ 0.7 s** (ventana de castigo)
- [ ] Todos los ataques son **esquivables con dash**
- [ ] La barra de jefe **no tapa** la zona de juego
- [ ] Morir contra el jefe **no** quita la llave ni reinicia la región
- [ ] Tras morir, el jugador puede reintentar **sin volver a farmear desde cero**

---

### Hito 7 — Las mutaciones
**Objetivo**: que la build tenga **identidad**.

| Entregable | Detalle |
|---|---|
| Pool de 9 mutaciones | Las 9 de `03` §7.1 |
| Oferta de 3 | Reglas de `03` §7.2 (nunca 3 de la misma categoría) |
| Selector | UI rápida, **pausa local** (no el juego entero) |
| 3 animaciones de ataque propias | El Soldier del pack Tiny RPG ya las tiene |
| Silueta de cada mutación | Tajo Gemelo = onda; Estocada = alcance ×2.2; Filo Letal = bleed + hitstop largo |
| Test de ciego | El jugador **siente** la diferencia sin leer números |

**Criterios de aceptación**
- [ ] Las 3 animaciones de ataque son **distintas** entre sí (no fallback)
- [ ] El jugador reconoce su build **con los ojos cerrados**
- [ ] Ninguna mutación es "solo +10% de daño"
- [ ] El selector no ofrece 3 de la misma categoría
- [ ] Las mutaciones se acumulan (no se sustituyen)

---

### Hito 8 — Las tres salidas
**Objetivo**: que la escasez de curas sea **tensión**, no muro (riesgo R1).

| Entregable | Detalle |
|---|---|
| `Linterna` + Foco de Ceniza | 100% de capacidad, empuja, destruye proyectiles, 0.5 s de invuln |
| `AltarDeSangre.tscn` | 1 punto de atributo → 1 poción, **con el coste exacto visible** |
| Coste del Altar | +8% HP al guardián por cada sacrificio |
| HUD de la Linterna | Anillo de capacidad alrededor del HP |
| Huir | La salida de emergencia (dejar la región) |
| 4 salidas distintas | Poción / Foco / Altar / Huir, cada una con su coste |

**Criterios de aceptación**
- [ ] El Altar **muestra exactamente** qué se va a perder antes de confirmar
- [ ] El Altar es **imposible de usar** sin puntos de atributo (no hay soft-lock)
- [ ] El Foco **no hace daño** (no se puede farmear con él)
- [ ] El guardián **refleja** los sacrificios (+8% HP)
- [ ] Hay **siempre** al menos una salida disponible en el peor caso

---

### Hito 9 — El Vestíbulo
**Objetivo**: la estructura de la partida.

| Entregable | Detalle |
|---|---|
| `Hub.tscn` | Vestíbulo con las 6 puertas |
| 6 puertas | Con runa, estado (cerrada/abierta/vencida) y estandarte |
| Estandartes | El del capitán, con la línea de juramento |
| Progreso visible | Estandarte cortado = guardián vencido |
| Run de las 6 puertas | Elige el orden |
| Fin de partida | Victoria y derrota con pantalla de stats |
| Decisión de run | **Resolver la pregunta abierta #1 del índice** (run larga vs corta) |

**Criterios de aceptación**
- [ ] Las 6 puertas son **distintas entre sí** (runas distintas, aspecto distinto)
- [ ] El jugador sabe **cuál** es su objetivo siguiente sin leer texto
- [ ] El hub **no** tiene enemigos y es un sitio tranquilo
- [ ] La pantalla de fin muestra stats útiles (tiempo, muertes, alarma máx, build)

---

### Hito 10 — El contenido
**Objetivo**: las 6 regiones.

| Entregable | Detalle |
|---|---|
| Regiones 2–6 | Layout y ambientación de `04` §2 |
| Guardianes 2–6 | Las hojas de patrón de `04` §3.3–3.7 |
| Élites por región | Las 6 variantes de `03` §9.3 |
| 9 mutaciones implementadas | (si no se hicieron en el 7) |
| Runas y objetos | 4 objetos por región, 6 runas, 1 frase por guardián |
| tileset por región | 6 variantes (con `Terrain 16x16` como base) |

**Criterios de aceptación**
- [ ] Cada región **cambia algo mecánico**, no solo el color
- [ ] Cada guardián **introduce un verbo nuevo**
- [ ] La dificultad sube de forma **gradual y legible**
- [ ] Ningún guardián se siente como "el anterior pero con más vida"

---

### Hito 11 — El envoltorio
**Objetivo**: que el juego esté **terminado**.

| Entregable | Detalle |
|---|---|
| Metajuego | Ceniza, "Memoria" del hub, desbloqueos |
| Guardado | Ceniza, progreso, puertas, opciones. `user://` |
| Audio completo | 6 pistas + hub + menú, y el SFX de `05` §8 |
| Menú de pausa | Opciones, accesibilidad, remapeo, abandonar |
| Opciones de accesibilidad | Las 9 de `05` §9 |
| 3 finales | Final A, B y C (el C es opcional) |
| Exportación | Windows, Linux, Steam Deck; **web** si da tiempo |
| Créditos | Licencias de los packs (obligatorio) |

**Criterios de aceptación**
- [ ] Guardar y cargar no pierde progreso
- [ ] Las opciones de accesibilidad se aplican **en caliente**
- [ ] El juego es jugable **solo con mando**, de principio a fin
- [ ] 60 fps estables en Steam Deck (1280×800)
- [ ] Los créditos están en el juego, no solo en el repo

---

## 4. Qué NO entra en el MVP

| Excluido | Motivo |
|---|---|
| Regiones 2–6 | El MVP es **una** región completa, no 6 medias |
| Los 6 guardianes | 1 guardián (Vorgath) valida el sistema |
| Las 9 mutaciones | 1 (Tajo Gemelo) + las otras 8 cuando el loop esté afinado |
| Metajuego, guardado | No hay nada que guardar aún |
| Audio completo | SFXPlaceholder antes que música mala |
| Web export | Al final, si da tiempo |
| Final C | Requiere permitir "rendirse" |
| Armas alternativas | Ver `09` §1 |

---

## 5. Hitos de riesgo

| Riesgo | Hito | Señal de alarma | Plan B |
|---|---|---|---|
| El hitstop no funciona | 3 | El dash se atasca tras conectar | `time_scale` con contador manual de congelamientos activos |
| El combate no se lee | 2-3 | Los testers mueren sin ver la telegraph | Subir duraciones de telegraph, añadir forma en el suelo |
| La alarma no se entiende | 5 | Los testers no saben por qué estánREWINDING | Tinte carmesí + sonido dedicado + tooltip |
| El dash no "salva" | 1 | Los testers no lo usan | i-frames más largas + flash más visible |
| El juego es demasiado fácil | 6 | Mueren 0 veces contra Vorgath | Subir HP/daño del jefe; **no** bajar la telegraph |
| El juego es demasiado frustrante | 6 | Mueren 8+ veces contra Vorgath | Bajar daño del jefe o dar 1 poción extra |

---

## 6. Definición de "hecho" (para cualquier hito)

Un hito está cerrado cuando:

- [ ] Se puede **jugar** de principio a fin (no "compila")
- [ ] Los **criterios de aceptación** del hito están todos marcados
- [ ] No hay **errores ni warnings** en la consola
- [ ] Funciona con **teclado y mando**
- [ ] Los cambios están **committeados** con un mensaje que dice qué cambió
- [ ] El **changelog** del doc afectado está actualizado
- [ ] Un tester que no ha visto el código **entiende** qué ha cambiado

---

## 7. Changelog

- **2026-12-02** — Creado. 12 hitos (0–11) con entregables y criterios de aceptación
  observables; vista de overview con dependencias; qué NO entra en el MVP; 6 hitos de
  riesgo con plan B; definición de "hecho".
- **2026-12-02** — Decisión: los hitos 3 (juice) y 5 (dilema) están marcados con ⭐
  porque son los que más se saltan y los que más deciden si el juego funciona.
- **2026-12-02** — El hito 9 incluye explícitamente la **resolución de la pregunta
  abierta #1** (run larga vs run corta) porque esa decisión cambia el hub, el
  `GameManager` y el diseño de guardado.

---

*Ver también: `01-GDD.md`, `03-SISTEMAS-Y-BALANCE.md`, `06-GUIA-DE-IMPLEMENTACION.md`, `08-CHECKLISTS-Y-QA.md`*
