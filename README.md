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

| Herramienta | Versión                     | Estado en esta máquina |
| ----------- | --------------------------- | ---------------------- |
| **Godot**   | **4.7.2 stable** (portable) | ✅                     |
| Git         | cualquiera                  | ✅ Repo inicializado   |

> El Godot es **portable** (no instalado): es una carpeta con el `.exe` dentro, en
> ``. La variante `\_console.exe` de al lado muestra los
> errores de GDScript por stdout — útil cuando el panel Output del editor no basta.

## Abrir el proyecto

```bash
# Opción A: desde el editor

# Opción B: abrir Godot y elegir "Importar" -> seleccionar project.godot
```

Al abrir por primera vez, Godot **importa los assets** (los 3 packs de arte) y tarda
unos segundos. Es normal.

## Ejecutar

```bash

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

| #   | Documento                                                                 | Qué resuelve                                                               |
| --- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 00  | [`00-INDICE.md`](documentos/00-INDICE.md)                                 | Mapa del set, convenciones, preguntas abiertas                             |
| 01  | [`01-GDD.md`](documentos/01-GDD.md)                                       | Visión, pilares, bucle, alcance, no-objetivos, riesgos                     |
| 02  | [`02-HISTORIA-Y-MUNDO.md`](documentos/02-HISTORIA-Y-MUNDO.md)             | Aurelia, el Cisma, los 6 guardianes, los 3 finales                         |
| 03  | [`03-SISTEMAS-Y-BALANCE.md`](documentos/03-SISTEMAS-Y-BALANCE.md)         | **Todos los números canónicos**                                            |
| 04  | [`04-REGION-Y-JEFES.md`](documentos/04-REGION-Y-JEFES.md)                 | Las 6 regiones, los peligros y las hojas de patrón de los 6 guardianes     |
| 05  | [`05-GAME-FEEL-Y-JUICE.md`](documentos/05-GAME-FEEL-Y-JUICE.md)           | Hitstop, cámara, feedback, accesibilidad, anti-patterns                    |
| 06  | [`06-GUIA-DE-IMPLEMENTACION.md`](documentos/06-GUIA-DE-IMPLEMENTACION.md) | **Arquitectura**, node trees, autoloads, colisión, input, trampas de Godot |
| 07  | [`07-ROADMAP.md`](documentos/07-ROADMAP.md)                               | Hitos 0–11 con entregables, criterios de aceptación y plan B               |
| 08  | [`08-CHECKLISTS-Y-QA.md`](documentos/08-CHECKLISTS-Y-QA.md)               | 17 checklists + las 12 trampas de Godot como casos de prueba               |
| 09  | [`09-BACKLOG-CREATIVO.md`](documentos/09-BACKLOG-CREATIVO.md)             | Ideas que no entran en el MVP y **cuándo** entran                          |

---

## Estado actual

- [x] Concepto, pilares y GDD v2
- [x] Narrativa, los 6 guardianes, los finales
- [x] Sistemas y tablas de balance
- [x] Arquitectura de carpetas + guía de implementación
- [x] Assets de arte base en el proyecto (3 packs)
- [x] Godot 4.7.2 portable listo (en `H:\personal\juegostreejs\Godot_v4.7.2-stable_win64.exe\`)
- [x] Regiones y patrones de los jefes (doc 04)
- [x] Game feel y juice (doc 05)
- [x] Roadmap (doc 07) y QA (doc 08)
- [ ] Hito 0: `Main.tscn` + `Boot` + un rectángulo que se mueve

---

## La idea en 30 segundos

> **Cazar sube tu poder y sube tu deuda.**

Cada vez que reanimas un campamento, la región se endurece (+15% daño, +15% velocidad
enemiga, acumulable) y **la curación no vuelve**. Las pociones solo llegan al matar a
un guardián o sacrificando un punto de atributo permanente en un Altar de Sangre.

Cuatro salidas cuando estás en apuros, cada una se paga con algo distinto:

| Salida          | Se paga con                                |
| --------------- | ------------------------------------------ |
| Poción          | HP y recursos (escasez)                    |
| Foco de Ceniza  | La ceniza acumulada (deja de ser potencia) |
| Altar de Sangre | Un punto de atributo **permanente**        |
| Huir            | El progreso de la región                   |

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

_Documento siguiente: `documentos/00-INDICE.md`_
