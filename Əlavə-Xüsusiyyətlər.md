## Django Alive Monitorinq
``urls.py`` daxilində:
```
path("-/", include("django_alive.urls"))
```

## REST API Dəstəyi
DRF konfiqurasiyası:
```
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ]
}
```