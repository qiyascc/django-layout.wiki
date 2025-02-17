## Çoxdilli Dəstək

```
USE_I18N = True
LANGUAGES = [
    ('az', 'Azerbaijani'),
    ('en', 'English'),
]
```
## Tərcümə Prosesi

```
django-admin makemessages -l az
django-admin compilemessages
```