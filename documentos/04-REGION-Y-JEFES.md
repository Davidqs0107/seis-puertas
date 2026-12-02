# 04 — Regiones y Guardianes

> Diseño de las 6 zonas jugables y de los 6 jefes: layout, composición, peligros y
> **hojas de patrón** (telegrafía → golpe → castigo).
>
> Los números de enemigos, atributos y escalado viven en `03-SISTEMAS-Y-BALANCE.md`.
> Este documento define **qué ocurre**, no **cuánto**.

---

## 1. Cómo se lee una región

Toda región es un **conjunto de arenas** conectadas por pasillos. No hay mapa abierto:
el jugador avanza por una ruta con **una o dos bifurcaciones**, y esas bifurcaciones
son la única decisión de navegación de la región.

| Elemento | Significado |
|---|---|
| **Arena** | Espacio cerrado y legible. Es donde hay enemigos, o donde hay un guardián. |
| **Campamento** | Un grupo de enemigos dentro de una arena. Es la unidad de riesgo. |
| **Hito de Ceniza** | Lo que deja un campamento limpio. **Pisarlo lo reanima (+1 alarma).** |
| **Altar de Sangre** | Siempre en la **arena de entrada**, junto a la puerta. |
| **Puerta del Guardián** | Al fondo. Se abre al forjar la Llave Rúnica. |
| **Hito de ruta** | Punto de decisión: "puedo seguir al norte o al este". Ambos chemins llevan a la puerta, pero con distinta **composición de campamentos**. |

### 1.1 Reglas de estructura (inviolables)

1. **El Altar de Sangre está en la entrada.** El jugador ve su coste desde el segundo
   1. Nunca se esconde una salida de emergencia.
2. **La puerta del guardián se ve desde la primera arena.** Nunca hay que buscarla.
   El objetivo es visible; la duda es "¿entro ahora o no?".
3. **Ninguna arena es un pasillo de 10 segundos.** Cada arena tiene al menos un
   campamento o un riesgo, o una razón para mirar.
4. **El camino más corto tiene menos enemigos.** La ruta larga tiene más campamentos
   (más nivel, más alarma) pero es más corta en tiempo. Esa es la **decisión de
   ruta**, y es distinta de la decisión de "cazar más".
5. **Máximo 5 arenas + la del jefe** por región. Compactas y densas, no vastas.

---

## 2. Mapa de las 6 regiones

| # | Región | Guardián | Verbo que enseña | Ambiente | Arenas | Cuota |
|---|---|---|---|---|---|---|
| 1 | **Bosque Fronterizo** | Vorgath | **Golpear** | Niebla baja, árboles densos, verde grisáceo | 4 | 20 almas |
| 2 | **Pantano Tóxico** | Myrra | **Gestionar el espacio** | Ácido, charcos, verde fosforescente | 5 | 32 almas |
| 3 | **Ruinas del Viento** | Kaelen | **Identificar** | Cielo abierto, columnas, gris azulado | 5 | 48 almas |
| 4 | **Minas Profundas** | Bram | **Usar la estructura** | Vigas de madera, polvo, ocre | 5 | 68 almas |
| 5 | **Cripta Antigua** | Malakor | **Priorizar** | Sarcófagos, cera, rojo apagado | 5 | 92 almas |
| 6 | **Trono del Eclipse** | Seraphiel | **Reflejarse** | Negro total, una ventana, luna | 4 | 120 almas |

### 2.1 La curva de dificultad: qué sube y qué NO

Esto es lo más importante de la tabla. La dificultad **no** sube subiendo números.

| Parámetro | ¿Sube entre regiones? | Por qué |
|---|---|---|
| HP del enemigo | **Sí** (×1.35 por región) | Evita que el jugador se vuelva imparable |
| Daño del enemigo | **Sí** (×1.15 por región) | Mantiene la muerte relevante |
| **Velocidad del enemigo** | **NO** | Si sube, se pierde la lectura. Ya sube con la alarma |
| **Tiempo de telegrafía** | **NO** (siempre ≥ 0.35 s) | El juego es justo o no es nada |
| **Complejidad de patrón** | **Sí** | Un guardián nuevo = una idea nueva |
| **Nº de enemigos a la vez** | **No** (5–10, estable) | El límite de la pantalla top-down |
| **Densidad de arena** | **Sí** | Las regiones tardías son más apretadas |
| **Curación disponible** | **No** (sigue siendo 2 pociones) | La escasez es constante; el contexto cambia |
| **Daño de las curas** | **Sí** (con Vitalidad) | El jugador que invierte en supervivencia compensa |
| **Espacio para dodgear** | **SÍ, y es el recurso más valioso** | La región 2 quita espacio, la 4 lo usa, la 6 lo devuelve vacío |

> **Consecuencia**: un jugador que domina la región 1 no está listo para la 2, aunque
> tenga más nivel. No por los números, sino porque **el espacio dejó de caber**.

---

## 3. Las 6 regiones

### 3.1 Bosque Fronterizo — *Vorgath*
**Paleta:** verde grisáceo, niebla baja, luz de luna entre árboles.
**Música:** lenta, con un pulso grave cada 4 compases.

**Layout (4 arenas)**
```
ENTRADA ──► Arena 1 ──┬──► Arena 2 ──► Arena 3 ──► PUERTA
(Altar)                └──► Arena 2b (ruta corta, 1 elite)
```
- **Arena 1** — 5 hostigadores. Enseña el combo y el dash. Sin acólito.
- **Arena 2** — 6 enemigos (4 hostigadores + 1 escudero + 1 acólito). Primer escudero:
  hay que **flanquearlo**, no pegarle de frente.
- **Arena 2b (ruta corta)** — 3 enemigos + 1 élite. Menos nivel, menos alarma. Atajo.
- **Arena 3** — 7 enemigos + 1 élite. **Última antes de la puerta.**
- **Puerta** — runa: *"Sostuve la puerta del norte. Nadie vino."*

**Peligros:** ninguno. La región 1 **no tiene hazards**: todo el riesgo es enemigo.
**Enseña:** mover, golpear, esquivar, leer una telegrafía larga.

---

### 3.2 Pantano Tóxico — *Myrra*
**Paleta:** verde fosforescente sobre negro, vapor bajo.
**Música:** se estrecha. Menos instrumentos, más filtro.

**Layout (5 arenas)** — **aquí el espacio se encoge**
```
ENTRADA ──► Arena 1 ──► [PASILLO ESTRECHO] ──► Arena 2 ──► Arena 3
                                                          │
                        Arena 4 (charcos) ◄────────────────┤
                                                          ▼
                                                        PUERTA
```
- **Pasillo estrecho** (1.2 tiles de ancho): no cabe el dash en diagonal. **Primer
  momento donde el dash no resuelve.**
- **Arena 1** — 6 enemigos. Los charcos aparecen donde el jugador **estaba** hace 0.5 s
  (élite Errante).
- **Arena 2** — 7 enemigos + charcos permanentes en el suelo.
- **Arena 3** — 8 enemigos, 2 élites Errantes. **Los charcos cubren la mitad del suelo.**
- **Arena 4** — 9 enemigos + 1 Acólito Dominante (canalizador). Si no lo matas, el rayo
  barre la arena.
- **Arena 5 / Puerta** — runa: *"La cura era para mí. La bebí yo."*

**Peligros:** charcos de ácido persistentes (daño por tick) — **son telegrafiados con
0.8 s de burbujeo** antes de aparecer. Nunca hay charco sorpresa.

**Enseña:** **el espacio es un recurso.** El dash sigue funcionando, pero no en todas
direcciones.

---

### 3.3 Ruinas del Viento — *Kaelen*
**Paleta:** gris azulado, cielo muy visible, columnas altas.
**Música:** tempo alto, viento de fondo, sin percusión en la versión base.

**Layout (5 arenas)** — **espacio abierto, cero cobertura**
```
ENTRADA ──► Arena 1 ──► Arena 2 ──► Arena 3 ──► Arena 4 ──► PUERTA
                │           │           │
             (hitos)    (hitos)      (hitos)
```
- **Arena 1** — 7 enemigos. El primer **Hostigador Veloz** (teleporta cada 3 s).
- **Arena 2** — 8 enemigos, mezcla de rápidos y lentos.
- **Arena 3** — 8 enemigos + 2 élites Veloces. Aquí aparecen los **clones de Kaelen**
  como|Miniboss en miniatura (1 solo clon, se identifies o no).
- **Arena 4** — 9 enemigos. **Arena de esquinas**: hay columnas que rompen la línea de
  visión. Kaelen aparece y desaparece.
- **Puerta** — runa: *"Llego. Llego. Llego."*

**Peligros:** ninguno ambiental. El peligro es **no saber a quién golpeas**.

**Enseña:** **identificar el objetivo real.** Los clones muestran un número de daño
**gris** y no hacen ruido de impacto; el real hace ruido y brilla.

---

### 3.4 Minas Profundas — *Bram**
**Paleta:** ocre, madera, polvo en el aire, luz de antorchas.
**Música:** percusión metálica, tempo pesado.

**Layout (5 arenas)** — **la geometría es el mechanic**
```
ENTRADA ──► Arena 1 ──► Arena 2 ──► [VIGA CRUEBA] ──► Arena 3 ──► Arena 4 ──► PUERTA
```
- **Arena 1** — 8 enemigos, introducen el **Escudero Blindado** (no se le puede golpear
  de frente: hay que **flanquearlo**).
- **Arena 2** — 9 enemigos, primeras **vigas** (estructura que bloquea proyectiles).
- **Arena 3** — 10 enemigos. **Aquí se rompe el techo**: las vigas se rompen y los
  derrumbes empiezan a importar.
- **Arena 4** — 10 enemigos + 3 élites Blindados. **Arena depillars**: los enemigos
  se posicionan entre las columnas.
- **Puerta** — runa: *"El sello era piedra. Yo cavé."*

**Peligros:** **derrumbes telegrafiados** (1.2 s de aviso con polvo + grieta). Y
**vigas que se rompen**: un enemigo puede derribar una viga y cambiar la geometría
de la arena a mitad de combate.

**Enseña:** **el terreno es un arma.** El jugador que usa las columnas sobrevive; el
que corre en línea recta, no.

---

### 3.5 Cripta Antigua — *Malakor*
**Paleta:** rojo apagado, cera, hueso. **Sin sangre** (ver `02` §6).
**Música:** coro sin letra, campanas espaciadas.

**Layout (5 arenas)** — **prioridad**
```
ENTRADA ──► Arena 1 ──► Arena 2 ──► Arena 3 ──► Arena 4 ──► PUERTA
                │           │           │
             (altar)    (altar)     (altar)
```
- Cada arena tiene un **altar menor** con un **Acólito Dominante** que canaliza. Si
  no lo matas, el rayo barre la arena y los demás enemigos siguen golpeando.
- **Arena 1** — 9 enemigos, 1 Dominante.
- **Arena 2** — 9 + 2 Dominantes. **El jugador tiene que elegir** a quién mata primero.
- **Arena 3** — 9 + 3 Dominantes, y los Dominantes aparecen en **pares** (uno delante,
  otro detrás) para forzar una decisión de orden.
- **Arena 4** — 9 + 4 Dominantes. El Acólito canaliza el rayo **más rápido** (0.9 s).
- **Puerta** — runa: *"Los que levanté no saben por qué."*

**Peligros:** **rayo ritual** que barre la arena en línea (1.5 s de canalización
visible). Y los esqueletos de élite que persiguen.

**Enseña:** **a quién golpeas primero.** Esta es la región de la atención dividida.

---

### 3.6 Trono del Eclipse — *Seraphiel*
**Paleta:** negro casi absoluto, una sola ventana con luna fría.
**Música:** el tema de Seraphiel, con **una capa extra** por cada guardián ya derrotado.

**Layout (4 arenas)** — **el vacío**
```
ENTRADA ──► Arena 1 ──► Arena 2 ──► Arena 3 ──► [ESCALERA] ──► TRONO
```
- **Arenas enormes y vacías**. Pocos props. El silencio es el recurso: aquí el juego
  **cambia de tono** y el jugador lo nota.
- **Arena 1** — 10 enemigos, todos los arquetipos. **Guardián Menor** (0.6×) de cada
  tipo: es un "examen" de todo lo aprendido.
- **Arena 2** — 10 enemigos + 2 Guardián Menor. Aparecen **élites de las 5 regiones
  anteriores** (un veloz de la 3, un blindado de la 4, un dominante de la 5).
- **Arena 3** — 10 enemigos + 4 Guardián Menor. **La alarma puede haber subido mucho**
  aquí: es la última oportunidad de farmear.
- **Trono** — runa: *"Yo di la orden. Yo la pago."*

**Peligros:** todos los anteriores. El jefe es un compendio.

**Enseña:** **todo a la vez**. Y el espejo.

---

## 4. Hojas de patrón de los 6 guardianes

> Cada patrón tiene siempre: **telegrafía → golpe → castigo**. El castigo (la ventana
> donde el jefe queda expuesto) es lo que hace el combate justo y rítmico.
> Si un patrón no tiene castigo, es un patrón que **no se puede usar** en el MVP.

### 4.1 VORGATH — *el que enseña a esquivar*
**Vida:** 1200 · **Fases:** 2 (cambio al 55%)

| # | Patrón | Telegraph | Golpe | Recarga | Daño | **Castigo** |
|---|---|---|---|---|---|---|
| 1 | **Embestida** | 0.70 s (línea roja en el suelo + brillo en los ojos) | 0.25 s | 3.2 s | 22 | **1.4 s** de atasco al final |
| 2 | **Golpe sísmico** | 0.90 s (círculo que se llena) | 0.30 s | 5.5 s | 18 | **1.2 s** de respir��n |
| 3 | **Barrido** *(Fase 2)* | 0.60 s (arco de 180°) | 0.20 s | 2.6 s | 20 | **0.9 s** |

- **Fase 2**: los patrones se encadenan (embestida → barrido) y los tiempos −15%.
- **Regla de la arena**: espacio rectangular, 2 esquinas. **La embestida siempre deja al
  jugador contra una pared** → hay que usar el dash perpendicular, no a lo largo.

### 4.2 MYRRA — *la que enseña a gestionar el espacio*
**Vida:** 1600 · **Fases:** 2 (cambio al 60%)

| # | Patrón | Telegraph | Golpe | Recarga | Daño | **Castigo** |
|---|---|---|---|---|---|---|
| 1 | **Charco de ácido** | 0.80 s (burbujeo) | persistente 4 s | 4.5 s | 6/s | — (no es patrón) |
| 2 | **Invocación de enjambre** | 0.50 s | 3-4 hostigadores | 6.0 s | 0 | **1.0 s** tras invocar |
| 3 | **Ráfaga de esporas** | 1.00 s (8 marcadores) | radial | 7.0 s | 10 | **1.3 s** |
| 4 | **Charco doble** *(Fase 2)* | 0.80 s | 2 charcos + 1 charco detrás | 5.0 s | 6/s | — |

- **Fase 2**: los charcos aparecen **también detrás del jugador** (en la posición que
  tenía hace 0.5 s). Deja de haber "un sitio seguro".
- **Regla de la arena**: 6 charcos persistentes como máximo. Más que eso es ilegible.

### 4.3 KAELEN — *el que enseña a identificar*
**Vida:** 1800 · **Fases:** 2 (cambio al 50%)

| # | Patrón | Telegraph | Golpe | Recarga | Daño | **Castigo** |
|---|---|---|---|---|---|---|
| 1 | **Corte en abanico** | 0.60 s (3 arcos) | 0.20 s | 2.8 s | 16 | **0.7 s** |
| 2 | **Clones** | 0.30 s (polvo) | 3 clones (1 real) | 5.0 s | 0 | **1.2 s** (los clones no hacen daño) |
| 3 | **Ataque desde atrás** | 0.40 s (silueta detrás) | 0.15 s | 4.0 s | 20 | **0.8 s** |
| 4 | **Tormenta de cortes** *(Fase 2)* | 0.80 s (8 cortes) | 1.0 s | 9.0 s | 12/corte | **1.5 s** |

- **Identificador visual del real**: el real **deja polvo al moverse** y su sombra es
  densa. Los clones no tienen polvo y su sombra es transparente.
- **Identificador de audio**: el real emite un zumbido grave; los clones, nada.
- **Regla de la arena**: 5 columnas altas que cortan la línea de visión. Los clones se
  esconden detrás.

### 4.4 BRAM — *el que enseña a usar la estructura*
**Vida:** 2200 + **3 cristales de soporte (400 HP cada uno)** · **Fases:** 2 (cambio al 45%)

| # | Patrón | Telegraph | Golpe | Recarga | Daño | **Castigo** |
|---|---|---|---|---|---|---|
| 1 | **Tajo de picos** | 0.80 s (filas de pinchos) | 0.25 s | 4.0 s | 18 | **1.0 s** |
| 2 | **Derrumbe** | 1.20 s (grieta + polvo) | 0.40 s | 6.0 s | 26 | **1.3 s** |
| 3 | **Golpe de mazo** | 0.70 s (brazo que se levanta) | 0.30 s | 3.5 s | 24 | **1.6 s** (es el patrón más castigable) |
| 4 | **Todos a la vez** *(Fase 2)* | — | combo de 1-2-3 encadenado | 12 s | — | **1.8 s** |

- **Objetivo dual**: **romper los 3 cristales** antes de matarlo. Cada cristal roto:
  - le quita 200 HP a Bram,
  - **hace caer un derrumbe en la arena** (peligro + espacio),
  - y **reduce el radio de su barrido** un 20%.
- **Fase 2**: los cristales **se regeneran una vez** (a la mitad de vida) y Bram invierte
  los patrones.
- **Regla de la arena**: 4 pilares de piedra. **No se puede esquivar todo en línea
  recta**: hay que rotar alrededor de un pilar.

### 4.5 MALAKOR — *el que enseña a priorizar*
**Vida:** 2800 · **Fases:** 2 (cambio al 50%)

| # | Patrón | Telegraph | Golpe | Recarga | Daño | **Castigo** |
|---|---|---|---|---|---|---|
| 1 | **Invocación de esqueletos** | 1.00 s (círculo de invocación) | 3-4 esqueletos de élite | 7.0 s | 0 | **1.2 s** |
| 2 | **Rayo ritual** | 1.50 s (línea que carga) | 0.40 s (barrido) | 9.0 s | 28 | **1.5 s** |
| 3 | **Nova de almas** | 1.00 s (pulso) | radial 0.30 s | 8.0 s | 20 | **1.0 s** |
| 4 | **Canalización doble** *(Fase 2)* | 1.50 s | rayo + los esqueletos persiguen | 11 s | 28 | **1.8 s** |

- **Regla de la arena**: un **altar ritual en el centro**. El rayo **siempre** pasa por
  el altar → el altar es un refugio durante 0.4 s y un peligro el resto.
- **Los esqueletos de élite** tienen 60 HP y no mueren de un golpe. **Matar al Acólito
  Dominante CANCELA la canalización**: es la recompensa por la prioridad correcta.
- **Enseña**: en la fase 2, si el jugador no mata al Dominante, el rayo barre Y los
  esqueletos siguen. No hay "ignorar al caster".

### 4.6 SERAPHIEL — *el espejo*
**Vida:** 4000 · **Fases:** 3 (70% / 40%)

| # | Patrón | Telegraph | Golpe | Recarga | Daño | **Castigo** |
|---|---|---|---|---|---|---|
| 1 | **Combo especular** | 0.15 s (imita el golpe 1-2-3) | 0.18/0.18/0.26 s | 1.2 s | 24 | **1.0 s** |
| 2 | **Dash especular** | 0.10 s (silueta) | 0.16 s + i-frames | 0.75 s | 22 | **0.8 s** |
| 3 | **Lanza de sombra** *(Fase 2)* | 0.60 s (3 líneas) | 0.20 s | 3.5 s | 18 | **1.2 s** |
| 4 | **Juicio** *(Fase 3)* | 1.20 s | pantalla completa | 14 s | 30 | **2.0 s** |

- **Fase 2**: usa **dash con i-frames** → el jugador **no puede spamearlo con el dash**.
  Hay que leer la esquiva.
- **Fase 3**: el patrón "Juicio" es un **juicio del build del jugador**: si el jugador
  hizo many críticos, hay más proyectiles; si hizo mucho dash, hay más cortes. **Usa
  la build del jugador como arma** — pero **no sus mutaciones** (ver `02` §3.6).
- **Regla de la arena**: 1 escalón. Es la única arena con dos niveles: el piso donde
  empieza el jugador y el **trono** 1.5 m por encima. Subir al trono corta la
  telegrafía del dash (la pierde 0.15 s de reloj).
- **Fase 3 es el clímax**: la primera vez que el jugador ve al jefe **usar su propia
  build** contra él, el juego se para un segundo. Ese es el objetivo del jefe.

---

## 5. Checklist de legibilidad de un patrón

Antes de dar por bueno un patrón, debe pasar **todas** estas:

- [ ] ¿Tiene **color + forma + sonido**? (3 canales redundantes. Para accesibilidad:
      solo 2 son suficientes si uno es visual puro.)
- [ ] ¿El telegraph dura **≥ 0.35 s**? ¿Y ≥ 0.70 s si el área es grande?
- [ ] ¿Se puede **esquivar con dash**? Si no, ¿mata de un golpe o es telegrafiado
      1.2 s?
- [ ] ¿Hay un **castigo** de ≥ 0.7 s después?
- [ ] ¿El **dash del jugador** es la respuesta? Si la respuesta es "caminar", falla.
- [ ] ¿El patrón se puede **leer en el primer uso** sin haberlo visto antes?
- [ ] ¿Funciona en **cámara 16:9 a 960×540**? (Steam Deck.)
- [ ] ¿Es legible **con el HUD**? El HUD no puede tapar la telegrafía.

---

## 6. Changelog

- **2026-12-02** — Creado. 6 regiones con layout, composición, peligros y verbo propio.
  6 hojas de patrón de guardián con telegraph/ventana/castigo. Checklist de
  legibilidad de 8 puntos.
- **2026-12-02** — Fijada la **curva de dificultad**: sube HP y daño, **no** sube la
  velocidad ni se acorta la telegrafía. El recurso que más se encoge es el **espacio**
  para esquivar (región 2 → pasillo de 1.2 tiles).
- **2026-12-02** — Fijada la regla de estructura: **la puerta se ve desde la primera
  arena** y el **Altar de Sangre está en la entrada**. El objetivo es visible; la
  duda es si entrar ahora.
- **2026-12-02** — Cada guardián tiene **castigo** (ventana de castigo) en todos sus
  patrones. Sin castigo, el patrón no entra en el MVP.

---

*Ver también: `02-HISTORIA-Y-MUNDO.md`, `03-SISTEMAS-Y-BALANCE.md`, `05-GAME-FEEL-Y-JUICE.md`*
