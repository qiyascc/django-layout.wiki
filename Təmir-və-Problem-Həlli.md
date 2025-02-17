## Təmir və Problem Həlli

- **ImportError:** Virtual mühitin aktivləşdirilməsi
- **Database Connection:** DB driver yoxlaması

## Logging Konfiqurasiyası
**settings/dev.py** nümunəsi:
```
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'django': {
            'level': 'DEBUG',
        },
    },
}
```


