# Sistemas y Balance — Tiny Valor: Sixfold Oath

> **Este es el documento canónico de números.** Si un valor aparece en otro documento y
> difiere, **manda este**. Cualquier cambio aquí requiere una nota al final con el motivo.

---

## 1. Las tres monedas (y por qué NO son una)

El error clásico del género es mezclar "subir de poder" con "seguir vivo". Aquí están
**separadas a propósito** para que el jugador tenga que elegir entre ellas.

| Moneda | Símbolo | Se obtiene | Se gasta en | Su scarcity |
|---|---|---|---|---|
| **Esencia** | ✦ | Matar enemigos (orbes magnéticos) | Subir de nivel → 3 puntos de atributo | Nunca escasea (si matas, sube) |
| **Almas** | ◆ | Matar enemigos (cuota de región) | Forjar la Llave Rúnica → abrir la Puerta | **Escasea por diseño** (cuota alta) |
| **Ceniza** | ▪ | Derrotar guardianes | Metajuego permanente (fuera de la run) | Solo fuera de run |

- **Esencia** = poder. Automática. El juego nunca te la quita.
- **Almas** = acceso. El recurso que decide *cuándo* peleas contra el jefe.
- **Ceniza** = metajuego. Persiste entre runs. Es el "no reset" del jugador.

> **Regla de diseño**: la **Linterna de Ceniza** (que es lo que convierte la corrupción en
> poder) es el único puente entre Alma y Esencia. Ver §4.

---

## 2. Sistema de alarma regional

### 2.1 Definición
La **alarma** es un contador entero 0→10+ que sube **una vez por cada campamento
reanimado**. No sube por tiempo, ni por muerte, ni por entrar a la región.

- Se reinicia a 0 al entrar a una región.
- **Es visible siempre** en el HUD, con su valor numérico.
- Cada reanimación sube +1 con un flash rojo de pantalla y un sonido corto.

### 2.2 Efectos (tabla canónica)
| Alarma | Daño enemigo | Velocidad enemigo | Extra en campamentos reanimados |
|---|---|---|---|
| 0 | ×1.00 | ×1.00 | — |
| 1 | ×1.15 | ×1.12 | — |
| 2 | ×1.30 | ×1.24 | +1 enemigo |
| 3 | ×1.45 | ×1.36 | — |
| 4 | ×1.60 | ×1.48 | +1 enemigo |
| 5 | ×1.75 | ×1.60 | — |
| 6 | ×1.90 | ×1.60 (tope) | +1 enemigo |
| 7 | ×2.05 | ×1.60 | — |
| 8 | ×2.20 | ×1.60 | +1 enemigo |
| 9 | ×2.35 | ×1.60 | — |
| 10+ | ×2.50 | ×1.60 | +1 enemigo cada 2 niveles |

- **Base**: +15% daño, +15% velocidad por reanimación (como en el GDD original).
- **Tope de velocidad en ×1.60**: por encima, los enemigos **superan al jugador** y el
  juego deja de ser legible. La velocidad **no** es una escalada infinita; el **daño** sí
  puede crecer (hasta ×2.5, y ahí se para de reanimar: la región ya es un infierno).
- **La reanimación es visible**: los enemigos reanimados tienen un **tinte carmesí**
  sutil y un aura más densa. El jugador debe **poder distinguir** un enemigo normal de
  uno reanimado sin leer el HUD. Esto es **Pilar 1**.

### 2.3 Cuándo se reaniman los campamentos
- Un campamento tiene **3–5 enemigos**. Al limpiarlo, el campamento queda "muerto" con un
  **hito de ceniza** en el suelo.
- El jugador puede **reanimarlo deliberadamente**: pisando/interactuando con el hito.
  Esto sube la alarma +1 y el campamento vuelve con la tabla de arriba.
- **Reanimación automática**: NO, salvo que el jugador pulse "invocar" en el altar de
  región (ver §7). Esto es deliberado: **la escalada es una decisión, no un reloj.**
  > Esto es un **cambio respecto al GDD v1**, que decía "cada vez que un campamento
  > reaparece" sin decir cuándo. Definirlo como decisión del jugador es lo que hace
  > el Pilar 1 verificable.

### 2.4 Por qué +15%/+15% y no +25%
Con +15%, el jugador puede subir la alarma a 4–5 sin morir por los enemigos *solos*: el
peligro viene de combinarse con la falta de curas. Con +25%, el jugador muere por
aritmética a partir de la alarma 3 y el juego se vuelve un castigo en vez de una
decisión. **El 15% está calibrado para que la escalada duela en el HP, no en el input.**

---

## 3. Curación (la regla estricta)

### 3.1 Reglas
| Fuente | Resultado |
|---|---|
| Matar enemigo normal | **Nada** |
| Matar enemigo de élite | **Nada** |
| **Derrotar un Guardián** | +2 pociones (llena hasta el máximo) |
| **Altar de Sangre** | +1 poción, **consume 1 punto de atributo ya invertido** (permanente en la run) |
| Coletar un "Frasco de Ceniza" (drop raro) | +1 poción |
| Muerte | Pierdes todo lo que no esté en el hub |

### 3.2 Pociones
| Parámetro | Valor |
|---|---|
| Uso | 1 tecla (Q / X) |
| Curación | 35% de HP máximo **modificado por Vitalidad** (×1.10 por punto de Vitalidad) |
| Tiempo de uso | 0.6 s (el jugador queda lento, no queda bloqueado) |
| Cancelable | Sí, con dash (coste: no cura) |
| Capacidad máxima | 3 pociones |
| Inicio de región | 2 pociones (Difícil: 1) |

### 3.3 El Altar de Sangre
- Visible desde que entras a la región. **Siempre en el mismo sitio: junto a la puerta
  de entrada.** El jugador lo ve desde el primer segundo.
- Al usarlo: el juego muestra **exactamente** qué atributo se va a perder y cuánto
  (ej: "Perderás 1 Fuerza (tu Fuerza: 6 → 5)"). El coste debe ser **inequívoco**.
- El punto perdido **es un punto ya gastado**; si el jugador tiene 0 puntos en un atributo,
  el altar está inutilizable para ese atributo (puede elegir otro con puntos).
- **Anti-frustration**: si el jugador tiene 0 puntos en total (nivel 1), el altar no
  aparece. Nadie puede soft-lockearse por usar el altar.
- El altar tiene **un uso por visita de región** como máximo: 2 pociones si gastas 2
  puntos. Cada uso sube un contador visible de "sacrificios" que **da un extra al
  guardián** (el guardián tiene +8% HP por sacrificio que el jugador hizo en la
  región). Esto hace que el altar **no sea un atajo gratis**: es una **apuesta contra
  ti mismo**.

> **Este es el ajuste clave de R1** (riesgo de "escasez de curas = muro"). El altar da
> salida, pero el guardián se entera. El jugador puede **elegir** ser un poco más débil
> en el jefe a cambio de vida. Esa es una decisión de build, no un parche.

---

## 4. La Linterna de Ceniza (mecánica de carga)

### 4.1 Concepto
La Linterna es un **presupuesto de emergencia**. Se llena con la ceniza que dejan los
enemigos al morir, y se puede **gastar** en un burst defensivo.

### 4.2 Parámetros
| Parámetro | Valor |
|---|---|
| Capacidad | 100% |
| Relleno por enemigo normal | +4% |
| Relleno por élite | +10% |
| Relleno por guardián | 100% (se llena) |
| Relleno pasivo | +1% por segundo (fuera de combate) |
| **Foco de Ceniza** (Q / X) | Consume 100%, empuja a los enemigos en radio 140 px, destruye proyectiles enemigos en radio 160 px, da **0.5 s de invulnerabilidad**, 0.8 s de cooldown |
| Daño del Foco | 0 (es defensa pura) |

### 4.3 La tensión que crea
La Linterna se llena **solo con lo que mataste**. Si el jugador **no** ha limpiado
campamentos, tiene la Linterna vacía **y** poca esencia. Es decir:
> **La Linnterna es el seguro de un jugador que ha sido codicioso.**

Y como el Foco **no hace daño**, no se puede usar para farmear. No es una sixth build.

### 4.4 Interacción con la curación
El Foco de Ceniza **no cura**. Es la salida cuando no hay pociones, no un sustituto de
pociones. Si el Foco fuera una cura, la escasez de pociones desaparecería y el juego
perdería su tensión.

### 4.5 Decisión de diseño resultante
En el momento de crisis el jugador tiene **tres** salidas y solo puede pagar con una:
| Salida | Se paga con |
|---|---|
| Poción | HP y recursos (escasez) |
| Foco de Ceniza | **Ceniza acumulada** (deja de ser esa potencia para el resto de la run) |
| Altar de Sangre | **Punto de atributo permanente** + el guardián se fortalece |
| Huir | **Progreso de la región** |

Cuatro salidas, un recurso cada una, ninguna gratuita. **Este es el juego.**

---

## 5. Atributos (5) — tabla canónica

Cada nivel da **3 puntos**. Al nivel 1 el jugador tiene **0 puntos** y al subir al 2 ya
dispone de 3. Los puntos se asignan **en caliente** (1–5), sin menú, sin pausa.

| Tecla | Atributo | Efecto por punto | Techo blando |
|---|---|---|---|
| 1 | **Fuerza** | +8% daño físico base; +6% empuje (knockback) | 8 puntos = efecto completo, luego +4% por punto |
| 2 | **Agilidad** | +5% velocidad de ataque (reduce duración del golpe); −4% recuperación entre combos (ventana de input buffer) | 8 |
| 3 | **Destreza** | +4% probabilidad de crítico; +12% daño crítico | 8 |
| 4 | **Vitalidad** | +15 HP máximos; +10% efectividad de pociones; +2% regeneración pasiva (fuera de combate) | 8 |
| 5 | **Reflejos** | −6% enfriamiento del dash; +4% velocidad de movimiento | 8 |

### 5.1 Techos blandos — por qué
Sin techo, "todo en Fuerza" (27 puntos) = ×3.16 daño, trivial. Con techo blando a 8
puntos, el jugador tiene que **repartir**. Esto:
- Hace que las **mutaciones** (que no escalan con atributos) sean el vrai motor de build.
- Hace que la **destreza** (crítico) tenga un techo real: el crítico se vuelve "probable
  pero no seguro", lo que evita el "crítico de 1 en 1" de los roguelites.
- Mantiene al **Reflejos** como stat de supervivencia sin que el dash sea gratis.

### 5.2 Curva de "puntos útiles"
- Puntos para llenar 2 atributos al techo: 16 puntos → nivel ~6.
- Puntos para llenar los 5: 40 puntos → nivel ~14.
- En una región típica el jugador llega a la puerta del jefe entre **nivel 3 y nivel 8**.
  → **El nivel 6 (primera mutación) es alcanzable justo en la puerta.** Esa es la
  intención: la primera mutación es una *decisión de puerta*.

### 5.3 Distribución de referencia (no forzada)
| Build | Reparto típico | Se siente como |
|---|---|---|
| Tanque | Fuerza 4, Vitalidad 8, Reflejos 4 | Aguanta golpes, no esquiva |
| Espadachín | Fuerza 8, Agilidad 8, Destreza 6 | Combo rápido y duro |
| Acechador | Agilidad 8, Reflejos 8, Destreza 6 | Ataca y desaparece |
| Superviviente | Vitalidad 8, Reflejos 8, Agilidad 4 | No muere nunca, mata poco |

---

## 6. Progresión de nivel

| Nivel | Almas acumuladas para alcanzarlo | Atributos disponibles | Mutación |
|---|---|---|---|
| 1 | 0 | 0 | — |
| 2 | 12 | 3 | — |
| 3 | 26 | 6 | — |
| 4 | 44 | 9 | — |
| 5 | 66 | 12 | — |
| 6 | 92 | 15 | **Mutación I** |
| 7 | 122 | 18 | — |
| 8 | 156 | 21 | — |
| 9 | 194 | 24 | — |
| 10 | 236 | 27 | — |
| 11 | 282 | 30 | — |
| 12 | 332 | 33 | **Mutación II** |
| 13 | 386 | 36 | — |
| 14 | 444 | 39 | — |
| 15 | 506 | 42 | — |
| 16 | 572 | 45 | — |
| 17 | 642 | 48 | — |
| 18 | 716 | 51 | **Mutación III** |
| 19 | 794 | 54 | — |
| 20 | 876 | 57 | — |

**Nota**: a partir del nivel 10 la curva **sube un 20% por región** (§8), así que un nivel
10 en la región 1 puede ser nivel 8 en la región 4.

---

## 7. Las nueve mutaciones

Cada 6 niveles se ofrece **1 de 3** mutaciones. **Se acumulan** (son cumulativas entre
sí). El jugador elige entre 3 ofrecidas de una **pool de 9**, y la offering rota para
que **nunca se ofrezcan 3 de la misma categoría**.

### 7.1 Pool (9 mutaciones)

**A — Tajo Gemelo** *(Daño en área)*
> El tercer golpe del combo **dispara una onda cortante** hacia adelante, de 120 px de
> ancho y 90 px de largo, que atraviesa a todos los enemigos alineados.
- *Categoría*: Área · *Cambia la silueta*: sí (el 3er golpe se convierte en un barrido).

**B — Filo Letal** *(Crítico)*
> Los golpes críticos aplican **sangrado** durante 3 s (8% del daño base por segundo) y
> activan un **hitstop extendido** (0.09 s en vez de 0.045 s).
- *Categoría*: Daño/Crítico · *Silueta*: no (cambia la sensación).

**C — Estocada Relámpago** *(Post-dash)*
> El primer ataque después de un dash se convierte en una **estocada perforante** de largo
> alcance (2.2× el rango normal) que atraviesa al primer enemigo y sigue.
- *Categoría*: Movilidad · *Silueta*: sí (el ataque se alarga mucho).

**D — Velo de Ceniza** *(Defensa)*
> Después de un dash, el jugador deja una **estela de ceniza** que ralentiza a los enemigos
> un 40% durante 1.5 s.
- *Categoría*: Defensa · *Silueta*: no.

**E — Sangre Fria** *(Critico / Precision)*
> Los críticos **no gastan el combo**: el contador de combo no se reinicia. Además, un
> crítico sobre un enemigo por debajo del 30% de HP ejecuta al 150%.
- *Categoría*: Crítico · *Silueta*: no.

**F — Eco de Hierro** *(Área / Rebote)*
> Los enemigos eliminados por el jugador **reventan en fragmentos** que damagean a los
> enemigos cercanos (8% del daño base).
- *Categoría*: Área · *Silueta*: no.

**G — Peso del Vacío** *(Daño / Empuje)*
> El primer golpe del combo **no empuja**, pero **el tercero empuja el doble** y knockbaquea
> en arco, lanzando a los enemigos hacia los demás.
- *Categoría*: Daño · *Silueta*: sí (el 3er golpe es un remate).

**H — Velo de Cobre** *(Ataque / Riesgo)*
> El daño del ataque **sube un 35%**, pero el jugador **no puede recuperar HP** con
> Vitalidad mientras su HP esté por debajo del 50%.
- *Categoría*: Riesgo · *Silueta*: no.

**I — Ojo de Vigilia** *(Utilidad)*
> El **dash** se puede usar **una vez más** porLife: el cooldown del dash se reduce un 25%
> y el dash deja de consumir el "combo" (no lo rompe).
- *Categoría*: Movilidad · *Silueta*: no.

### 7.2 Reglas de la offering (3 de 3)
1. Nunca 3 de la misma categoría (Área / Crítico / Movilidad / Defensa / Daño / Riesgo / Utilidad).
2. Nunca ofrecer una mutación que el jugador ya tiene (a menos que se añada una **versión
   mejorada** desbloqueable con Ceniza → ver `09-BACKLOG-CREATIVO.md`).
3. El orden de la offering se sorts por **categoría**, no por power, para que el jugador
   **elija**, no recibe.

### 7.3 Sinergias (deseadas, no garantizadas)
| Combo | Resultado |
|---|---|
| C + I | Estocada perforante en dash sin romper combo → el "gap closer" clásico |
| A + G | 3er golpe = onda + empuje doble = control de grupo |
| B + E | Crítico con ejecución 150% y hitstop largo = el "one shot" |
| F + A | Fragmentos en cadena tras la onda = limpieza de sala |
| H + B | Build de riesgo: 35% daño más + bleed = daño bruto |

> Las sinergias son **emergentes**: el juego **nunca** dice "esta combinación es buena".
> El jugador la descubre. Ese descubrimiento es el contenido de re-juego.

---

## 8. Curva de dificultad por región

| Región | Alma por enemigo | Enemigos por campamento | Cuota de alma (Llave) | Multiplicador de HP enemigo | Multiplicador de daño enemigo | Enemigos de élite |
|---|---|---|---|---|---|---|
| 1. Bosque Fronterizo | 2 | 5 | 20 | ×1.00 | ×1.00 | 0 |
| 2. Pantano Tóxico | 3 | 6 | 32 | ×1.35 | ×1.15 | 1 |
| 3. Ruinas del Viento | 4 | 7 | 48 | ×1.75 | ×1.30 | 2 |
| 4. Minas Profundas | 5 | 8 | 68 | ×2.20 | ×1.45 | 3 |
| 5. Cripta Antigua | 6 | 9 | 92 | ×2.75 | ×1.60 | 4 |
| 6. Trono del Eclipse | 8 | 10 | 120 | ×3.40 | ×1.80 | 5 |

**Ley de la cuota**: la cuota es siempre **exactamente ~2 campamentos limpios**. Es decir:
- La puerta se abre **antes** de lo que el jugador espera (premio por rápido).
- Pero llegar a nivel 6 (primera mutación) requiere **casi el doble** de cuota.
  → **El juego siempre te pide un poco más.** Ese es el motor.

### 8.1 Composición de campamento (regla)
- 60–70% **Hostigador** (el básico, flanquea).
- 20–30% **Escudero** (pesado, telegrafía larga, hay que flanquear).
- 10–20% **Acólito** (ranged, línea de aviso, no se puede ignorar).
- Región 3+: cada campamento tiene **al menos 1 Acólito** garantizado (para que el jugador
  no pueda hacer "clearing pasivo" en línea recta).
- Región 5+: cada campamento tiene **al menos 1 Acólito canalizador** con escudo: hay que
  matarlo primero o no se puede tocar a los demás. **Esto es Malakor enseñando.**

### 8.2 Escalado de XP/esencia
La esencia por enemigo escala ×1.25 por región, de forma que **el jugador no se
queda atrás de nivel** aunque cambie de estilo. Pero el HP/daño enemigo escala ×1.35+
por región, así que el jugador **sí** se queda atrás de poder: la **build** es la que
cierra esa distancia. Esto obliga a la build.

---

## 9. Combato — tabla canónica

### 9.1 Jugador
| Parámetro | Valor |
|---|---|
| HP base | 100 |
| Velocidad de movimiento | 220 px/s |
| Dash: velocidad | 620 px/s |
| Dash: duración | 0.16 s |
| Dash: distancia | ~99 px |
| Dash: cooldown | 0.75 s |
| Dash: i-frames | 0.22 s (14 px más largo que el dash) |
| Combo: 1 / 2 / 3 | 0.18 / 0.18 / 0.26 s |
| Combo: daño ×1.0 / ×1.15 / ×1.55 | base 20 |
| Combo: ventana de encadenado | 0.65 s |
| Combo: buffer de input | 0.12 s (Agilidad: −4% por punto) |
| Empuje golpe 1–2 / golpe 3 | 150 / 260 px/s |
| Hitstop en golpe fuerte / crítico | 0.045 s / 0.045 s (Filo Letal: 0.09 s) |
| Knockback recibido | ×0.2 resistencia (Reflejos no lo mejora) |

### 9.2 Enemigos
| Arquetipo | HP | Vel. | Daño | Comportamiento | Telegraph |
|---|---|---|---|---|---|
| **Hostigador de Patrulla** | 30 | 140 | 8 | Flanquea en ángulo de 45° cuando el jugador ataca a otro | 0.35 s (corto) |
| **Escudero Corrupto** | 70 | 85 | 16 | Tajo amplio; se ilumina en rojo | 0.60 s (largo) |
| **Acólito Canalizador** | 24 | 95 | 11 | Mantiene distancia; línea de aviso en el suelo | 0.80 s (línea) |
| **Élite (variante de región)** | ×2.2 | ×0.95 | ×1.3 | Todos los rasgos de su arquetipo base | +0.1 s |

### 9.3 Enemigos de élite por región
| Región | Variante de élite | Qué cambia |
|---|---|---|
| 1 | — | (ninguna: la región 1 es limpia a propósito) |
| 2 | Acólito Errante | Su charco de ácido aparece donde estaba el jugador hace 0.5 s |
| 3 | Hostigador Veloz | Teletransporte corto (60 px) cada 3 s |
| 4 | Escudero Blindado | Escudo frontal: hay que flanquearlo |
| 5 | Acólito Dominante | Canaliza el rayo; si no se mata, el rayo barre la arena |
| 6 | Guardián Menor | Todos los rasgos del guardián de la región, a escala 0.6 |

---

## 10. La Llave Rúnica y la Puerta

| Parámetro | Valor |
|---|---|
| Se forja al alcanzar la cuota de almas | Sí, con un sonido distinto + un fragmento de la llave aparece en el HUD |
| La puerta se abre | Automáticamente al forjarse la llave |
| ¿Se puede fightear antes? | No: la puerta está cerrada |
| ¿Se puede reanimar después de forjar la llave? | **Sí** (ver §2.3) — y esto es la decisión clave del juego |
| ¿La llave se consume al entrar? | No: la llave es permanente en la run |
| Al entrar a la puerta | La alarma **se congela** (no sube más) pero los enemigos ya reanimados siguen con su bonus |
| Al morir contra el guardián | Vuelves a la puerta con la misma alarma y la misma llave. **No pierdes la llave.** Puedes reintentar tras farmear más. |

> **Decisión clave**: perder contra el guardián **no** te quita la llave ni te reinicia la
> región. El bucle es "farmear → subir nivel → reintentar". Esto hace que el guardián sea
> un **examen**, no un muro. Y hace que la **muerte sea barata**, que es lo que permite
> que el jugador se atreva a subir la alarma.

---

## 11. Changelog

- **2026-12-02** — Documento creado. Fijados: alarma por reanimación deliberada (no por
  reloj), 3 monedas separadas, techo de velocidad ×1.60, techo blando de atributos a 8,
  curva de nivel hasta 20, 9 mutaciones con reglas de offering, tabla de escalado por
  región, tabla canónica de combate.
- **2026-12-02** — **Cambio respecto al GDD v1**: la reanimación de campamento pasó de
  "evento automático" a "acción del jugador". Sin esto, la alarma es un castigo de reloj
  y el juego pierde el control.
- **2026-12-02** — **Cambio respecto al GDD v1**: la llave ya no se pierde al morir contra
  el guardián. Reintentar barato = el jugador se atreve a subir la alarma.
- **2026-12-02** — **Añadido**: el Altar de Sangre sube +8% HP al guardián por cada
  sacrificio. Sin esto, el altar era un atajo gratis y rompía el sistema de riesgo.

---

*Ver también: `01-GDD.md`, `04-REGION-Y-JEFES.md`, `05-GAME-FEEL-Y-JUICE.md`, `06-GUIA-DE-IMPLEMENTACION.md`*
