In the shell (`heroku run --app newamericadotorg python manage.py shell`)

```python
from django.contrib.auth import get_user_model
User = get_user_model()
for user in User.objects.filter(is_active=True):
  groups = ', '.join(user.groups.values_list('name',flat=True))
  print(f'{user.first_name};{user.last_name};{user.is_superuser};{groups}')
```

This will print a report of users with their permissions. Find and replace `;` to a tab and you can paste it into a spreadsheet