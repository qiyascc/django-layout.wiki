## Sistem Tələbləri

- Python 3.10+: python --version ilə yoxlamaq
- Poetry: Paket idarə sistemi
- Git: Versiya nəzarəti

## Layihənin Yüklənməsi
```
django-admin startproject \
  --template=https://github.com/qiyascc/django-layout/zipball/main \
  --extension=py,md,gitignore,yaml,json,toml \
  --name=Makefile \
  YOUR_PROJECT_NAME
```

## Virtual Environment Qurulumu
Poetry ilə avtomatik virtual mühit yaradılması:
```
pip install poetry
cd YOUR_PROJECT_NAME
poetry shell
poetry install --no-dev
```
## İlkin Konfiqurasiyalar
``.env`` faylı nümunəsi:
```
DJANGO_SECRET_KEY=your-secret-key-here
DJANGO_DEBUG=True
```
