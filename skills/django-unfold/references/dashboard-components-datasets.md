# Dashboard, Components, Sections, and Datasets

## Architecture defaults

- Split dashboard code into:
  - data providers (query logic),
  - component classes/templates (presentation),
  - settings callback (composition).
- Keep heavy queries out of templates.

## Dashboard callback

```python
def dashboard_callback(request, context):
    context["kpis"] = {
        "active_users": User.objects.filter(is_active=True).count(),
        "pending_orders": Order.objects.filter(status="pending").count(),
    }
    return context
```

## Components

```python
from django.template.loader import render_to_string
from unfold.components import BaseComponent, register_component


@register_component
class ActiveUsersComponent(BaseComponent):
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["children"] = render_to_string(
            "admin/components/kpi_card.html",
            {"title": "Active users", "value": User.objects.filter(is_active=True).count()},
        )
        return context
```

## Sections for changelist context

```python
from unfold.sections import TableSection, TemplateSection


class RecentOrdersSection(TableSection):
    related_name = "order_set"
    fields = ["id", "status", "total"]
    height = 360


class OrdersChartSection(TemplateSection):
    template_name = "admin/sections/orders_chart.html"


class CustomerAdmin(ModelAdmin):
    list_sections = [RecentOrdersSection, OrdersChartSection]
    list_sections_classes = "lg:grid-cols-2"
```

## Datasets for change-form context

```python
from unfold.admin import ModelAdmin
from unfold.datasets import BaseDataset


class InvoiceDatasetAdmin(ModelAdmin):
    list_display = ["number", "status", "total", "created_at"]
    search_fields = ["number"]

    def get_queryset(self, request):
        parent = self.extra_context.get("object")
        if parent is None:
            return super().get_queryset(request).none()
        return super().get_queryset(request).filter(customer=parent)


class InvoiceDataset(BaseDataset):
    model = Invoice
    model_admin = InvoiceDatasetAdmin
    tab = True


class CustomerAdmin(ModelAdmin):
    change_form_datasets = [InvoiceDataset]
```

## Choosing inline vs section vs dataset

- Use inline for direct editing of a small related set.
- Use section for contextual information in changelist.
- Use dataset for searchable/paginated related listings inside change form.

## Performance checklist

- Add `select_related`/`prefetch_related` in dataset admin querysets.
- Cap inline page size with `per_page`.
- Use `InfinitePaginator` when list volumes are high.
