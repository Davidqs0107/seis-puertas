# 06 — Guía de Implementación (en prosa)

> Puente entre el diseño y el código. **Aquí no hay GDScript**: hay decisiones de
> estructura, responsabilidades, orden de construcción y trampas del motor.
> Si necesitas el código, eso es trabajo de implementación, no de este set de docs.

Motor: **Godot 4.7** · Renderer: **GL Compatibility** · Física 2D: Godot Physics 2D
(Jolt queda configurado solo para 3D y es irrelevante aquí).

---

## 1. Arquitectura de carpetas

### 1.1 El árbol

```
seis-puertas/
├── project.godot              # Godot 4.7 · GL Compatibility
├── icon.svg
├── .editorconfig / .gitattributes / .gitignore
├── README.md                  # este archivo
│
├── addons/                    # plugins de terceros (GUT, Dialogue Manager, etc.)
│
├── assets/                    # FUENTES originales. Godot las importa.
│   ├── source/                # editables (.aseprite .psd .blend) — tiene .gdignore
│   ├── sprites/
│   │   ├── player/            # escudero: idle, walk, attack 1-3, dash, hurt
│   │   ├── enemies/           # hostigador, escudero, acólito (y sus élites)
│   │   ├── bosses/            # los 6 guardianes
│   │   ├── props/             # altares, hitos de ceniza, puertas, cajas
│   │   └── vfx/               # partículas, destellos, ondas de choque
│   ├── tilesets/              # terreno por región
│   ├── ui/                    # iconos, barras, botones, tipografía
│   ├── audio/
│   │   ├── music/             # 1 pista por región + hub + menú
│   │   ├── sfx/               # hoja de efectos del juego
│   │   └── voice/             # frases de guardián (si hay voz)
│   ├── fonts/
│   └── packs/                 # packs de terceros, verbatim + atribución
│
├── scenes/                    # .tscn
│   ├── global/                # Main, Boot, MenúPausa, GameOver, Credenciales
│   ├── player/                # Player.tscn y variantes
│   ├── enemies/
│   │   ├── base/              # EnemyBase.tscn (instanciable)
│   │   └── elite/             # variantes de élite por región
│   ├── bosses/                # BossBase.tscn + 1 escena por guardián
│   ├── regions/               # 1 escena por región (6) + la arena del guardián
│   ├── props/                 # Campamento, AltarDeSangre, HitoCeniza, Puerta
│   ├── ui/                    # HUD, AsignadorAtributos, SelectorMutación, BarraJefe
│   └── fx/                    # Telegraph, Hitbox, NumeroDaño, Partículas
│
├── scripts/                   # .gd
│   ├── autoload/              # un archivo por autoload
│   ├── player/
│   │   └── states/            # Idle, Move, Attack, Dash, Hurt
│   ├── enemies/
│   │   └── states/            # Idle, Chase, Windup, Attack, Hurt, Dead
│   ├── bosses/                # lógica de patrón por guardián
│   ├── systems/               # CampSpawner, AlarmaRegion, SistemaDaño, Atributos
│   │                          # Mutaciones, LinternaCeniza, CofreDeAlmas
│   ├── ui/                    # controladores de HUD
│   └── util/                  # helpers (tweening, dirección, formato de números)
│
├── resources/                 # .tres — DATOS editables sin tocar código
│   ├── balance/               # BalanceDB.tres + tablas por región
│   ├── enemies/               # EnemyData_<tipo>.tres (stats, IA, drops)
│   ├── bosses/                # BossData_<nombre>.tres
│   ├── regions/               # RegionData_<region>.tres (cuota, alarma, camps)
│   └── ui/                    # temas, colores de atributo
│
├── tests/                     # scripts de prueba (unitarios y de humo)
├── tools/                     # utilidades del REPO (no se exportan al juego)
│
└── documentos/                # ESTE set de diseño. Fuente de verdad.
```

### 1.2 Qué va en cada carpeta (y qué no)

| Carpeta | Contiene | **Nunca** contiene |
|---|---|---|
| `assets/` | Archivos originales que Godot **importa** (png, wav, ogg, ttf, svg) | Scripts, escenas, datos de balance |
| `assets/source/` | Editables (`.aseprite`, `.psd`, `.blend`) | Nada importable — lleva `.gdignore` para que Godot no intente importarlo |
| `assets/packs/` | Packs de terceros **verbatim** + su licencia | Archivos editados: cualquier cambio va a `assets/sprites/...` |
| `scenes/` | `.tscn` | Lógica: un `.tscn` es composición, no comportamiento |
| `scripts/` | `.gd` | Referencias a rutas absolutas de escenas; se usan `preload`/`load` por `res://` |
| `resources/` | `.tres` (datos) | Comportamiento: un `.tres` configura, no decide |
| `tools/` | Scripts de repo (importar arte, generar atlas, chequear assets) | Nada que el juego ejecute en runtime |
| `documentos/` | Los 10 docs de diseño | Nada ejecutable |

### 1.3 Reglas de oro

1. **Separar `scenes/` de `scripts/`** — evita el lío de "un .tscn con 200 líneas de
   lógica embebida". Toda lógica vive en `.gd`.
2. **`resources/` es donde se ajusta el balance.** Si un número se cambia, se cambia
   el `.tres`, no el código. Es la diferencia entre "el juego es difícil" y "el juego es
   difícil porque alguien hardcodeó 0.75".
3. **Los datos del enemigo son un recurso, no una clase.** `EnemyData_*.tres` describe
   stats, IA y drops; `EnemyBase.tscn` es la única escena que consume ese recurso.
   Así, crear "Escudero corrupto con 15% más HP" es **duplicar un `.tres`**, no una
   escena.
4. **Ninguna ruta `res://` profunda.** Nada por debajo de 4 niveles desde la raíz.
   Godot 4 maneja rutas largas, pero las rutas profundas se rompen al mover carpetas
   y ensucian el autocompletado.
5. **Nada de rutas absolutas de Windows en el código.** Todo es `res://`.
6. **`.gitkeep` en carpetas vacías** para que git las conserve. Se pueden borrar
   cuando la carpeta tenga contenido real.

### 1.4 Decisión: por qué `scenes/` y `scripts/` separados

La alternativa habitual es **por feature** (`res://enemies/Hostigador/` con escena,
script y datos juntos). Se descarta a propósito aquí porque:

- El proyecto tiene **muchos más scripts que escenas**: los datos de balance son
  `.tres`, no escenas, y se agrupan distinto.
- El GDD define la arquitectura por **sistema** (autoloads de datos, juice, input),
  no por feature. Separar por tipo hace que esas responsabilidades se lean de un
  vistazo.
- Con 6 regiones × (script + escena + datos + tileset), el cruce por feature genera
  24 carpetas de un archivo cada una.

> Si en algún momento un feature tiene **más de 6 archivos** y se nota perdido,
> se revisa. La regla no es sagrada.

---

## 2. Escena raíz: `Main.tscn`

```
Main (Node)                          ← punto de entrada, se autobloquea al inicio
├── BootLoader (Node)                ← carga lo mínimo y pide la primera escena
├── WorldRoot (Node)                 ← contiene la escena activa (región o hub)
│   └── <Region.tscn o Hub.tscn>     ← instanciada en runtime
├── UILayer (CanvasLayer)            ← HUD y menús, por encima del mundo
│   └── <HUD.tscn>
├── SceneRouterHost (Node)           ← punto de anclaje del autoload SceneRouter
└── AudioHosts (Node)                ← pools de AudioStreamPlayer
```

**Responsabilidades y límites:**

- `Main` **no** contiene lógica de juego. Solo enruta.
- `WorldRoot` se vacía al cambiar de escena (los enemigos, campamentos y bosses son
  hijos de la región, no del Main: así mueren con ella).
- `UILayer` **sobrevive** a los cambios de escena: el HUD del hub es otro HUD, pero
  la capa no se destruye.
- Nada de `process` en `Main`. Si un autoload necesita actuar por frame, lo hace él.

> **Trampa de orden**: si `Main` se bloquea y el juego va al menú, cuidado con
> `get_tree().paused`. Los menús se gestionan con un `CanvasLayer` propio y
> `process_mode = ALWAYS` para que sigan respondiendo con el juego pausado.

---

## 3. Escenas modulares

### 3.1 `Player.tscn` (`scenes/player/`)

```
Player (CharacterBody2D)             ← movimiento, colisión con el mundo
├── Sprite (AnimatedSprite2D)        ← el escudero; flip_h según dirección
│   └── (material con flash)         ← destello blanco al recibir daño
├── CollisionShape (CollisionShape2D)← cuerpo físico (pies)
├── AimPivot (Node2D)                ← rota hacia el objetivo de apuntado
│   ├── DirectionIndicator (Sprite2D)← arco sutil que muestra hacia dónde mira
│   └── SwordHitbox (Area2D)         ← el área de daño; monitoring OFF por defecto
│       └── CollisionShape (Shape2D) ← polígono de corte (no rectángulo)
├── Hurtbox (Area2D)                 ← recibe daño; monitorable = true
│   └── CollisionShape (CollisionShape2D)
├── Lantern (PointLight2D)           ← la Linterna de Ceniza (luz + radio)
├── StateMachine (Node)              ← máquina de estados del jugador
│   ├── Idle / Move / Attack / Dash / Hurt  (escenas, una por estado)
└── Stats (Node)                     ← wrapper de los atributos + mutaciones
```

**Decisiones:**

- El **cuerpo** (`CollisionShape`) y la **hurtbox** son cosas distintas. El cuerpo
  empuja y choca con el mundo; la hurtbox recibe daño. Si se fusionan, los i-frames
  no funcionan (ver §7).
- `SwordHitbox` es un **polígono** (wedge), no una caja: el corte de una espada corta
  debe **fallar** si apuntas mal. La caja hace que el juego se sienta "pegajoso".
- El **estado vive en escenas hijas**, no en un switch dentro de un script. Motivo:
  un estado con su propio `.tscn` se puede testear y ajustar en isolation.
- `DirectionIndicator` es un feedback **no diegético**: el jugador necesita saber a
  dónde mira aunque el sprite no se gire.

### 3.2 `EnemyBase.tscn` (`scenes/enemies/base/`)

```
EnemyBase (CharacterBody2D)          ← clase base; NUNCA se instancia directamente
├── Sprite (AnimatedSprite2D)
├── CollisionShape (CollisionShape2D)
├── Hurtbox (Area2D)
├── Hitbox (Area2D)                  ← área de daño; monitoring = false por defecto
├── Telegraph (Node2D)               ← línea/rojo que anuncia el golpe
│   └── (Line2D o Sprite2D)
├── StateMachine (Node)
│   └── Idle / Chase / Windup / Attack / Hurt / Dead
└── Data (Node)                      ← lee EnemyData_*.tres y aplica stats
```

- `Windup` es **obligatorio** en todos los enemigos: es el estado que dura la
  telegrafía. Sin ese estado, no hay telegraph, y sin telegraph el juego es injusto
  (ver §8, telemetría).
- El `tint` carmesí de los enemigos reanimados se aplica en `Data`, no en la escena.

### 3.3 `BossBase.tscn` (`scenes/bosses/`)

```
BossBase (CharacterBody2D)
├── Sprite (AnimatedSprite2D)
├── CollisionShape / Hurtbox / Hitbox
├── Telegraph (Node2D)
├── PatternRunner (Node)             ← ejecuta la hoja de patrón del guardián
├── PhaseController (Node)           ← fases, transiciones, cambio de color de aura
└── HealthBarAnchor (Marker2D)       ← de dónde sale la barra de jefe
```

Cada guardián tiene su escena (`Vorgath.tscn`…) que **añade** lo específico
(cristales de Bram, los clones de Kaelen) **sin tocar** `BossBase`.

### 3.4 Escenas de región (`scenes/regions/`)

```
Region01_Bosque (Node2D)             ← una por región; instanciada en runtime
├── Environment (Node2D)
│   ├── CanvasModulate               ← oscurecimiento ambiental (la luz es recurso)
│   ├── LightOccluder2D / PointLight2D  ← antorchas, la linterna, la niebla
│   └── WorldEnvironment             ← ambiente de color, niebla, post-proceso
├── Ground (TileMapLayer)            ← terreno (Godot 4.3+: TileMapLayer, no TileMap)
├── Decor (TileMapLayer)             ← props, flora, huesos
├── Collision (StaticBody2D)         ← muros y obstáculos sólidos
├── Camps (Node2D)                   ← los campamentos (se generan aquí)
│   └── Camp_01 (Campamento.tscn)    ← instanciado, con su enemigoSpawnPoints
├── Props (Node2D)                   ← AltarDeSangre, HitoCeniza, Cofre de almas
├── PlayerSpawn (Marker2D)
├── BossGate (Node2D)                ← la puerta del guardián (bloqueada/abierta)
└── BossArena (Node2D)               ← zona de invocación del guardián
```

- **`TileMapLayer` y no `TileMap`**: Godot 4.3+ deprecó `TileMap` a favor de
  `TileMapLayer`, que además permite **varias capas con la misma celda** y better
  performance. No usar `TileMap`.
- El `BossGate` **no** es una puerta física: es un **Area2D + un script de estado**
  que sabe si está cerrada por cuota o abierta. La geometría la pone el TileMap.
- Los campamentos se **instancian en runtime** desde `Campamento.tscn` con la
  composición definida en `RegionData_*.tres` (ver §6).

### 3.5 Props (`scenes/props/`)

| Escena | Qué es | Nota |
|---|---|---|
| `Campamento.tscn` | Grupo de enemigos + punto de reanimación | Tiene un `HitoCeniza` que aparece al limpiarlo |
| `HitoCeniza.tscn` | El rastro que deja un campamento limpio | Es el **botón de reanimación** del jugador |
| `AltarDeSangre.tscn` | Cura a cambio de un punto de atributo | Muestra el coste exacto antes de confirmar |
| `PuertaGuardián.tscn` | La puerta con la runa grabada | 6 variantes de runa |
| `CofreDeAlmas.tscn` | Recolectable de almas | Retroalimentación visual del contador de cuota |

### 3.6 HUD (`scenes/ui/`)

```
HUD (CanvasLayer)
├── HealthBar (con barra de HP + número de pociones)
├── AlarmBar (barra de alarma, color carmesí, con el número)
├── XPBar (esencia, fina, bajo la barra de HP)
├── AttributeBar (5 muescas, 1-5, muestra el punto de atributo disponible)
├── BossHealthBar (oculta fuera de combate, aparece con tween)
├── MutationToast (selector de 1 de 3, pausa local)
└── Toasts (log de eventos: "Nivel 6", "+1 Alma", "Alarma 3")
```

- El HUD **solo lee** de `GameManager` y **solo escribe** a través de señales. Nunca
  calcula balance.
- La **barra de alarma** es el elemento más importante del HUD: es el que convierte
  un número invisible en una **decisión** (Pilar 1). Debe ser grande y tener
  feedback audiovisual al subir.

---

## 4. Autoloads (singletons)

| Autoload | Responsabilidad | **Lo que NO debe vivir ahí** |
|---|---|---|
| **BalanceDB** | Leer **todos** los números del juego (de `resources/balance/`) | Estado mutable, decisiones, referencias a nodos |
| **GameManager** | Estado de la run: nivel, almas, esencia, alarma, pociones, mutaciones, atributos. Señales de cambio | `_process`, nodos de escena, input |
| **JuiceManager** | **Único dueño de `Engine.time_scale`**. Hitstop, screen shake, flash de pantalla, números de daño | Decidir *qué* efecto se aplica (eso lo decide el combate) |
| **AudioDirector** | Buses, música por región, SFX con prioridad y límite de voces | Lógica de combate, estado de run |
| **SceneRouter** | Cambiar de escena con cortina; mantener el HUD vivo | Estado de run, decisiones de juego |
| **SaveManager** | Persistencia: Ceniza, desbloqueos, progreso, ajustes | Nada temporal |

### 4.1 Reglas de los autoloads

1. **Un autoload no guarda referencias a nodos de la escena actual.** Si necesita
   hablar con el jugador, se suscribe a la señal de `GameManager` o busca el nodo en
   el árbol actual **en el momento** en que lo necesita.
2. **Un autoload no tiene `_process`** salvo `GameManager` (que emite señales de
   "la alarma cambió") y `JuiceManager` (que aplica el decaimiento del shake).
3. **El hitstop se pide, no se hace.** El combate dice "pido un congelamiento de
   45 ms"; `JuiceManager` decide si lo concede (y si ya hay uno activo, lo apila).
   Ver §7.
4. **Autoload ≠ singleton de datos.** `BalanceDB` solo lee. Si algún sistema
   necesita *cambiar* un número en runtime, ese cambio va a `GameManager`.

---

## 5. Capas de colisión

| Bit | Nombre | Qué va en esta capa |
|---|---|---|
| 1 | `world` | Suelo, muros, props sólidos |
| 2 | `player` | El cuerpo del jugador (`CharacterBody2D`) |
| 3 | `enemy` | Cuerpos de enemigos y jefes |
| 4 | `player_hitbox` | `SwordHitbox` del jugador |
| 5 | `enemy_hitbox` | Hitboxes de daño de enemigos (la telegraph no) |
| 6 | `player_hurtbox` | `Hurtbox` del jugador |
| 7 | `enemy_hurtbox` | Hurtboxes de enemigos |
| 8 | `interactable` | Altares, hitos de ceniza, puertas, cofres, pickups |
| 9 | `projectile` | Proyectiles enemigos y del jugador |
| 10 | `trigger` | Zonas de alarma, telegrafías, arenas |

### 5.1 La regla que hace funcionar los i-frames

> **Toda detección de daño es `Area2D` contra `Area2D`, y siempre en la misma
> dirección: el que ATACA tiene el `hitbox`, el que RECIBE tiene el `hurtbox`.**

- El `hitbox` escucha `area_entered` y busca hurtboxes.
- El `hurtbox` **nunca** busca hitboxes.
- El jugador se da i-frames **desactivando `monitorable` de su hurtbox**. Como nadie
  busca hurtboxes, los i-frames funcionan siempre.

**Por qué esto importa** (ver §7): si algún enemigo hace `body_entered` contra el
**cuerpo** del jugador, los i-frames no lo detienen → el dash deja de perdonar →
se rompe la promesa central del juego.

**Regla derivada**: la **capa `player` no la mask-ea nadie como objetivo de daño**.
Ningún sistema debe poder "golpear" al jugador a través de su `CharacterBody2D`.

---

## 6. Input map

### 6.1 Acciones lógicas (nunca teclas)

| Acción | Teclado | Mando | Notas |
|---|---|---|---|
| `move_left` / `move_right` / `move_up` / `move_down` | A/D/W/S | Stick izq. | Deadzone 0.15 |
| `aim_left` / `aim_right` / `aim_up` / `aim_down` | — (el ratón apunta) | Stick der. | Auto-aim suave como fallback |
| `attack` | Clic izq. | A / RT | Combo de 3 |
| `dash` | Clic der. / Espacio | B / LT | Con i-frames |
| `heal` | Q | X / Cuadrado | Poción |
| `focus` | F | Y / Triángulo | Foco de Ceniza (Linterna) |
| `interact` | E | A contextual | Altar, hito de ceniza, puerta |
| `attr_1` … `attr_5` | 1 … 5 | — | Asignación directa |
| `attr_prev` / `attr_next` | Q/E | LB / RB | Selección en el selector |
| `attr_confirm` | Enter | D-Pad Arriba / A | Confirmar asignación |
| `menu_confirm` / `menu_cancel` | Enter / Esc | A / B | Navegación de UI |
| `pause` | Esc | Start | Menú de pausa |

### 6.2 Detección de dispositivo

- Un flag **`last_input_device`** (`keyboard` / `gamepad`) que se actualiza con cada
  evento de input. **Nunca** se decide por el modo de ventana.
- Cuando el último input fue de teclado/ratón → el HUD muestra keycaps.
  Cuando fue de mando → el HUD muestra iconos de botón.
  Es un detalle pequeño que comunica "este juego está pensado para el Deck".

### 6.3 Apuntado

- Stick derecho → apuntado por stick.
- Ratón → apuntado por cursor.
- **Regla**: si el jugador mueve el stick derecho, el ratón deja de mandar, y al
 viceversa. El "último dispositivo" decide, no "ambos a la vez".
- Auto-aim suave: cuando no hay puntero activo (mando), el apuntado se ajusta
  ligeramente hacia el enemigo más cercano dentro de un cono de ~35°. Nunca engancha
  solo: **el jugador debe poder fallar a propósito**.

---

## 7. Dónde viven los datos

| Dato | Dónde | Formato | Editable en caliente |
|---|---|---|---|
| Todos los números de balance | `resources/balance/BalanceDB.tres` | `Resource` con campos tipados | Sí |
| Curva de nivel y XP | `resources/balance/` | `Resource` | Sí |
| Tabla de alarma | `resources/balance/` | `Resource` | Sí |
| Stats de un enemigo | `resources/enemies/EnemyData_<tipo>.tres` | `Resource` | Sí |
| Datos de un guardián | `resources/bosses/BossData_<nombre>.tres` | `Resource` | Sí |
| Datos de una región | `resources/regions/RegionData_<region>.tres` | `Resource` | Sí |
| Composición de un campamento | dentro de `RegionData` | Array | Sí |
| Colors de atributo / temas | `resources/ui/` | `Theme` | Sí |

### 7.1 `BalanceDB` — el único lugar con números

- Todos los valores de `03-SISTEMAS-Y-BALANCE.md` se transcriben **una vez** aquí.
- Si un número está **hardcodeado en un `.gd`**, es un bug: se saca de `BalanceDB`.
- El doc de balance y el `.tres` deben coincidir. Cuando cambies uno, cambias el otro
  en el mismo commit.

### 7.2 `EnemyData` — un `.tres` por arquetipo

Campos que debe tener: nombre, vida, velocidad, daño, tiempo de telegrafía, tiempo de
ataque, tiempo de recuperación, color de reanimación, esencias que da, almas que da,
radio de detección, peso de aparición, y **variantes** (élite, etc.).

Con eso, "Hostigador de Patrulla" y "Hostigador Élite del Pantano" son **el mismo
`.tscn` con dos `.tres` distintos**. Eso es lo que hace que crear contenido sea
barato.

---

## 8. Trampas de Godot 4 (a evitar)

> Todas estas trampas aparecen en el GDScript de referencia que trae el GDD v1.
> Cada una **rompe una promesa del diseño**, así que están enlazadas a la garantía.

### 8.1 Hitstop con `Engine.time_scale` global → el hitstop se come a sí mismo

**Síntoma**: `Engine.time_scale = 0.05`, `await` de un timer, y luego `Engine.time_scale = 1.0`.

**Por qué rompe**: `time_scale` es **global y no reentrante**. Dos impactos solapados
→ el primero en terminar restaura 1.0 mientras el segundo aún quiere congelar. Peor:
`time_scale` **frena los `Timer` del juego**, así que el cooldown del dash se
desincroniza de su propia animación y el dash se "atrasa" justo cuando el jugador
lo necesita.

**Cómo debe quedar**: `JuiceManager` es el **único dueño** de `time_scale`. Lleva un
contador de congelamientos activos y solo restaura cuando el último termina. Nadie
más toca `time_scale`.

**Detalle de tiempos**: el timer de espera debe ser **en tiempo real** (ignorando
`time_scale`) con la duración **completa**, o escalado con la duración **sin**
escalar. Nunca ambas compensaciones a la vez.

### 8.2 Ventana de hitbox en ratios → el tercer golpe pega más veces

**Síntoma**: `hitbox_start_ratio = 0.25` / `hitbox_end_ratio = 0.65` sobre la duración
del golpe.

**Por qué rompe**: el tercer golpe dura más ⇒ su ventana activa dura **más en tiempo
real** ⇒ el remate pega más veces que el golpe 1. Y tocar la duración de un golpe
desplaza el timing de los otros tres.

**Cómo debe quedar**: ventanas activas en **segundos, constantes por golpe**
(por ejemplo 0.09 s para los tres). El diseño "el 3er golpe lanza una onda" depende
de que el timing sea **idéntico** entre golpes.

### 8.3 Estados por nombre de nodo → renombrar rompe el combate en silencio

**Síntoma**: `transition_to("DashState")` y `current_state_name != "DashState"`.

**Por qué rompe**: renombrar el nodo en el editor rompe el combate **sin error**: el
estado nunca se alcanza. Es un bug invisible hasta que el jugador lo nota.

**Cómo debe quedar**: cada estado es una **clase propia** (`class_name`) y las
transiciones usan **referencias tipadas** (enum o clase), no cadenas de nombres de
nodo.

### 8.4 Ownership duplicado del combo → el orden de ejecución decide el resultado

**Síntoma**: `combo_step` lo resetean el estado de ataque **al salir** y **también** un
`Timer` de combo.

**Por qué rompe**: dos dueños del mismo estado; según el orden de los frames, el
combo 3 se encadena o no. Bug de timing intermitente, el peor tipo.

**Cómo debe quedar**: **un solo dueño**. Recomendado: el `Timer` decide la expiración
y el estado de ataque **solo lee** el valor.

### 8.5 Detección de ratón por modo de ventana → el ratón deja de funcionar

**Síntoma**: `if DisplayServer.window_get_mode() != WINDOW_MODE_EXCLUSIVE_FULLSCREEN`.

**Por qué rompe**: en ventana *borderless* (el modo normal) el ratón sigue activo y
el código **deja de apuntar con él**.

**Cómo debe quedar**: un flag `last_input_device` que se actualiza con cada
`InputEvent`.

### 8.6 `get_last_mouse_screen_velocity()` → no detecta "apuntando"

**Síntoma**: usarlo para saber si el jugador está moviendo el ratón.

**Por qué rompe**: es un **pico** de velocidad del frame anterior: salta con cualquier
tirón y es **cero** en movimiento lento continuo. El jugador que mueve el ratón
despacio no puede apuntar.

**Cómo debe quedar**: comparar la posición del ratón con la del frame anterior, o usar
el flag de dispositivo.

### 8.7 Daño por `Area2D` contra `body` → los i-frames no existen

**Síntoma**: el enemigo hace `body_entered` / `overlap` contra el **cuerpo** del
jugador.

**Por qué rompe**: los i-frames desactivan `monitoring` y `monitorable` de la
**hurtbox**. Eso no afecta al `CharacterBody2D`. El resultado: **el dash no perdona**,
que es la promesa central del juego ("todo es esquivable con dash").

**Cómo debe quedar**: ver §5.1. Una sola dirección de detección en todo el juego.

### 8.8 Fallback silencioso de animación → las mutaciones no se notan

**Síntoma**: si no existe `attack_3`, se juega `attack`.

**Por qué rompe**: el pilar "cada mutación cambia **la silueta** del combo" necesita
tres animaciones distintas. Con fallback, los tres golpes se ven iguales y las
mutaciones **solo** se notan en los números → es exactamente el fallo R2 del GDD.

**Cómo debe quedar**: los tres golpes tienen animaciones propias y **el juego no
funciona sin ellas**. Si falta una, es un error visible, no un sustituto.

### 8.9 `Vitalidad` que solo sube el techo → el jugador no se cura

**Síntoma**: `max_hp` sube pero el HP actual no se ajusta.

**Por qué rompe**: el jugador ve su barra de HP **crecer llena**, que parece un
regalo, cuando en realidad es una **mentira visual**. Y la poción se vuelve inútil.

**Cómo debe quedar**: el doc de balance debe decidir si el punto de vitalidad **cura**
o solo **sube el techo**, y el código hace exactamente eso. **Decisión pendiente**:
recomendación → **cura el mismo importe que sube el techo** (más %), porque el
jugador necesita sentir el punto de Vitalidad *inmediatamente*.

### 8.10 `await` en el hitstop y cambio de escena → el timer reanuda una escena muerta

**Síntoma**: `await get_tree().create_timer(...).timeout` y, mientras espera, el jugador
cambia de escena.

**Por qué rompe**: al volver, el código sigue y escribe en un nodo que ya no existe,
o restaura `time_scale` a 1.0 **después** de que otro sistema lo haya vuelto a bajar.

**Cómo debe quedar**: `JuiceManager` cancela los congelamientos pendientes al cambiar
de escena, y el `await` comprueba que sigue siendo válido.

### 8.11 `Engine.time_scale` y la UI

**Síntoma**: el HUD (o el menú de pausa) se congela con el hitstop.

**Por qué rompe**: si el `CanvasLayer` del HUD hereda el `time_scale` del árbol, la
barra de HP se congela 45 ms en cada impacto. Molesto y se percibe como "el juego
se traba".

**Cómo debe quedar**: el HUD en `process_mode = ALWAYS` (o `PROCESS_MODE_ALWAYS` en el
`CanvasLayer`) para que la UI siga a **60 fps reales** mientras el mundo se congela.

### 8.12 Y-sort en 2D con `TileMapLayer`

**Síntoma**: el jugador se dibuja "detrás" de un prop o de un enemigo.

**Por qué rompe**: en 2D top-down el orden de dibujo **es** la profundidad. Sin Y-sort
correcto, el juego se ve roto aunque la lógica esté bien.

**Cómo debe quedar**: `y_sort_enabled` en los contenedores de entidades, y los props
con altura deben ir en una capa propia con su propia regla de orden.

---

## 9. Orden de construcción

El orden importa: **cada paso se puede jugar**. No se construye el sistema de
progresión antes de tener algo que sentir.

| # | Paso | Qué demuestra | Depende de |
|---|---|---|---|
| 0 | `Main.tscn` + `Boot` + un rectángulo que se mueve | El proyecto abre y el bucle de escenas funciona | — |
| 1 | `Player` completo: mover, dash con i-frames, combo de 3 | El **game feel base** | 0 |
| 2 | `EnemyBase` + 1 enemy (hostigador) + daño + knockback | El combate existe | 1 |
| 3 | **Todo el juice**: hitstop, flash, shake, números de daño, knockback | El juego *se siente* bien con **1 solo enemigo** | 2 |
| 4 | Atributos + HUD + asignación en caliente | La build empieza a importar | 3 |
| 5 | `Campamento` + reanimación + alarma + cuota | El **dilema central** existe | 4 |
| 6 | `Puerta` + `BossBase` + Vorgath (2 patrones) | El ciclo de la región cierra | 5 |
| 7 | **Mutaciones** (las 9, con sus animaciones) | La build tiene identidad | 6 |
| 8 | `Linterna` + Foco de Ceniza + `Altar` de Sangre | Las tres salidas de emergencia | 6 |
| 9 | Hub + las 6 puertas + runa | La estructura de la partida | 6 |
| 10 | Regiones 2–6 + sus 6 guardianes | El contenido | 9 |
| 11 | Metajuego + guardado + audio + menús | El juego está "terminado" | 10 |

**Regla dura**: el paso 3 (juice) **no se puede atrasar**. Un juego con 6 regiones y
sin hitstop es un juego que no se puede jugar. Y un juego con feel solo se prueba
con **un** enemigo, no al final.

---

## 10. Inventario de assets disponibles

### 10.1 Pack Tiny RPG 01 — Soldado y Orco
`assets/packs/tiny-rpg-01-soldier-orc/`

Sprites de **100×100**, separados por animación, en dos variantes (`with shadows` y
sin sombra). **Usar las de "with shadows"** (el juego necesita sombra proyectada en
top-down).

| Personaje | Animaciones disponibles | Uso asignado |
|---|---|---|
| Soldier | Idle, Walk, Attack01/02/03, Hurt, Death | **El escudero (jugador)** |
| Orc | Idle, Walk, Attack01/02, Hurt, Death | **Hostigador** / **Escudero corrupto** |
| Arrow01 (32×32 y 100×100) | — | **Proyectil del Acólito** |

> El Soldier tiene **3 animaciones de ataque**: encaja con el combo de 3 golpes y con
> la mutación "3er golpe = onda". Es la elección correcta para el jugador.

### 10.2 Pack Tiny RPG 02 — Demon y Blood Monster
`assets/packs/tiny-rpg-02-demon-blood/`

| Personaje | Animaciones | Uso asignado |
|---|---|---|
| Demon_A | Idle, Walk, Attack01/02, Hurt, Death | **Acólito Canalizador** / élites |
| Blood Monster_A | Idle, Walk, Attack01/02, Hurt, Death | **Élites** de las regiones 2–6 |

### 10.3 Pixel Adventure 1
`assets/packs/pixel-adventure-1/Free/`

| Carpeta | Contenido útil | Uso asignado |
|---|---|---|
| `Terrain/` | `Terrain (16x16).png` — tileset de 16×16 | **Terreno de las 6 regiones** |
| `Background/` | 6 fondos por color | Fondos de las regiones |
| `Traps/` | Pinchos, sierras, fuego, roca, plataformas | **Hazards** (p. ej. el fuego del Pantano) |
| `Items/` | Cajas, frutas, checkpoints | Props, cofres de almas |
| `Main Characters/` | 4 personajes con 7 animaciones | Personajes de relleno / NPC del hub |
| `Menu/` | Botones, 50 números, texto 8×10 (negro y blanco) | **UI base** |
| `Other/` | `Shadow.png`, `Dust Particle.png`, `Confetti` | **VFX**: sombra y polvo |

### 10.4 Lo que **NO** hay y hay que producir

| Falta | Impacto | Prioridad |
|---|---|---|
| **Sprites de los 6 guardianes** | Bloquea las 6 regiones | Alta (post-MVP) |
| **Hoja de tiles por región** (6) | Las regiones se ven iguales | Media — se puede reusar `Terrain` con tint |
| **Aura de reanimación** (carmesí) | El Pilar 1 se rompe si no se distingue | **Alta** — es un shader o un modulate |
| **Onda cortante** (mutación Tajo Gemelo) | Sin ella, la mutación no tiene silueta | **Alta** |
| **Estela de ceniza** (Foco) | El Foco no se lee | Media |
| **Barra de jefe** | Sin ella, el boss fight pierde tensión | Alta |
| **Música** (6 + hub) | El juego suena plano (riesgo R7) | Media |
| **Fuente con acentos** | Texto feo | Baja |

### 10.5 Regla de atribución
Los packs son **gratuitos pero con licencia**. Antes de publicar, dejar el aviso de
licencia de cada pack en `assets/packs/CREDITOS.md` (o en la pantalla de créditos del
juego). Esto es obligación legal, no opcional.

---

## 11. Changelog

- **2026-12-02** — Creado con el árbol de carpetas definitivo del proyecto.
  Decisiones fijadas: `scenes/` y `scripts/` separados por tipo (no por feature);
  `resources/` para todo el balance editable en caliente; `assets/source/` con
  `.gdignore`; `assets/packs/` para los packs de terceros verbatim.
- **2026-12-02** — Se fijó el **motor 4.7 con renderer GL Compatibility** (elegido
  por Steam Deck y web). Nota: `TileMapLayer` y no `TileMap` (deprecado en 4.3+).
- **2026-12-02** — Regla de colisión fijada: **una sola dirección de detección**
  (`hitbox` → `hurtbox`), porque los i-frames son la promesa central del juego.
- **2026-12-02** — Se documentan **12 trampas de Godot 4** con el síntoma exacto del
  GDScript de referencia, cada una enlazada a la garantía de diseño que rompe.
  La más importante: `Engine.time_scale` no es reentrante y frena los `Timer`.
- **2026-12-02** — Inventario de assets: los 3 packs están ya dentro del proyecto.
  El Soldier (3 animaciones de ataque) encaja con el combo de 3 golpes.
- **2026-12-02** — Nota de versión: en Godot **4.4+** los archivos `.import` laterales
  **sí** contienen los ajustes de importación y **deben versionarse**. El
  `.gitignore` de la plantilla de Godot 4.7 lo hace bien; no añadir `*.import`.

---

*Ver también: `01-GDD.md`, `03-SISTEMAS-Y-BALANCE.md`, `07-ROADMAP.md`*
