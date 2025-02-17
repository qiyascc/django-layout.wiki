## Mühit Dəyişənlərinin İdarəsi
**config.py** faylı:
```
from goodconf import GoodConf

class Settings(GoodConf):
    debug: bool = True
    secret_key: str = ""

config = Settings()
config.load()
```

## Database Routing
**routers.py** faylında çoxlu verilənlər bazası idarəsi:
```
class CoreRouter:
    def db_for_read(self, model, **hints):
        if model._meta.app_label == 'admin':
            return 'default'
        return 'apps'
```
