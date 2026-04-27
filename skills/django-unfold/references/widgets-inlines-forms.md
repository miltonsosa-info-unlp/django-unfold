# Widgets, Inlines, and Forms

## Default stance

- Rely on Unfold's automatic widget mapping first.
- Override only when UX requires a different control.

## Common widget overrides

```python
from django.db import models
from unfold.admin import ModelAdmin
from unfold.widgets import (
    UnfoldAdminColorInputWidget,
    UnfoldBooleanSwitchWidget,
)
from unfold.contrib.forms.widgets import WysiwygWidget


class ProductAdmin(ModelAdmin):
    formfield_overrides = {
        models.TextField: {"widget": WysiwygWidget},
        models.BooleanField: {"widget": UnfoldBooleanSwitchWidget},
    }

    def get_form(self, request, obj=None, change=False, **kwargs):
        form = super().get_form(request, obj, change, **kwargs)
        form.base_fields["brand_color"].widget = UnfoldAdminColorInputWidget()
        return form
```

## Inlines

```python
from unfold.admin import TabularInline, StackedInline


class OrderItemInline(TabularInline):
    model = OrderItem
    tab = True
    per_page = 10
    ordering_field = "weight"
    hide_title = True
    extra = 0


class NoteInline(StackedInline):
    model = Note
    collapsible = True
    per_page = 5
```

## Nonrelated inlines

```python
from unfold.contrib.inlines.admin import NonrelatedStackedInline


class RecentTicketsInline(NonrelatedStackedInline):
    model = Ticket
    tab = True
    per_page = 8

    def get_form_queryset(self, obj):
        return self.model.objects.filter(account=obj.account).order_by("-created_at")
```

## User admin forms

```python
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from unfold.admin import ModelAdmin
from unfold.forms import UserChangeForm, UserCreationForm, AdminPasswordChangeForm


class UserAdmin(BaseUserAdmin, ModelAdmin):
    form = UserChangeForm
    add_form = UserCreationForm
    change_password_form = AdminPasswordChangeForm
```

## Custom admin pages

```python
from django.urls import path
from django.views.generic import TemplateView
from unfold.views import UnfoldModelAdminViewMixin


class HealthView(UnfoldModelAdminViewMixin, TemplateView):
    title = "System health"
    template_name = "admin/health.html"


class ServiceAdmin(ModelAdmin):
    def get_urls(self):
        custom = [
            path(
                "health/",
                self.admin_site.admin_view(HealthView.as_view(model_admin=self)),
                name="service_health",
            )
        ]
        return custom + super().get_urls()
```

## Gotchas

- Add `"unfold.contrib.inlines"` before using nonrelated inlines.
- Keep inline `ordering_field` backed by a real integer field.
- Test tab rendering after adding translated/lazy fieldset titles.
