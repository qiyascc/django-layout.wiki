## Development Ayarları
**settings/dev.py** xüsusiyyətləri:

- DEBUG=True
- Bütün hostlara icazə
- Konsol üçün logging

## Production Konfiqurasiyaları
**settings/prod.py** təhlükəsizlik ayarları:
```
DEBUG = False
ALLOWED_HOSTS = ['example.com']
SECURE_HSTS_SECONDS = 31536000
CSRF_COOKIE_SECURE = True
```