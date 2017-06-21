# モデルフィールド

~~~py
from django.core.validators import RegexValidator

alphanumeric = RegexValidator(
    r'^[0-9a-zA-Z]*$', _('Only alphanumeric characters are allowed.'))

class Profile(models.Model):

    nickname = models.CharField(
        _('Nickname'), max_length=50, validators=[alphanumeric])
~~~