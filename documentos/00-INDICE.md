# Las Seis Puertas — Centro de Documentación

> Proyecto: **Tiny Valor: Sixfold Oath** / **Las Seis Puertas**
> Motor objetivo: **Godot 4.7.2 stable** (GDScript), export a Windows / Linux / Steam Deck / Web
> Godot en esta máquina: portable en `H:\personal\juegostreejs\Godot_v4.7.2-stable_win64.exe\`

Este centro de documentación es la **fuente de verdad de diseño** del juego. Todo el
código (Godot) y todo el arte deben derivarse de lo que está aquí. Si el código y el
documento discrepan, es un bug: se arregla el código, no el documento (salvo que se
tome una decisión nueva, y entonces se actualiza este doc **primero**).

---

## Reglas de uso

1. **No se escribe código aquí.** Los documentos hablan de _qué_ es el juego y _por qué_.
   Los valores numéricos sí se documentan (son decisiones de diseño), pero no hay
   GDScript, ni shaders, ni snippets.
2. **Cada decisión tiene motivo.** Si algo cambia, se anota el porqué en el changelog
   del final del documento afectado.
3. **Los documentos son la verdad, el balance vive en un solo sitio.**
   Los números canónicos están en `03-SISTEMAS-Y-BALANCE.md`. Si un número aparece en
   dos sitios, manda ese.
4. **Los documentos son para pensar, no para contemplarse.** Si un documento no cambia
   una decisión concreta, sobra.

---

## Mapa de documentos

| #   | Documento                      | Qué resuelve                                                                                             |
| --- | ------------------------------ | -------------------------------------------------------------------------------------------------------- |
| 00  | `00-INDICE.md`                 | Este mapa, convenciones y changelog global.                                                              |
| 01  | `01-GDD.md`                    | Game Design Document pulido: visión, pilares, loop, alcance, no-objetivos.                               |
| 02  | `02-HISTORIA-Y-MUNDO.md`       | Narrativa: el Cisma del Sello, los Seis Guardianes como personajes, ambientación, tono.                  |
| 03  | `03-SISTEMAS-Y-BALANCE.md`     | Mecánicas profundas: alarma, curas, atributos, mutaciones, spawn, difficulty. Tabla canónica de números. |
| 04  | `04-REGION-Y-JEFES.md`         | Diseño de las 6 regiones y los patrones de los 6 jefes.                                                  |
| 05  | `05-GAME-FEEL-Y-JUICE.md`      | Dirección de "juice": hitstop, shake, flash, knockback, cámara, feedback.                                |
| 06  | `06-GUIA-DE-IMPLEMENTACION.md` | Cómo traducir el diseño a Godot 4: escenas, nodos, datos, flujo de escenas, pitfalls.                    |
| 07  | `07-ROADMAP.md`                | Hitos, orden de trabajo, criterios de aceptación, qué NO entra en el MVP.                                |
| 08  | `08-CHECKLISTS-Y-QA.md`        | Listas de verificación para probar el juego sin bugs ni "game feel" roto.                                |
| 09  | `09-BACKLOG-CREATIVO.md`       | Ideas que no entran en el MVP pero que ya están pensadas: armas, enemigos extra, eventos, variantes.     |

**Los 10 documentos existen.** El set está completo y es la fuente de verdad del
proyecto. El orden de lectura recomendado es 00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08.

---

## Convenciones

- **Nombre en pantalla**: "Tiny Valor: Sixfold Oath" (internacional) / "Las Seis Puertas" (español).
- **Nombre de proyecto en disco**: `seis-puertas` (kebab-case, ya establecido).
- **Tensión de diseño se llama "Riesgo"**: hay tres monedas distintas y no deben mezclarse
  en la mente del jugador → ver `03-SISTEMAS-Y-BALANCE.md` §1.
- **Región**: las 6 zonas jugables. **Puerta**: el umbral físico a la región. **Guardián**: el jefe.
- Números en tablas. Siempre.

### Glosario

| Término                | Significado                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Alma**               | Moneda de **cuota**. Cada muerte da almas. Al alcanzar la cuota se forja la Llave Rúnica.                                |
| **Esencia**            | Moneda de **nivel**. Absorberla sube de nivel → da 3 puntos de atributo. Nunca escasea.                                  |
| **Ceniza**             | Moneda de **metajuego**. Persiste entre partidas (se gasta en la Memoria del hub).                                       |
| **Alarma**             | Contador 0–10+ de tensión de la región. Sube **una vez por campamento reanimado**.                                       |
| **Campamento**         | Grupo de 5–12 enemigos. Es la unidad de spawn y de riesgo.                                                               |
| **Hito de Ceniza**     | Lo que deja un campamento limpio. **Pisarlo re anima el campamento** (+1 alarma).                                        |
| **Llave Rúnica**       | Se forja al cumplir la cuota de almas. Abre la puerta del guardián. **No se pierde al morir.**                           |
| **Linterna de Ceniza** | El farol del jugador. Se llena con la ceniza de los enemigos muertos y se gasta en el **Foco de Ceniza** (defensa pura). |
| **Foco de Ceniza**     | Burst defensivo: empuja enemigos, destruye proyectiles, da 0.5 s de invulnerabilidad. **No hace daño.**                  |
| **Altar de Sangre**    | Convierte **1 punto de atributo** en 1 poción. Cada sacrificio **+8% HP al guardián**.                                   |
| **Mutación**           | Elección de build cada 6 niveles. Cambia **la silueta** del combo, no solo sus números.                                  |
| **Reliquia**           | Recompensa permanente _dentro de la partida_ que da un guardián.                                                         |
| **Oath / Juramento**   | Una partida completa: las 6 puertas, en el orden que elija el jugador.                                                   |
| **Ecos**               | Meta-moneda entre partidas. Distinta de la Ceniza (que es intra-partida).                                                |

---

## Changelog global de decisiones

Formato: `AAAA-MM-DD — Decisión — Motivo`

- **2026-12-02** — Se crea el centro de docs y se fija el nombre de carpeta `seis-puertas` — El
  prototipo Phaser previo (`../tiny-valor`) ya existe como antecedente; se conserva intacto y
  esta carpeta arranca como proyecto **nativo Godot 4**, no como port.
- **2026-12-02** — La "Linterna de Ceniza" pasa de ser solo un asset de luz a ser **la
  mecánica de carga de la build** (poder así: ver `03` §4) — El GDD original la describía como
  herramienta narrativa pero sin función jugable; darle carga crea el vector de decisión
  "invierto en fuerza o en supervivencia" que faltaba.
- **2026-12-02** — Se decide que la **alarma de respawn sea regional y no global**, y que la
  escalada de un guardián sea por _número de campamentos reanimados_, no por tiempo — Esto
  hace la escalada **legible y preparable**: el jugador sabe exactamente cuánto está
  subiendo la apuesta.
- **2026-12-02** — Se fija la regla de **"curación estricta"**: no hay curas fuera de guardianes
  y altares de sangre. Se documenta el **dolor de esta regla** como riesgo conocido de diseño
  (§Riesgos en `01-GDD.md`).
- **2026-12-02** — Motor fijado: **Godot 4.7** con renderer **GL Compatibility** — GL Compatibility
  es el renderer con mejor compatibilidad para Steam Deck y web; para un 2D pixel art es la
  elección correcta. `TileMapLayer` (no `TileMap`, deprecado en 4.3+).
- **2026-12-02** — **Arquitectura de carpetas decidida**: `scenes/` y `scripts/` separados **por
  tipo** (no por feature), `resources/` para todo el balance editable en caliente,
  `assets/source/` con `.gdignore` para los editables, `assets/packs/` para los packs de
  terceros verbatim. Detalle y motivos en `06-GUIA-DE-IMPLEMENTACION.md` §1.
- **2026-12-02** — **Los 3 packs de arte compartido ya están dentro del proyecto** (`assets/packs/`).
  El Soldier del pack Tiny RPG 01 tiene **3 animaciones de ataque**, que encaja con el combo
  de 3 golpes y con la mutación "3er golpe = onda". Inventario con rutas exactas en `06` §10.
- **2026-12-02** — **Regla de colisión fijada**: toda detección de daño es `Area2D` contra `Area2D`
  en **una sola dirección** (`hitbox` → `hurtbox`). Si algún sistema golpea al jugador a través
  de su `CharacterBody2D`, los i-frames dejan de existir y el dash deja de perdonar → se rompe la
  promesa central del juego. Ver `06` §5.1.
- **2026-12-02** — Se documentan **12 trampas de Godot 4** (`06` §8) con el síntoma exacto del
  GDScript de referencia. La más crítica: `Engine.time_scale` **no es reentrante** y además frena
  los `Timer` del juego, desincronizando el cooldown del dash. La propiedad debe ser de un único
  `JuiceManager` con contador de congelamientos activos.
- **2026-12-02** — En Godot **4.4+** los archivos `.import` laterales **sí** contienen los ajustes
  de importación y **deben versionarse**. La plantilla de Godot 4.7 lo hace bien: **no** añadir
  `*.import` al `.gitignore`.
- **2026-12-02** — Se completan los documentos que faltaban: **04** (6 regiones + hojas de patrón
  de los 6 guardianes), **05** (presupuesto de juice: 20 efectos con duración y prioridad),
  **07** (roadmap de 12 hitos, 0–11, con entregables y criterios de aceptación observables) y
  **08** (17 checklists + las 12 trampas de Godot convertidas en casos de prueba). El set pasa
  de 6 a **10 documentos** — Con 4 huecos, el diseño se leía a medias; un doc que falta es una
  decisión que se está tomando sin querer.
- **2026-12-02** — Cada casilla de los checklists dice **CÓMO se comprueba**, no solo qué se
  comprueba — Una casilla sin método de prueba es una opinión, no una verificación.
- **2026-12-02** — El documento `03` se renombra de `03-sistemas-y-balance.md` a
  **`03-SISTEMAS-Y-BALANCE.md`** —
  Todos los docs del set usan mayúsculas salvo ese; un único nombre en minúsculas se lee como
  un descuido y rompe el orden visual del mapa.
- **2026-12-02** — **Godot 4.7.2 stable portable** confirmado en
  `H:\personal\juegostreejs\Godot_v4.7.2-stable_win64.exe\` (versión `4.7.2.stable.official`) —
  Godot **no está en el PATH**, así que la ruta absoluta y los comandos de apertura y ejecución
  quedan escritos en el `README.md` raíz. El editor se abre por ruta, no por `godot`.
- **2026-12-02** — Los hitos **3 (juice)** y **5 (dilema)** del roadmap quedan marcados como
  ⭐ — Son los dos que más se saltan al hacer un action-RPG y los que más deciden si el juego
  funciona. El hito 5 es donde nace la pregunta del juego.

---

## Preguntas abiertas que bloquean decisiones de diseño

Estas están pendientes y son las que más cambian el juego. Están marcadas con `[ABIERTO]`
en los documentos:

1. **¿La run es por región o continua por las 6 regiones?** Ahora mismo el GDD sugiere que la
   "alarma regional" y la "llave rúnica" son por región, lo que implica que puedes repetir
   una región. Falta decidir si las 6 regiones se encadenan en una run larga o si cada una es
   una run corta con meta-progresión entre ellas. →afecta a todo el `03` y `07`.
2. **¿Cuánto dura una run objetivo?** 15 min o 45 min? Cambia la profundidad de build vs.
   rejugabilidad y si la metajuego tiene peso.
3. **¿El jugador puede perder un punto de atributo de forma permanente en un Altar de Sangre?**
   Es una decisión _dura_ y muy buena con roguelite, pero exige que el jugador pueda
   _elegir_ a quién sacrifica y que la UI lo haga legible.
4. **¿El guardián 6 (Seraphiel) se unlockea al matar a los otros 5, o es la puerta inicial?**
   Cambia el orden de discovery del jugador.
5. **¿La "Llave Rúnica" se consume al entrar a la puerta del guardián o se conserva como
   coleccionable?** Afecta a si el jugador puede "farmear" una región por la llave.

---

_Documento siguiente: `01-GDD.md`_
