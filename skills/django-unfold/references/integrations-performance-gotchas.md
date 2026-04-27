# Integrations, Performance, and Gotchas

## Integration patterns

### import-export

```python
from import_export.admin import ImportExportModelAdmin
from unfold.admin import ModelAdmin
from unfold.contrib.import_export.forms import ImportForm, SelectableFieldsExportForm


class ProductAdmin(ImportExportModelAdmin, ModelAdmin):
    import_form_class = ImportForm
    export_form_class = SelectableFieldsExportForm
```

### django-guardian / simple-history / djangoql

```python
class CustomerAdmin(DjangoQLSearchMixin, SimpleHistoryAdmin, GuardedModelAdmin, ModelAdmin):
    pass
```

Keep `ModelAdmin` last.

## Query performance defaults

```python
def get_queryset(self, request):
    return (
        super()
        .get_queryset(request)
        .select_related("customer", "owner")
        .prefetch_related("items", "tags")
    )
```

Use list-level optimizations before adding rich display decorators.

## Large table defaults

```python
from unfold.paginator import InfinitePaginator


class EventAdmin(ModelAdmin):
    paginator = InfinitePaginator
    show_full_result_count = False
    list_per_page = 30
```

## Operational checklist

1. Verify action permissions for list/row/detail/submit actions.
2. Verify command palette search results and links.
3. Verify sidebar callbacks do not trigger heavy queries.
4. Verify dataset pagination and tab behavior.
5. Verify changelist query count on realistic sample size.

## Common failure modes

- Slow admin due to missing `select_related`/`prefetch_related`.
- Filter UX broken because `list_filter_submit` is missing.
- Action endpoint conflicts due to duplicated `url_path`.
- Badge callbacks doing expensive counts on every request.
- Unintended form warnings with `warn_unsaved_form` on heavily interactive inlines.

## External references

- Docs: https://unfoldadmin.com/docs/
- Features: https://unfoldadmin.com/features/
- Formula demo repo: https://github.com/unfoldadmin/formula
- Package versions: https://pypi.org/project/django-unfold/
