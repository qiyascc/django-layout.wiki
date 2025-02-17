## Docker İlə Deployment
**Dockerfile** tənzimləmələri:
```
FROM python:3.10-slim-buster
RUN poetry install --no-dev
CMD ["poetry", "run", "gunicorn", "project_name.wsgi:application"]
```
## Gunicorn Konfiqurasiyası
**gunicorn.conf.py** nümunəsi:
```
workers = 4
bind = "0.0.0.0:8000"
timeout = 120
```
