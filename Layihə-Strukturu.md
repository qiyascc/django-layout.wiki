## Əsas Qovluqlar
```
project_name/
├── apps/              # Custom applications
├── settings/         # Konfiqurasiya ayarları
│   ├── base.py       # Ümumi konfiqlər
│   ├── dev.py        # Development ayarları
│   └── prod.py       # Production ayarları
├── routers.py        # DB routing məntiqi
└── templates/        # HTML şablonlar
```

## Statik Faylların İdarəsi

- **Static:** CSS, JS, şəkillər
- **Media:** İstifadəçi yükləmələri
- **STATIC_ROOT:** ``python manage.py collectstatic`` üçün