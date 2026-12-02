# Las Seis Puertas — Centro de Documentación

> Carpeta de trabajo de **Las Seis Puertas** (antes *Tiny Valor: Sixfold Oath*).
> Solo diseño: aquí no vive código. El proyecto Godot va en la raíz de esta carpeta.

---

## 1. Qué es este proyecto

**Una frase:** eres el último escudero de una orden caída; seis capitanes se convirtieron en monstruos tragicos para contener el horror que ellos mismo liberaron, y tú eres el único que puede quitarles el peso.

**Género:** Action-RPG táctico top-down con boss-rush y gestión de riesgo.
**Motor:** Godot 4.x (GDScript). Objetivo: Windows / Linux / Steam Deck, con build web opcional.

**El corazón del diseño es una sola pregunta que se le hace al jugador cada 30 segundos:**

> *¿Me quedo con lo que tengo yEnsure la puerta, o vuelvo a la zona a por más poder asumiendo que la región se va a endurecer?*

Todo lo demás (economía de curas, alarma, mutaciones, la Linterna) existe para que esa pregunta sea buena.

---

## 2. Estado actual

| Área | Estado |
|---|---|
| Concepto y pilares | Definido |
| GDD v2 (pulido) | Hecho — `01-gdd.md` |
| Narrativa, los Seis Guardianes, finales | Hecho — `02-narrativa.md` |
| Sistemas, tablas de balance | Hecho — `03-sistemas.md` |
| Regiones y patrones de jefe | Hecho — `04-regiones-y-jefes.md` |
| Dirección de arte y audio | Hecho — `05-arte-y-audio.md` |
| Plan de MVP en Godot | Hecho — `06-plan-mvp.md` |
| Arquitectura Godot (guía, sin código) | Hecho — `07-arquitectura.md` |
| Decisiones abiertas | Pendiente de ti — `08-decisiones-abiertas.md` |
| Backlog de contenido | Hecho — `09-backlog.md` |
| Código Godot | **No empieza.** Ver `06-plan-mvp.md`, Fase 0. |
| Assets (sprites, tiles, SFX, música) | Pendiente — ver `09-backlog.md` |

**Nota de procedencia:** existe un prototipo anterior del mismo concepto en `../tiny-valor` (Phaser 4, Fase 1: movimiento + visor de apuntado + smoke test). **No se porta código**: sirve solo como referencia de valores ya probados (220 px/s, visor de apuntado,手感 de input) y como prueba de que el concepto tiene gancho. La implementación real es Godot.

---

## 3. Índice de documentos

| # | Archivo | Qué resuelve |
|---|---|---|
| 00 | `00-README.md` | Este índice. Reglas y convenciones. |
| 01 | `01-gdd.md` | **GDD v2 pulido.** El documento maestro: pillars, bucle, sistemas, alcance, riesgos. Incluye una tabla de "qué cambió respecto al GDD original y por qué". |
| 02 | `02-narrativa.md` | Historia de Aurelia, el Cisma, los Seis Capitanes (personajes antes de ser monstruos), el jugador, los dos finales, y el banco de frases cortas. |
| 03 | `03-sistemas.md` | Tablas de balance: alarma, curas, atributos, traits, pool de mutaciones, progresión de nivel, souls, meta-progresión, dificultad. |
| 04 | `04-regiones-y-jefes.md` | Las seis regiones, sus peligros, los arquetipos enemigos y las hojas de patrón de cada guardián (telegrafía → golpe → castigo). |
| 05 | `05-arte-y-audio.md` | Dirección visual, paleta, lenguaje de telegrafía, checklist de juice, UI/HUD, audio y accesibilidad. |
| 06 | `06-plan-mvp.md` | Fases 0–7 del MVP con entregables, criterio de "hecho" y qué queda fuera. |
| 07 | `07-arquitectura.md` | Guía de arquitectura Godot en prosa: escenas, autoloads, capas de colisión, guardado, pitfalls conocidos (hitstop, input, tile maps). |
| 08 | `08-decisiones-abiertas.md` | Decisiones tomadas, alternativas descartadas y **preguntas que necesitan tu gusto**. |
| 09 | `09-backlog.md` | Inventario de todo lo que hay que producir: sprites, tiles, animaciones, SFX, música, textos, enemigos. |

---

## 4. Reglas de trabajo

1. **Los documentos mandan.** Si el código contradice un doc, el doc gana y el código se corrige. Si el doc contradice el código y el código es más reciente, se actualiza el doc.
2. **Nada de números mágicos fuera de `03-sistemas.md`.** Cualquier valor nuevo se decide primero en el doc y después se implementa.
3. **Una decisión por sesión de diseño.** No se mezclan cambios de balance con cambios de estructura en la misma nota.
4. **Nada de arte final antes del vertical slice.** Se juega con formas planas hasta que el combate divierte.
5. **Todo cambio de diseño se anota** en `08-decisiones-abiertas.md` con motivo. Sin motivo = no es un cambio, es ruido.

### Notación en el GDD

- **[NUEVO]** — parte que no existía en el GDD original y que se propone añadir.
- **[CAMBIO]** — parte que se modifica respecto al GDD original, con motivo.
- **[ABIERTO]** — decisión que necesita tuinput antes de implementarse.
- **[MVP]** — entra en el vertical slice.
- **[POST]** — fuera del MVP, se hace después.

---

## 5. Glosario rápido

| Término | Significado |
|---|---|
| **Puerta** | Una de las seis puertas del Vestíbulo. Cada una abre una región y lleva a un guardián. |
| **Región** | Zona jugable de una puerta: campamentos, enemigos, cuota, y la arena del guardián. |
| **Campamento** | Grupo de 5–12 enemigos. Es la unidad de spawn y de riesgo. |
| **Alarma** | Nivel de tensión de la región. Sube cada vez que un campamento vuelve a brotar. |
| **Almas** | Moneda de cuota. Cada muerte da almas. Al reaching la cuota se forja la Llave Rúnica. |
| **Ceniza** | Moneda de XP. Absorberla sube de nivel. |
| **Linterna de Ceniza** | Objeto del jugador. Ver `03-sistemas.md` §5. |
| **Ecos** | Meta-moneda entre partidas. Se gasta en la Memoria del Vestíbulo. |
| **Oath / Juramento** | Una partida completa: las seis puertas, en el orden que elija. |
| **Reliquia** | Recompensa permanente *dentro* de la partida que da un guardián. |
| **Mutación** | Elección de build cada 6 niveles. Cambia cómo ataca el jugador. |
| **Guardianes** | Los seis ex-capitanes, corrompidos. Ver `02-narrativa.md`. |

---

## 6. Cómo seguir

1. Lee `01-gdd.md` entero una vez.
2. Responde las preguntas marcadas **[ABIERTO]** en `08-decisiones-abiertas.md`.
3. Ejecuta `06-plan-mvp.md` Fase 0 (no más).
4. Cuando el vertical slice se sienta bien, el resto del GDD ya no es opcional: es una lista de trabajo.
