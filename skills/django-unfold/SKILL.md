---
name: django-unfold
description: Build and customize Django admin with django-unfold 0.90 for internal tools, dashboards, actions, filters, datasets, navigation, and command palette. Use for Unfold-specific admin UX tasks.
---

# Django Unfold (v0.90)

Implement Django admin work with Unfold as an internal-tools framework, not just a visual theme.

## Default Workflow

1. Confirm baseline stack and version pinning using [references/version-and-install.md](references/version-and-install.md).
2. Configure global Unfold settings (branding, sidebar, tabs, command palette) with [references/configuration-navigation-command.md](references/configuration-navigation-command.md).
3. Implement each admin by extending `unfold.admin.ModelAdmin`, then layer actions, display decorators, and filters from [references/modeladmin-actions-filters.md](references/modeladmin-actions-filters.md).
4. Choose data presentation pattern deliberately: inline vs section vs dataset using [references/dashboard-components-datasets.md](references/dashboard-components-datasets.md).
5. Apply widget, inline, and form patterns from [references/widgets-inlines-forms.md](references/widgets-inlines-forms.md) only when defaults are insufficient.
6. Add integrations and run performance checks with [references/integrations-performance-gotchas.md](references/integrations-performance-gotchas.md).
7. Validate behavior end-to-end (permissions, action routes, query count, mobile layout, tab flow, command search).

## Design Rules

1. Keep one admin class per file for maintainability.
2. Prefer explicit defaults over option menus; only branch when requirements force it.
3. Use actions as workflows (list/row/detail/submit), not only bulk queryset operations.
4. Treat datasets as read/navigation surfaces and inlines as edit surfaces.
5. Keep SKILL usage progressive: load only the reference file needed for the current subtask.

## Fast Gotchas

- Keep `"unfold"` before `"django.contrib.admin"` in `INSTALLED_APPS`.
- Set `list_filter_submit = True` for input-based filters.
- Place `ModelAdmin` last in multiple inheritance.
- Keep `url_path` unique across actions in one admin class.
- Optimize queryset (`select_related`, `prefetch_related`, annotations) before adding rich display columns.
- Use `show_full_result_count = False` for large tables, and consider `InfinitePaginator`.
- Keep badge/permission callbacks cheap; they run frequently.
