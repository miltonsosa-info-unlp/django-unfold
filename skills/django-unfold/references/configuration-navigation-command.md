# Configuration, Navigation, and Command Palette

## Base `UNFOLD` settings

```python
from django.templatetags.static import static
from django.urls import reverse_lazy
from django.utils.translation import gettext_lazy as _


UNFOLD = {
    "SITE_TITLE": _("Operations Admin"),
    "SITE_HEADER": _("Operations Admin"),
    "SITE_SUBHEADER": _("Internal tools"),
    "SITE_SYMBOL": "dashboard",
    "SITE_URL": "/",
    "SHOW_HISTORY": True,
    "SHOW_VIEW_ON_SITE": True,
    "THEME": None,  # auto light/dark
    "BORDER_RADIUS": "6px",
    "COLORS": {
        "primary": {
            "50": "238 242 255",
            "100": "224 231 255",
            "200": "199 210 254",
            "300": "165 180 252",
            "400": "129 140 248",
            "500": "99 102 241",
            "600": "79 70 229",
            "700": "67 56 202",
            "800": "55 48 163",
            "900": "49 46 129",
            "950": "30 27 75",
        },
    },
    "ENVIRONMENT": "config.settings.environment_callback",
    "DASHBOARD_CALLBACK": "project.admin.dashboard_callback",
    "STYLES": [lambda request: static("admin/custom.css")],
    "SCRIPTS": [lambda request: static("admin/custom.js")],
}
```

## Sidebar pattern (recommended default)

```python
UNFOLD["SIDEBAR"] = {
    "show_search": True,
    "show_all_applications": True,
    "command_search": True,
    "navigation": [
        {
            "title": _("Main"),
            "items": [
                {
                    "title": _("Dashboard"),
                    "icon": "dashboard",
                    "link": reverse_lazy("admin:index"),
                },
                {
                    "title": _("Orders"),
                    "icon": "shopping_cart",
                    "link": reverse_lazy("admin:shop_order_changelist"),
                    "badge": "project.admin.badges.pending_orders_badge",
                    "badge_variant": "warning",
                },
            ],
        },
    ],
}
```

## Tabs pattern

```python
UNFOLD["TABS"] = [
    {
        "models": ["shop.order", {"name": "shop.invoice", "detail": True}],
        "items": [
            {"title": _("Orders"), "link": reverse_lazy("admin:shop_order_changelist")},
            {"title": _("Invoices"), "link": reverse_lazy("admin:shop_invoice_changelist")},
        ],
    }
]
```

## Command palette

```python
UNFOLD["COMMAND"] = {
    "search_models": True,
    "search_callback": "project.admin.command.search_callback",
    "show_history": True,
}
```

```python
from unfold.dataclasses import SearchResult


def search_callback(request, search_term):
    results = []
    if "queue" in search_term.lower():
        results.append(
            SearchResult(
                title="Queues",
                description="Open background jobs panel",
                link="/admin/ops/job/",
                icon="queue",
            )
        )
    return results
```

## Environment badge callback

```python
from django.conf import settings
from django.utils.translation import gettext_lazy as _


def environment_callback(request):
    if settings.DEBUG:
        return _("Development"), "danger"
    if "staging" in request.get_host():
        return _("Staging"), "warning"
    return None
```

## Decision hints

- Use tabs for cross-model navigation.
- Use command palette for cross-model search and quick actions.
- Keep sidebar callbacks lightweight (cache or cheap query).
