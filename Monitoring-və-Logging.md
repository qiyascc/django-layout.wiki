## Sentry İnteqrasiyası
**settings/prod.py** daxilində:
```
import sentry_sdk
sentry_sdk.init(dsn="your-dsn-here")
```

## Performans Metrikləri
- New Relic
- Prometheus + Grafana