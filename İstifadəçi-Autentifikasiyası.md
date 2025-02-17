## Custom User Model
**models.py**  daxilində:

```
from django.contrib.auth.models import AbstractUser

class CustomUser(AbstractUser):
    phone = models.CharField(max_length=20)
```

## Social Auth İnteqrasiyası

- Google Auth
- Facebook Login
- GitHub OAuth