
## Permission

- [has_perm で settings.AUTHENTICATION_BACKENDSを使ってオブジェクトへのパーミッションを評価
](https://github.com/hdknr/annotated-django/commit/2b1e2249cf7632a8b029b1c32948fe23f976cca5)
- [マイグレーションの時にモデルパーミッションを登録する](https://github.com/hdknr/annotated-django/commit/153eba99ead81b84722829c350f0e03fa2cfc60b)
- [セッションキーよりユーザーを特定](https://github.com/hdknr/annotated-django/commit/631428776fafe082a76062a3ec3152925d042b00)
- [COOKIEよりセッションオブジェクトを生成
](https://github.com/hdknr/annotated-django/commit/28e42b28b9cd967f6f044ac4dee08b0a23f454e3)
- [content_type + codename でパーミッション管理されている](https://github.com/hdknr/annotated-django/commit/00bc14cd4b7fb4242f021a3731ddd98cefe3315c)
- [has_module_permissionはユーザーがモデルに対して持っているパーミッションのうちどれかのapp_labelが合えばTrue](https://github.com/hdknr/annotated-django/commit/86703ba156fe0721037d4c6e45d1e4e96a1f5779)
- [パーミッションmixinで確認(has_perm, has_perms, has_module_perms)](https://github.com/hdknr/annotated-django/commit/257bc2239d958f9f4963288247c7d34ca7e26fa8)
- [パーミッションモデル](https://github.com/hdknr/annotated-django/commit/2b106104e0f2eb3f88592ef0aab41c9170bcbadc)
- [AbstractUser は PermissionsMixin によりパーミッション判定を実装する](https://github.com/hdknr/annotated-django/commit/0a70dd68ddd93697e2928e522f89f3bfe89974d5)
- [ビューのパーミッションチェック](https://github.com/hdknr/annotated-django/commit/425a72cc0cd1e2affd7eb7ddf804c120e3eaf4a8)
- [デフォルトのパーミッション名(Permission.name)](https://github.com/hdknr/annotated-django/commit/da2ee96d9fa58cab6e78c1bbe985cbc9cb106051)
~~~py
In [1]: from django.contrib.auth.models import User

In [2]: User.objects.last().has_perm('auth.change_user')
Out[2]: False

In [3]: User.objects.first().has_perm('auth.change_user')
Out[3]: True
~~~

- get_by_natural_key
~~~py
In [5]: Permission.objects.get_by_natural_key('change_user', 'auth', 'user')
Out[5]: <Permission: auth | user | Can change user>
~~~

### 認証バックエンド

- [認証バックエンド has_perm でユーザーのパーミッションを確認する](https://github.com/hdknr/annotated-django/commit/2b015c3e4930ab09bf18e28abc89bfeb3e7c0ffd)

## Session

- [最後のアクセスdatetimeはセッションでわかるか?](https://github.com/hdknr/annotated-django/commit/e79979bbb8fd12ecf56442442c81aa27478d718e)

## パスワード

- [検証](https://github.com/hdknr/annotated-django/commit/ec6f0d554255b2307411a620cd1f7a170f4b2615)