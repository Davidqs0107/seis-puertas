# Tiny Valor: Sixfold Oath / **Las Seis Puertas**

> Action-RPG táctico top-down con boss-rush y gestión de riesgo.
> Motor: **Godot 4.7** (GDScript) · Renderer: GL Compatibility
> Objetivo: Windows · Linux · Steam Deck · (Web opcional)

**Eres el último escudero de una orden caída. Limpias patrullas malditas para forjar
tu equipo en tiempo real, o desafías ya a los Seis Guardianes corruptos — pero cada
campamento que vuelves a cazar sube el nivel de alarma de la región y te deja más lejos
de una cura.**

---

## Requisitos

| Herramienta | Versión | Estado en esta máquina |
|---|---|---|
| **Godot** | **4.7** (estándar, no .NET) | ⚠️ **No instalado** — hay que instalarlo |
| Git | cualquiera | ✅ Repo inicializado |

> Descarga: [godotengine.org/download](https://godotengine.org/download) → **4.7 →
> "Godot Engine" → Windows x86_64 → ZIP**. La versión *standard* es la que quieres
> (sin C#).

## Abrir el proyecto

```bash
# Opción A: desde el editor
godot --editor --path H:/personal/juegostreejs/seis-puertas

# Opción B: abrir Godot y elegir "Importar" -> seleccionar project.godot
```

Al abrir por primera vez, Godot **importa los assets** (los 3 packs de arte) y tarda
unos segundos. Es normal.

## Ejecutar

```bash
godot --path H:/personal/juegostreejs/seis-puertas
```

---

## Estructura

```
seis-puertas/
├── assets/      # arte y audio originales (Godot los importa)
├── scenes/      # .tscn  — composición de nodos
├── scripts/     # .gd   — toda la lógica
├── resources/   # .tres — DATOS (todo el balance vive aquí)
├── addons/      # plugins de terceros
├── tests/       # pruebas
├── tools/       # utilidades del repo (no se exportan)
├── documentos/  # ← el diseño. Fuente de verdad.
└── project.godot
```

**Regla de oro**: si el código contradice un documento, se arregla el código. Si
tomas una decisión nueva, se actualiza el documento **primero**.

Detalle completo de cada carpeta: `documentos/06-GUIA-DE-IMPLEMENTACION.md`.

---

## Documentos de diseño

| # | Documento | Qué resuelve |
|---|---|---|
| 00 | [`00-INDICE.md`](documentos/00-INDICE.md) | Mapa del set, convenciones, preguntas abiertas |
| 01 | [`01-GDD.md`](documentos/01-GDD.md) | Visión, pilares, bucle, alcance, no-objetivos, riesgos |
| 02 | [`02-HISTORIA-Y-MUNDO.md`](documentos/02-HISTORIA-Y-MUNDO.md) | Aurelia, el Cisma, los 6 guardianes, los 3 finales |
| 03 | [`03-sistemas-y-balance.md`](documentos/03-sistemas-y-balance.md) | **Todos los números canónicos** |
| 04 | `04-REGION-Y-JEFES.md` | *(pendiente)* Regiones y patrones de los 6 jefes |
| 05 | `05-GAME-FEEL-Y-JUICE.md` | *(pendiente)* Hitstop, cámara, feedback, accesibilidad |
| 06 | [`06-GUIA-DE-IMPLEMENTACION.md`](documentos/06-GUIA-DE-IMPLEMENTACION.md) | Arquitectura, nodos, autoloads, trampas del motor |
| 07 | `07-ROADMAP.md` | *(pendiente)* Hitos con criterios de aceptación |
| 08 | `08-CHECKLISTS-Y-QA.md` | *(pendiente)* Verificación por sistema |
| 09 | [`09-BACKLOG-CREATIVO.md`](documentos/09-BACKLOG-CREATIVO.md) | Lo que no entra en el MVP + inventario de assets |

---

## Estado actual

- [x] Concepto, pilares y GDD v2
- [x] Narrativa, los 6 guardianes, los finales
- [x] Sistemas y tablas de balance
- [x] Arquitectura de carpetas + guía de implementación
- [x] Assets de arte base en el proyecto (3 packs)
- [ ] **Godot 4.7 instalado** ← bloquea todo lo demás
- [ ] Regiones y patrones de los jefes (doc 04)
- [ ] Game feel (doc 05)
- [ ] Roadmap (doc 07) y QA (doc 08)
- [ ] Hito 0: `Main.tscn` + `Boot` + un rectángulo que se mueve

---

## La idea en 30 segundos

> **Cazar sube tu poder y sube tu deuda.**

Cada vez que reanimas un campamento, la región se endurece (+15% daño, +15% velocidad
enemiga, acumulable) y **la curación no vuelve**. Las pociones solo llegan al matar a
un guardián o sacrificando un punto de atributo permanente en un Altar de Sangre.

Cuatro salidas cuando estás en apuros, cada una se paga con algo distinto:

| Salida | Se paga con |
|---|---|
| Poción | HP y recursos (escasez) |
| Foco de Ceniza | La ceniza acumulada (deja de ser potencia) |
| Altar de Sangre | Un punto de atributo **permanente** |
| Huir | El progreso de la región |

**Ninguna es gratis.** Ese es el juego.

---

## Git

```bash
git status
git add -A
git commit -m "..."
```

Recordatorio Godot 4.7: los archivos `.import` **sí** se versionan (guardan los ajustes
de importación: nitidez, mipmaps). El `.gitignore` de la plantilla lo hace bien.

---

*Documento siguiente: `documentos/00-INDICE.md`*
