# 📘 Documento base — Skill Unfold Admin (v2)

## 🧠 1. Modelo mental correcto (CRÍTICO)

> Django Unfold **NO es un theme**, es un:
> 👉 *UI toolkit para internal tools sobre Django admin*

Esto está explícito en la doc oficial:

* dashboards
* componentes
* actions avanzadas
* navegación moderna ([Unfold][1])

---

## 🔧 2. Bloques funcionales reales de Unfold (fuente de verdad)

Esto es lo que **sí o sí define el framework hoy**:

### Core UI / UX

* Dashboard + components (Card, Chart, Table, etc.) ([Unfold][2])
* Command palette (`cmd + K`) ([Unfold][3])
* Sidebar configurable (badges, secciones, búsqueda) ([Unfold][4])

---

### Data & interacción

* Actions:

  * changelist
  * row
  * detail
  * submit ([Unfold][2])

* Filters:

  * autocomplete
  * numeric
  * date range
  * facet ([Unfold][4])

---

### ModelAdmin extendido

* conditional_fields ([Unfold][4])
* tabs (fieldsets, inlines, dinámicos) ([Unfold][2])
* sections (expandable rows) ([Unfold][2])

---

### Data embedding (clave moderno)

* datasets → changelist dentro de changeform ([Unfold][5])

---

### Performance / UX

* paginated inlines ([Unfold][1])
* infinite paginator ([Unfold][4])

---

# ⚔️ 3. Comparación directa (base para nuevo skill)

## 🧩 Cobertura funcional real

| Área                           | Sergio        | 0xDarkMatter | Estado real Unfold |
| ------------------------------ | ------------- | ------------ | ------------------ |
| ModelAdmin base                | ✅             | ✅            | ✅                  |
| Filters avanzados              | ✅             | ✅            | ✅                  |
| Actions completas              | ❌             | ✅            | ✅                  |
| Datasets                       | ❌             | ✅            | ✅ (core moderno)   |
| Components (Card, Chart, etc.) | ❌             | ⚠️ parcial   | ✅                  |
| Dashboard real                 | ⚠️ conceptual | ⚠️ parcial   | ✅                  |
| Command palette                | ❌             | ❌            | ✅                  |
| Tabs dinámicos                 | ❌             | ⚠️           | ✅                  |
| Inlines avanzados              | ❌             | ✅            | ✅                  |
| Sidebar avanzado               | ⚠️ básico     | ⚠️           | ✅                  |
| Conditional fields             | ❌             | ✅            | ✅                  |

---

# 🧠 4. Gap real detectado (ningún skill cubre bien)

Estos son los puntos donde **los dos fallan respecto al estado actual**:

---

## ❌ A. Command palette (totalmente ignorado)

* navegación global
* búsqueda cross-model
* extensible con callbacks ([Unfold][3])

👉 Impacto:

> cambia cómo diseñás UX interna (tipo “mini Slack admin”)

---

## ❌ B. Component system (infrautilizado)

Unfold tiene:

* Card
* Chart
* Table
* Tracker
  ([Unfold][2])

Pero:

* Sergio → ❌ no lo usa
* 0xDarkMatter → ⚠️ superficial

👉 Falta:

> arquitectura de dashboards reales

---

## ❌ C. Arquitectura de dashboard

Ninguno define:

* layout system (grid / sections)
* composición de componentes
* separación data vs UI

👉 Esto es central en Unfold moderno

---

## ❌ D. Navegación avanzada

Doc oficial incluye:

* sidebar con badges
* collapsible sections
* búsqueda global ([Unfold][4])

Pero ningún skill define:

* patrones de navegación
* multi-app flows

---

## ❌ E. Estrategia de datos (datasets vs inlines vs sections)

Solo 0xDarkMatter usa datasets, pero:

👉 ninguno explica:

* cuándo usar cada uno
* trade-offs

---

## ❌ F. UX interactiva real (HTMX / Alpine)

* Sergio lo menciona ✔
* 0xDarkMatter lo usa poco

👉 ninguno define:

* patrones concretos (refresh parcial, async actions)

---

# ⚠️ 5. Cosas importantes que suelen confundirse

---

## ⚠️ A. Dataset ≠ Inline

Dataset:

* tabla tipo changelist embebida
* con búsqueda, paginación, acciones ([Unfold][5])

Inline:

* edición directa

👉 Regla práctica:

| Caso                 | Usar    |
| -------------------- | ------- |
| lectura + navegación | Dataset |
| edición simple       | Inline  |

---

## ⚠️ B. Actions modernas ≠ Django actions

Unfold introduce:

* actions sin queryset (globales) ([Unfold][6])
* actions por fila
* actions en form

👉 Esto cambia:

> cómo modelás workflows

---

## ⚠️ C. Admin ≠ UI final

Unfold permite:

* dashboards reales
* apps internas completas

👉 Error común:

> usarlo solo como “CRUD lindo”

---

# 🧱 6. Qué debería tener un skill nuevo (v2)

Este es el blueprint real.

---

## 🔥 1. Modelo mental

```txt
Unfold = UI framework + admin + internal tools
```

---

## 🔥 2. Arquitectura base

* separación:

  * ModelAdmin (config)
  * UI (components)
  * Data (querysets / datasets)

---

## 🔥 3. Dashboard system

Definir:

* layout (grid / sections)
* components reutilizables
* data providers

---

## 🔥 4. Actions como workflows

Modelar:

* estados (approve/reject)
* callbacks
* permisos dinámicos

---

## 🔥 5. Data strategy

Reglas claras:

* dataset vs inline vs section
* cuándo paginar
* cuándo lazy load

---

## 🔥 6. Navegación

* sidebar dinámico
* command palette integrado
* shortcuts

---

## 🔥 7. UX interactiva

* HTMX patterns:

  * partial reload
  * async actions
* Alpine:

  * estado UI

---

## 🔥 8. Performance

* paginated inlines
* infinite paginator
* control de queries

---

# 🏁 7. Conclusión final (para decisión de diseño)

👉 Estado actual:

* Sergio → fuerte en backend, débil en Unfold moderno
* 0xDarkMatter → mejor alineado, pero incompleto

👉 Estado del framework:

> Unfold 0.9x = **admin + dashboard + UI framework**

---

## 🎯 Insight clave

El nuevo skill debería:

> dejar de pensar en “admin customization”
> y pasar a “internal tool builder sobre Django”

---

# 💡 Recomendación final

Si vas a construir el skill:

👉 Base:

* tomar APIs de 0xDarkMatter

👉 Estructura:

* tomar organización de Sergio

👉 Diferenciador real:

* agregar:

  * dashboard architecture
  * component system real
  * navegación + command palette
  * data strategy


[1]: https://unfoldadmin.com/?utm_source=chatgpt.com "Modern Django Admin - Unfold"
[2]: https://unfoldadmin.com/docs/?utm_source=chatgpt.com "Documentation - Unfold"
[3]: https://unfoldadmin.com/docs/configuration/command/?utm_source=chatgpt.com "Command - Unfold"
[4]: https://unfoldadmin.com/features/?utm_source=chatgpt.com "Django Unfold theme features - Unfold"
[5]: https://unfoldadmin.com/docs/configuration/datasets/?utm_source=chatgpt.com "Datasets - Unfold"
[6]: https://unfoldadmin.com/docs/actions/changelist/?utm_source=chatgpt.com "Changelist actions - Unfold"
