# 09 — Backlog Creativo

> Ideas que **no** entran en el MVP. Cada una tiene una **condición de entrada**:
> el evento concreto que la hace merecer el trabajo.
>
> **Regla de este documento**: *una idea sin condición de entrada es un deseo.*
> Si no sabes cuándo entra, no está en backlog: está en tu cabeza. Y ahí se queda.

---

## 1. Armas y equipment

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **Segunda arma: la Daga de Afilador** (alcance corto, 2 golpes rápidos, más crítico) | Después del vertical slice, si el combo de 3 golpes se siente largo | La Daga es el "mismo personaje con otra silueta". Complementa sin romper el sistema de mutaciones (que asumían 3 golpes) |
| **Tercera arma: la Espada Larga de Guardia** (alcance largo, 2 golpes lentos, más empuje) | Si hay hueco en la pool de mutaciones por arma | Enseña ahy "esconderte y golpear", el verbo opuesto al del escudero |
| **Arma desbloqueable con Ceniza** (metajuego) | Cuando exista el hub y el guardado | La primera arma extra es contenido de metajuego barato y congancho |
| **Modificadores de arma** (la espada rota "mejora" con cada guardián) | Post-MVP | La espada rota ya es un objeto con historia; darle forma física es storytelling |

> ⚠️ **Aviso**: cada arma nueva **multiplica por dos** el trabajo de animaciones y
> **obliga a revisar las 9 mutaciones** (que asumen 3 golpes). Solo una a la vez.

---

## 2. Enemigos extra

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **Lanzador de proyectiles** (ranged con arco) | Cuando el Acólito se sienta plano en la región 4+ | Ya hay flechas en el pack Tiny RPG: coste de arte ≈ 0 |
| **Enemigo "Explosivo"** (se hincha y revienta al morir) | Cuando el jugador tenga un dash fiable (Fase 2+) | Enseña a **no matar sin pensar**, y da satisfaction al dash |
| **Miniboss de campamento** (versión grande de un arquetipo) | Cuando existan las 6 regiones | Un miniboss por región da un "tope" a la escalada de la alarma |
| **Variantes de élite por región** (ya está en el diseño) | Antes del contenido de las regiones 2–6 | Ya está especificado en `03` §9.3 |
| **Enemigos que huyen** (el jugador puede cazarlos o dejarlos) | Si la alarma necesita una variante más | Crea la decisión inversa: "no lo toco, pero me lo llevo el riesgo" |

---

## 3. Eventos de región

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **Altar de Sangre móvil** (cambia de posición cada región) | Post-MVP | Refuerza que la "curación cara" está *en un sitio concreto* que hay que recordar |
| **Frasco de Ceniza escondido** (drop raro que da 1 poción) | Cuando la economía de curas se sienta estable | Ya está en `03` §3.1; aquí se decide **dónde** se esconde: en los camps más lejanos |
| **Cofre de la región** con una **reliquia** (1 de 6, permanente en la run) | Cuando existan los 6 guardianes | La reliquia es el "segundo objeto" que hace la build más personal que los atributos |
| **Altar de Ceniza** que resetea la alarma a cambio de algo | Solo si la alarma se siente injusta | ⚠️ **Peligroso**: rompe el Pilar 1 si es demasiado accesible |
| **Runa oculta** (4 por región) que da una pista de la historia | Cuando haya texto final completo | Recompensa la exploración sin mapa grande |

---

## 4. Fases alternativas de guardián

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **Fase 3 "desesperación"** (por debajo del 25% de vida, el guardián cambia de patrón) | Cuando el combate de jefe se sienta de 2 fases | Da un clímax. Pero ojo: **más fases = más patrones que testear** |
| **Guardián "intercambiable"**: el jugador elige el orden de las 6 puertas | Cuando el hub exista (Fase 9) | **Es el meta-objetivo del hub.** Ya está implícito en el diseño del hub |
| **Dificultad "Eclipse"** (guardián con +30% stats, +1 fase, recompensa ×2 Ceniza) | Después del lanzamiento | Da contenido de re-juego sin contenido nuevo. Es la forma **más barata** de alargar un roguelite |
| **Seraphiel con tu build completa** | **NO RECOMENDADO** | Rompe la promesa de justicia del espejo (riesgo R5 en `01-GDD.md`). Seraphiel debe copiar el *framework*, no tu build optimizada |

---

## 5. Modos y variantes de partida

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **"Oath sin Ceniza"** (modo sin metajuego: cada run empieza de cero) | Cuando el metajuego esté implementado | Modo de honor para los rankings. Es también el modo de "speedrun" |
| **"Una puerta"** (modo de reto: una sola región, sin hub, contra reloj) | Post-lanzamiento | Contenido de 1 hora, reutiliza todo lo existente |
| **Daily run** (misma semilla de campamentos para todos, un intento) | Post-lanzamiento | El modo que hace que un roguelite se vuelva hábito. **Alta prioridad en Steam** |
| **Contraseña de run** (el jugador comparte una semilla) | Cuando exista el generador de campamentos | Solo si el generador es determinista por semilla |

---

## 6. Finales adicionales

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **Final C: "Dejar la espada"** (no ganar al último combate) | Requiere una opción real de "rendirse" en el último jefe | Es el final sin héroes. Caro de implementar (hay que permitir ganar/perder) pero es el que mejor encaja con el tono |
| **Epílogos por build** (el texto final cambia según el atributo dominante) | Cuando haya los 3 finales | Barato y hace que la build **cuente** al final. Cada build merece una frase |
| **Epílogo por "Cuántas veces moriste"** | Post-MVP | El tono puede cambiar: "moriste 0 veces" vs "moriste 40 veces". Es el tipo de stat que los jugadores comparten |

---

## 7. Presentación y meta

| Idea | Condición de entrada | Por qué |
|---|---|---|
| **Pantalla de créditos** con las licencias de los packs | Antes de publicar | **Obligación legal**, no opcional |
| **Estadísticas de run** al final (tiempo, muertes, alarma máxima, builds) | Cuando exista el guardado | La pantalla de stats es el contenido que se comparte en redes |
| **Challenge runs** (mutaciones aleatorias, sin elegir) | Post-lanzamiento | Cambia la build sin cambiar el código |
| **Modo "un solo golpe"** (un hit kill, para speedrunners) | Post-lanzamiento | Es la variante que convierte a los jugadores en creadores de contenido |

---

## 8. Ideas que se descartaron (y por qué)

> Se dejan escritas para que **no se re-discutan** cada seis meses.

| Idea descartada | Motivo |
|---|---|
| **Mundo abierto con mapa grande** | Contradice el no-objetivo de `01-GDD.md`. Las regiones son compactas y densas |
| **Inventario con espacio limitado / crafting de loot** | La build es de atributos y mutaciones. El loot trivializa la tensión de la alarma |
| **Segundo personaje jugable** | Un personaje, muchas builds. Dos personajes = dos juegos que pulir |
| **Multijugador cooperativo** | Rompe el diseño de "el dilema central": el riesgo se decide solo |
| **Campaña de 20 horas de diálogo** | La historia es ambiental: 6 runas + 1 frase por guardián |
| **Armas con stats propios y calidad (común/raro/épico)** | Empuja hacia un ARPG de loot, que es otro juego |
| **Árbol de habilidades** | Los puntos de atributo + las 9 mutaciones ya son el sistema de progresión. Dos árboles = ruido |

---

## 9. Tabla resumen

| # | Idea | Condición de entrada | Coste |
|---|---|---|---|
| 1 | Daga de Afilador | Tras el vertical slice | Alto (animaciones) |
| 2 | Espada Larga de Guardia | Tras el vertical slice | Alto |
| 3 | Arma desbloqueable con Ceniza | Hub + guardado | Medio |
| 4 | Lanzador de proyectiles | Región 4+ | Bajo |
| 5 | Enemigo explosivo | Fase 2+ | Medio |
| 6 | Miniboss por región | Regiones completas | Alto |
| 7 | Enemigos que huyen | Si la alarma necesita variedad | Medio |
| 8 | Cofre con reliquia | 6 guardianes | Medio |
| 9 | Fase 3 de guardián | Combate de jefe de 2 fases | Medio |
| 10 | Modo Eclipse | Post-lanzamiento | Bajo |
| 11 | Modo Oath sin Ceniza | Metajuego implementado | Bajo |
| 12 | Modo Una Puerta | Post-lanzamiento | Bajo |
| 13 | Daily run | Post-lanzamiento | Medio |
| 14 | Final C "Dejar la espada" | Opción de rendirse | Medio |
| 15 | Epílogos por build | 3 finales | Bajo |
| 16 | Estadísticas de run | Guardado | Bajo |
| 17 | Modo un solo golpe | Post-lanzamiento | Bajo |

---

## 10. Changelog

- **2026-12-02** — Creado. 17 ideas con condición de entrada, 7 descartes con motivo
  (para no re-debatirlos) y un aviso sobre el coste de las armas nuevas (multiplican
  el trabajo de animaciones y obligan a revisar las 9 mutaciones).
- **2026-12-02** — Nota: el **Daily run** (idea 13) y el **Modo Eclipse** (idea 10) son
  los de mejor relación esfuerzo/valor para un lanzamiento en Steam. Anotado aquí
  para que no se pierdan si el roadmap se llena.

---

*Ver también: `01-GDD.md` (no-objetivos y riesgos), `03-SISTEMAS-Y-BALANCE.md`,
`07-ROADMAP.md`*
