# 08 — Checklists y QA

> Listas de verificación para comprobar que el juego **no está roto** y que el
> **game feel** no se ha estropeado.
>
> Estas listas son ejecutables: cada punto dice **cómo se comprueba**, no solo qué
> comprobar. Una casilla sin método de prueba no sirve.

---

## 1. Cómo usar este documento

- Cada hito del `07-ROADMAP.md` tiene su propia sección aquí.
- **Regla**: una casilla sin probar es una casilla sin marcar.
- Al final de cada hito, se pega el resultado en el commit o en el hilo de trabajo.
- Los **bugs recurrentes** (§10) se comprueban **siempre**, aunque el cambio no toque
  esa zona. Es donde se cuelan las regresiones.

---

## 2. Hito 0 — Andamiaje

- [ ] **F5 abre el juego** sin errores ni warnings en la consola
      → *Comprobación*: arrancar limpio y leer la consola de abajo arriba.
- [ ] **El cambio de escena funciona** sin tocar código
      → *Comprobación*: `SceneRouter` pide otra escena y el mundo se reconstruye.
- [ ] **El HUD sobrevive** al cambio de escena
      → *Comprobación*: un label en el `UILayer` sigue visible tras cambiar de escena.
      → *Si falla*: el `UILayer` es hijo de la escena y se destruye. Va en `Main`.
- [ ] Las **11 acciones** del input map existen
      → *Comprobación*: en el editor, Input Map lista todas y ninguna tiene error.
- [ ] Las **10 capas** de colisión existen y están nombradas
      → *Comprobación*: Project Settings → Layer Names, las 10 con nombre.

---

## 3. Hito 1 — El escudero se mueve

### 3.1 Movimiento
- [ ] El jugador se mueve en **las 8 direcciones** con la misma velocidad
      → *Comprobación*: comparar distancia recorrida en diagonal vs. recto. Debe ser igual.
- [ ] El jugador **no se pega** a las paredes al deslizarlas
      → *Comprobación*: correr en diagonal contra un muro.
- [ ] La velocidad base es **220 px/s**
      → *Comprobación*: medir 100 px con un cronómetro → 0.45 s ±0.02.

### 3.2 Combo
- [ ] 3 pulsaciones seguidas = **3 golpes**, y el 3º **no se pierde**
      → *Comprobación*: pulsar ataque 3 veces a 0.3 s de intervalo.
- [ ] Pulsar ataque **durante** la recuperación **encadena** (no se come el input)
      → *Comprobación*: pulsar a 0.15 s (dentro de la ventana de 0.65 s).
- [ ] Un ataque pulsado **fuera** de la ventana **no** encadena
      → *Comprobación*: pulsar, esperar 1 s, pulsar → empieza en el golpe 1.
- [ ] El **buffer** de 0.12 s funciona: pulsar un poco antes del final **no se pierde**
      → *Comprobación*: pulsar ataque 0.05 s antes de que termine el golpe actual.
- [ ] Los **3 timings son distintos**: 1 y 2 = 0.18 s, 3 = 0.26 s
      → *Comprobación*: medir en el editor con el log de frames.
- [ ] La **ventana de hitbox es la MISMA en los 3 golpes** (0.09 s / 0.11 s)
      → *Comprobación*: poner un enemigo con 1000 HP y contar hits por golpe.
      → *Si el 3º pega más*: la ventana está en ratio, no en segundos. Ver `06` §8.2.

### 3.3 Dash
- [ ] El dash dura **0.16 s** y travels **~99 px**
      → *Comprobación*: medir distancia en el editor.
- [ ] El dash **cancela** la recuperación de un ataque
      → *Comprobación*: atacar y pulsar dash a mitad del golpe.
- [ ] El dash tiene **cooldown de 0.75 s** visible
      → *Comprobación*: pulsar dash 2 veces seguidas; el 2º no debe funcionar.
- [ ] Las **i-frames de 0.22 s** son **perceptibles**
      → *Comprobación*: poner un enemigo que golpea cada 0.05 s y ver si el jugador
        recibe daño **exactamente 0 veces** durante un dash.
- [ ] El dash **se puede usar en las 8 direcciones**
      → *Comprobación*: dash arriba-abajo-izquierda-derecha.

### 3.4 Apuntado
- [ ] El ratón **apunta** sin necesidad de moverlo (dirección del cursor)
- [ ] El stick derecho **apunta** y tiene **auto-aim suave** en cono
- [ ] No hay **conflicto** entre ratón y stick (el último dispositivo manda)
- [ ] El **indicador de dirección** apunta al objetivo real
- [ ] El jugador puede **fallar a propósito** (el auto-aim no engancha solo)

### 3.5 Anti-regresión
- [ ] El cooldown del dash **no se desincroniza** tras un hitstop
      → *Si el dash "se atasca"*: el hitstop está frenando los `Timer`. Ver `06` §8.1.

---

## 4. Hito 2 — El primer enemigo

- [ ] El enemigo **telegrafía antes de golpear** (nunca golpea sin aviso)
- [ ] La telegraph dura **≥ 0.35 s**
- [ ] La telegraph se ve **desde el borde de la pantalla**
- [ ] La telegraph usa **color + forma + sonido**
- [ ] Todo ataque enemigo es **esquivable con dash**
- [ ] El jugador **no puede morir en cadena** por 1 solo enemigo
- [ ] Los enemigos **no se solapan** entre sí
- [ ] El enemigo **flanquea** cuando el jugador ataca a otro objetivo
- [ ] Los stats se cambian **editando el `.tres`**, sin tocar `.gd`
- [ ] El enemigo muere con flash + partículas + orbe de esencia

### 4.1 El bug de los i-frames (el más grave del juego)
- [ ] **Prueba de los 30 frames**: un enemigo golpea cada frame. Con el dash, el
      jugador recibe **0** daño durante las i-frames.
      → *Si recibe daño*: hay un sistema que golpea a través del `CharacterBody2D`
        en vez de la hurtbox. Ver `06` §5.1 y §8.7.

---

## 5. Hito 3 — El juice ⭐

> **Todos los P0 de `05` §2. Si uno falla, el hito no está cerrado.**

### 5.1 Impacto
- [ ] El **hitstop** se nota (≥ 3 frames perceptible)
- [ ] El hitstop ocurre **solo en el frame del impacto**, no en la anticipación
- [ ] El **flash blanco** del enemigo dura **1 frame** (no un tween)
- [ ] El **knockback** mueve al enemigo de forma visible
- [ ] El **número de daño** aparece en el punto exacto del impacto
- [ ] El crítico tiene **timbre distinto**, no solo más número

### 5.2 El bug del doble freeze (regresión más frecuente)
- [ ] Pegar a **2 enemigos en el mismo frame** → el tiempo se restaura **una sola vez**
- [ ] Un hitstop **durante** otro hitstop no restaura el `time_scale` antes de tiempo
      → *Si falla*: `JuiceManager` necesita un contador de congelamientos activos.
        Ver `06` §8.1.
- [ ] El **HUD no se congela** durante el hitstop
- [ ] El **cooldown del dash** no se desincroniza

### 5.3 Daño recibido
- [ ] Flash **rojo** en pantalla (no blanco)
- [ ] El jugador **pierde el control < 0.2 s**
- [ ] El knockback se aplica **solo en el primer frame** (no rebota)
- [ ] El sonido de "me han pegado" **canta** por encima del resto

### 5.4 Cámara
- [ ] El shake es **amortiguado**, no sinusoidal (no se siente "electrónico")
- [ ] El shake va en **dirección opuesta** al impacto
- [ ] El shake **nunca tapa** al enemigo
- [ ] Con shake al **0%** el juego sigue siendo legible
- [ ] La cámara tiene **look-ahead** (mira a donde vas)
- [ ] La cámara **no sale** de los límites de la región

### 5.5 Anti-juice
- [ ] **Nunca** hay shake + flash de pantalla + slow-mo a la vez
- [ ] Ningún efecto dura más de lo que dice `05` §2

---

## 6. Hito 4 — La build

- [ ] Asignar un punto se aplica **en el siguiente golpe**, sin reiniciar la acción
- [ ] La asignación **no pausa** el juego
- [ ] Los 5 atributos tienen un **efecto observable** sin mirar la UI
- [ ] El **techo blando** funciona (8 puntos por atributo)
- [ ] El HUD **no tapa** la zona de juego
- [ ] El HUD es legible en **16:9** y en **Steam Deck 16:10**
- [ ] Los números vienen del `.tres` (no hay constantes mágicas en `scripts/`)
- [ ] La asignación con **mando** funciona (LB/RB + D-Pad Arriba)

### 6.1 Coherencia documento ↔ datos
- [ ] Cada valor de `03-SISTEMAS-Y-BALANCE.md` está **en `BalanceDB.tres`**
- [ ] No hay valores en `BalanceDB.tres` que **no** estén en `03`
      → *Comprobación*: diff mental de las dos tablas, o un script que compare.

---

## 7. Hito 5 — El dilema ⭐

> Este hito es el que define el juego. Si esto falla, el juego es otro juego.

- [ ] Un enemigo reanimado **se distingue a simple vista** de uno normal
      → *Comprobación*: poner el juego en pausa y tapar el HUD. ¿Se distingue?
- [ ] La alarma **solo** sube por decisión del jugador (nunca por reloj)
- [ ] La subida de alarma tiene **barra + flash + sonido**
- [ ] El **hito de ceniza** pulsa cuando el jugador se acerca (invitación)
- [ ] Limpiar un campamento deja un hito; el hito **se consume** al reanimar
- [ ] El multiplicador de la alarma es el de `03` §2.2 (15% / 15% acumulativo)
- [ ] El tope de velocidad de enemigos es **×1.60**
- [ ] La cuota de la región es la de `03` §8
- [ ] La **Llave Rúnica** se forja al cumplir la cuota

### 7.1 La prueba de los 5 minutos
- [ ] Un tester que no conoce el juego puede, en 5 minutos, **explicar por qué no
      fue a la puerta** → *Si no puede*: el dilema no se está comunicando.

---

## 8. Hito 6 — La puerta y el jefe

- [ ] La **runa** de la puerta es legible y dice la tragedia de ese guardián
- [ ] La puerta está **visible** desde la primera arena
- [ ] Cada patrón tiene **cast ≥ 0.7 s** (ventana de castigo)
- [ ] Todos los ataques son **esquivable con dash**
- [ ] La telegraph mínima es **≥ 0.35 s**
- [ ] La barra de jefe **no tapa** la zona de juego
- [ ] La barra de jefe aparece con **tween** y muestra la fase
- [ ] Morer contra el jefe **no** quita la llave ni reinicia la región
- [ ] El reintento **no** obliga a farmear desde cero
- [ ] La frase de entrada del guardián se **oyer** (o se ve como texto)

### 8.1 El test de la ventana de castigo
- [ ] Después de **cada** patrón, el jefe está quieto **≥ 0.7 s**
      → *Si no*: el jefe es injusto. No es dificultad, es falta de espacio.

---

## 9. Hito 9 — El Vestíbulo

- [ ] Las 6 puertas son **distintas** (runa, aspecto, estado)
- [ ] El jugador sabe su objetivo siguiente **sin leer texto**
- [ ] El hub **no tiene enemigos**
- [ ] El estandarte del capitán **cortado** = guardián vencido
- [ ] La pantalla de fin muestra **stats útiles**
- [ ] El hub es un **sitio tranquilo** (sin música alta, sin tensión sonora)

---

## 10. Regresión: bugs recurrentes

> Comprobar **siempre**, aunque el cambio no toque la zona. Aquí se cuelan las
> regresiones.

| # | Prueba | Cómo | Si falla |
|---|---|---|---|
| R1 | **Doble freeze** | Pegar a 2 enemigos en el mismo frame | `JuiceManager` sin contador de congelamientos (`06` §8.1) |
| R2 | **Dash atascado** | Golpear y dashear a la vez | Hitstop frenando los `Timer` (`06` §8.1) |
| R3 | **i-frames rotos** | Enemigo golpeando cada frame durante un dash | Detección por `body` en vez de por hurtbox (`06` §5.1) |
| R4 | **Combo perdido** | 3 pulsaciones rápidas | Doble dueño del estado de combo (`06` §8.4) |
| R5 | **3er golpe pega más** | Enemigo con 1000 HP, contar hits por golpe | Ventana de hitbox en ratio (`06` §8.2) |
| R6 | **Ratón muerto** | Mover el ratón en ventana borderless | Detección por modo de ventana (`06` §8.5) |
| R7 | **Animación fallback** | Buscar `attack_3` en el árbol del jugador | Fallback silencioso a `attack` (`06` §8.8) |
| R8 | **Vitalidad que no cura** | Subir Vitalidad y ver el HP | `max_hp` sube sin curar (`06` §8.9) |
| R9 | **HUD congelado** | Mirar la barra de HP durante un hitstop | `process_mode` del `CanvasLayer` (`06` §8.11) |
| R10 | **Y-sort roto** | El jugador se dibuja detrás de un prop | `y_sort_enabled` en el contenedor (`06` §8.12) |
| R11 | **Timer resucitado** | Morir en una escena con hitstop pendiente | `await` sin comprobación de validez (`06` §8.10) |
| R12 | **Cambio de escena con freeze** | Cambiar de escena durante un hitstop | El freeze queda colgado y el `time_scale` no vuelve a 1.0 |

---

## 11. Mando y Steam Deck

- [ ] **Todo** el juego es jugable **solo con mando** (de principio a fin)
- [ ] El HUD **cambia** de keycaps a iconos de botón según el último dispositivo
- [ ] El **deadzone** del stick izquierdo es 0.15 (no produce deriva)
- [ ] El **auto-aim** está activo con mando y desactivado con ratón
- [ ] La **asignación de atributos** con LB/RB + D-Pad Arriba es fluida
- [ ] Los **menús** tienen navegación completa con D-Pad
- [ ] No hay ninguna acción **solo con teclado**
- [ ] El juego **se puede pausar** con el botón Start
- [ ] **60 fps estables** a 1280×800 (Steam Deck)
- [ ] El texto del HUD es **legible** a 1280×800 sin escalado raro

---

## 12. Accesibilidad

- [ ] Con **shake al 0%** el combate sigue siendo legible
- [ ] Con **flash de daño OFF** el juego sigue siendo jugable
- [ ] Con **hitstop OFF** el juego sigue siendo jugable
- [ ] El juego es jugable **sin color** (los patrones sustituyen a los colores)
- [ ] El modo **colorblind-safe** cambia la **forma**, no solo el color
- [ ] El **remapeo de teclas** funciona y se guarda
- [ ] El **tamaño de fuente** del HUD cambia de verdad
- [ ] Las opciones se guardan **fuera de la run** (no se borran al morir)

---

## 13. Rendimiento

- [ ] **60 fps** en la región más densa (con alarma alta)
- [ ] **Sin caídas** en el momento de la subida de nivel (muchos orbes a la vez)
- [ ] Los **números de daño** se reciclan (no se crean nodos sin límite)
- [ ] Las **partículas** tienen un límite por emitter
- [ ] El **hitstop** no degrada el rendimiento (es `time_scale`, no congelar el proceso)
- [ ] Cargar una región **no tarda más de 2 s**
- [ ] La memoria **no crece** al repetir el hub ↔ región 20 veces
      → *Comprobación*: entrar y salir de la región 20 veces y ver el uso de memoria.

---

## 14. Persistencia

- [ ] Guardar y cargar **no pierde** progreso
- [ ] Las opciones de accesibilidad **se guardan**
- [ ] Un guardado **corrupto** no cuelga el juego (fallback a valores por defecto)
- [ ] El guardado se escribe **de forma atómica** (no se corrompe al cerrar a mitad)
- [ ] El juego arranca bien **sin** un guardado previo

---

## 15. Assets y licencias

- [ ] Cada PNG importado tiene **filtro Nearest**
- [ ] Los `.import` están **versionados** (no ignorados por git)
- [ ] `assets/packs/CREDITOS.md` existe con la licencia de **cada** pack
- [ ] Los créditos están **en el juego**, no solo en el repo
- [ ] Ningún asset del juego tiene **marcas de agua** del pack original
- [ ] Los `.aseprite` originales están en `assets/source/` con `.gdignore`

---

## 16. Release

- [ ] El juego arranca en **una máquina limpia** (sin el editor)
- [ ] La exportación a **Windows** funciona
- [ ] La exportación a **Linux** funciona
- [ ] La exportación a **Steam Deck** funciona y va a 60 fps
- [ ] La exportación **web** (si entra) funciona
- [ ] El juego **no** deja archivos basura en el equipo del jugador
- [ ] La **primera partida** tarda < 10 s
- [ ] Hay un **créditos** y una **versión** en pantalla

---

## 17. Checklist de "el juego está listo para jugar"

La prueba final, de arriba abajo:

- [ ] Abres el juego y **entiendes** qué hacer sin que te lo expliquen
- [ ] En 10 minutos has **subido de nivel** y has **visto** una mutación
- [ ] Has **elegido** entre ir a la puerta y seguir cazando, y **sabes por qué**
- [ ] El combate es **divertido** (no solo funcional)
- [ ] Los 5 guardianes que has matado **se sentían distintos**
- [ ] Has muerto **al menos una vez** y has vuelto con ganas
- [ ] El final te ha hecho **querer** ver las otras 5 puertas

---

## 18. Changelog

- **2026-12-02** — Creado. Checklists por hito (0, 1, 2, 3, 4, 5, 6, 9) con **método de
  comprobación** en cada punto; 12 regresiones recurrentes con su causa; checklists de
  mando/Steam Deck, accesibilidad, rendimiento, persistencia, assets y release;
  checklist final de "el juego está listo para jugar".
- **2026-12-02** — Decisión: **cada casilla dice CÓMO se comprueba**, no solo qué.
  Una casilla sin método de prueba no sirve.
- **2026-12-02** — Los 12 bugs recurrentes de §10 se comprueban **siempre**, aunque
  el cambio no toque la zona. Es donde se cuelan las regresiones (sobre todo R1, el
  doble freeze, y R3, los i-frames rotos).

---

*Ver también: `05-GAME-FEEL-Y-JUICE.md`, `06-GUIA-DE-IMPLEMENTACION.md`, `07-ROADMAP.md`*
