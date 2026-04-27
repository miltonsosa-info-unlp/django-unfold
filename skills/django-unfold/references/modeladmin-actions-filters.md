# ModelAdmin, Actions, Display, and Filters

## Base admin pattern

```python
from django.contrib import admin
from unfold.admin import ModelAdmin


class BaseModelAdmin(ModelAdmin):
    list_per_page = 25
    compressed_fields = True
    warn_unsaved_form = True
    show_full_result_count = False

    def get_queryset(self, request):
        qs = super().get_queryset(request)
        return qs.select_related()
```

## Display decorators

```python
from django.utils.translation import gettext_lazy as _
from unfold.decorators import display


@display(
    description=_("Status"),
    ordering="status",
    label={"active": "success", "pending": "warning", "blocked": "danger"},
)
def display_status(self, obj):
    return obj.status


@display(description=_("Owner"), header=True)
def display_owner(self, obj):
    return [obj.owner_name, obj.owner_email, obj.owner_initials, None]
```

## Action workflow model

### 1) List action

```python
from django.shortcuts import redirect
from django.contrib import messages
from unfold.decorators import action
from unfold.enums import ActionVariant


@action(description=_("Rebuild cache"), icon="sync", variant=ActionVariant.PRIMARY)
def rebuild_cache(self, request):
    # trigger job
    messages.success(request, _("Cache rebuild started"))
    return redirect(request.headers.get("referer", ".."))
```

### 2) Row action

```python
@action(description=_("Approve"), url_path="approve")
def approve_row(self, request, object_id):
    obj = self.model.objects.get(pk=object_id)
    obj.status = "active"
    obj.save(update_fields=["status"])
    return redirect(request.headers.get("referer", ".."))
```

### 3) Detail action

```python
@action(description=_("Send email"), permissions=["send_email"])
def send_email(self, request, object_id):
    obj = self.model.objects.get(pk=object_id)
    # perform domain workflow
    return redirect("admin:app_model_change", object_id)
```

### 4) Submit-line action

```python
@action(description=_("Save and publish"), permissions=["publish"])
def save_and_publish(self, request, obj):
    obj.is_published = True
```

## Register actions

```python
class OrderAdmin(BaseModelAdmin):
    actions_list = ["rebuild_cache"]
    actions_row = ["approve_row"]
    actions_detail = ["send_email"]
    actions_submit_line = ["save_and_publish"]
```

## Filters

```python
from unfold.contrib.filters.admin import (
    RangeDateFilter,
    RangeNumericFilter,
    ChoicesDropdownFilter,
    RelatedDropdownFilter,
    BooleanRadioFilter,
)


class OrderAdmin(BaseModelAdmin):
    list_filter_submit = True
    list_filter = [
        ("created_at", RangeDateFilter),
        ("total", RangeNumericFilter),
        ("status", ChoicesDropdownFilter),
        ("customer", RelatedDropdownFilter),
        ("is_paid", BooleanRadioFilter),
    ]
```

## Conditional fields and tabs

```python
class CustomerAdmin(BaseModelAdmin):
    conditional_fields = {
        "company_name": "account_type == 'business'",
        "tax_id": "account_type == 'business'",
    }
    fieldsets = [
        (None, {"fields": ["name", "email"]}),
        ("Business", {"classes": ["tab"], "fields": ["account_type", "company_name", "tax_id"]}),
        ("Security", {"classes": ["tab"], "fields": ["is_active"]}),
    ]
```

## Gotchas

- Keep `list_filter_submit = True` for text/date/numeric inputs.
- Keep action `url_path` unique in the same admin.
- Prefer explicit permission methods (`has_<permission>_permission`) for dynamic rules.
