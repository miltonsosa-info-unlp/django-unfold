# Skills Repository

Repositorio preparado para publicar y compartir skills reutilizables.

## Estructura

```text
skills/
└── django-unfold/
    ├── SKILL.md
    └── references/
        ├── version-and-install.md
        ├── configuration-navigation-command.md
        ├── modeladmin-actions-filters.md
        ├── dashboard-components-datasets.md
        ├── widgets-inlines-forms.md
        └── integrations-performance-gotchas.md
```

## Skill inicial: `django-unfold`

Skill consolidado para Django Unfold `0.90.0`, orientado a internal tools sobre Django admin.

Incluye:

- configuracion global (branding, navegacion, command palette),
- ModelAdmin avanzado (actions, display, filters),
- dashboards/components/sections/datasets,
- widgets, inlines y formularios,
- integraciones y pautas de performance.

## Bases y referencias usadas

- Consolidacion de dos skills previos:
  ```json
  "skills": {
    "django-dev-unfold": {
      "source": "sergio-bershadsky/ai",
      "sourceType": "github",
      "computedHash": "71049bcf5491d6f885d29251ee39417484f304a7694b38155aef2a75efbfc173"
    },
    "unfold-admin": {
      "source": "0xdarkmatter/claude-mods",
      "sourceType": "github",
      "computedHash": "84e2166c4e6579af97ade25aad9c94a5ff292ed274dde9ced2a59577197289e9"
    }
  }
  ```
- Estado actual del paquete:
  - [django-unfold en PyPI](https://pypi.org/project/django-unfold/)
- Guias de diseno de skills:
  - [Best practices](https://agentskills.io/skill-creation/best-practices)
  - [Optimizing descriptions](https://agentskills.io/skill-creation/optimizing-descriptions)
- Publicacion/uso en Claude:
  - [How to create custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
- Estandar abierto:
  - [Agent Skills](https://agentskills.io/home)

## Como publicar este skill en Claude (ZIP)

1. Crear un ZIP con la carpeta del skill como raiz del zip:
   - `django-unfold.zip`
   - `django-unfold/SKILL.md`
   - `django-unfold/references/...`
2. Subir el ZIP desde `Customize > Skills`.
3. Probar prompts que deberian activarlo.
4. Ajustar `description` del frontmatter si no dispara correctamente.

## Como usarlo en tu propio proyecto

1. Copiar la carpeta `skills/django-unfold/` al directorio de skills de tu cliente/agente.
2. Verificar que el cliente detecta `SKILL.md`.
3. Ejecutar una tarea real de admin Unfold (dashboard, filters, actions, etc.) para validar trigger y salida.
4. Iterar el skill con ejemplos reales de tu codigo.

## Roadmap sugerido para este repo

- Agregar nuevos skills en `skills/<nombre>/`.
- Mantener cada skill enfocado en un workflow.
- Versionar cambios importantes por release/tag.
