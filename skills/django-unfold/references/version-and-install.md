# Version and Install (Unfold 0.90)

## Version target

- Target `django-unfold==0.90.0`.
- Treat this as the active baseline unless the user explicitly requests another pin.

## Install

```bash
pip install "django-unfold==0.90.0"
```

## Required app order

```python
INSTALLED_APPS = [
    "unfold",  # must be before django.contrib.admin
    "unfold.contrib.filters",          # optional
    "unfold.contrib.forms",            # optional
    "unfold.contrib.inlines",          # optional
    "unfold.contrib.import_export",    # optional
    "unfold.contrib.guardian",         # optional
    "unfold.contrib.simple_history",   # optional
    "unfold.contrib.location_field",   # optional
    "unfold.contrib.constance",        # optional
    "django.contrib.admin",
]
```

## Minimal admin

```python
from django.contrib import admin
from unfold.admin import ModelAdmin


@admin.register(MyModel)
class MyModelAdmin(ModelAdmin):
    pass
```

## Validation checklist

- Confirm admin loads without template/import errors.
- Confirm static assets are collected in deploy environments.
- Confirm optional contrib apps are installed only if dependencies exist.
