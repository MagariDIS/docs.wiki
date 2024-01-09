## DEBIの設定

### 構成[](https://github.com/MagariDIS/docs/wiki#configuration "Direct link to Configuration")

アプリケーションを構成するには、`debi_config.py`ファイル を作成する必要があります。

`debi_config.py`のフルパスを指定する環境変数`DEBI_CONFIG_PATH`を作成します。

```
DEBI_CONFIG_PATH<=/app/debi_config.py
```

以下は、ファイルに設定できるパラメーターのほんの一部です。`debi_config.py`

```
## DEBI2 Customs
LOGO_TOOLTIP = "DI-Square Dashboard"
EMAIL_NOTIFICATIONS = True  # all the emails are sent using dryrun
SMTP_HOST = "xxx.xxx.xxx.xxx"
SMTP_STARTTLS = True
SMTP_SSL = True
SMTP_USER = ""
SMTP_PORT = 995
SMTP_PASSWORD = ""
SMTP_MAIL_FROM = ""
SECRET_KEY = "YOUR_OWN_RANDOM_GENERATED_SECRET_KEY"

BABEL_DEFAULT_LOCALE = "ja"
```

ソースコードの`/debi/debi_config.py`で定義されているすべてのパラメーターと既定値は、ローカルで設定できる`/app/debi_config.py`設定があります。

詳しくはDEBI 2.0が使用するWebフレームワークであるFlask App Builder[Flask App Builder のドキュメント](https://flask-appbuilder.readthedocs.org/en/latest/config.html)を参照してください。

-   `SQLALCHEMY_DATABASE_URI`: デフォルトでは ~/.debi/debi.db に格納されます。
-   `SECRET_KEY`: 長いランダムな文字列に

CSRFからエンドポイントを除外する必要がある場合(たとえば、カスタム認証ポストバックエンドポイントを実行している場合)、 エンドポイントは以下に追加できます。`WTF_CSRF_EXEMPT_LIST`

```
WTF_CSRF_EXEMPT_LIST = [‘’]
```

### SECRET_KEYの指定

#### 初期SECRET_KEYの追加

DEBI 2.0 を起動するには、ユーザー指定のSECRET_KEYが必要です。この要件は、セキュアな構成を強制するためにバージョン 2.1.0 で追加されました。次のような強力なSECRET_KEYをファイルに追加します。like:`debi_config.py`

```
SECRET_KEY = 'YOUR_OWN_RANDOM_GENERATED_SECRET_KEY'
```

セキュアキーは、`openssl rand -base64 42`  で生成できます。

#### 新しいSECRET_KEYへのローテーション

既存のSECRET_KEYを変更する場合は、既存のSECRET_KEYをファイルに追加し、新しいキーを として指定します。

 DEBI 2.0 application container:`debi_config.py``PREVIOUS_SECRET_KEY =` `SECRET_KEY =`

コマンドプロンプトから、debi コマンドにてshellを起動して現在のSECRET_KEYを見つけることができます
```
debi shell
from flask import current_app; print(current_app.config["SECRET_KEY"])
```

Save your with these values and then run .`debi_config.py``debi re-encrypt-secrets`

### [production metastore](https://github.com/MagariDIS/docs/wiki#using-a-production-metastore "Direct link to Using a production metastore")の使用

デフォルトでは、SQLite を使用するように構成されています (RDBのインストールが不要な簡単で迅速な開始方法)。ただし、本番環境では、 SQLite の使用は、セキュリティ、スケーラビリティ、およびデータの整合性の理由からお勧めしません。

サポートされているデータベースエンジンのみを使用し、別の データベースエンジンは、別のホストまたはコンテナ上にあります。

次のデータベースエンジン/バージョンをサポートしています。

| Database Engine | Supported Versions |
| --- | --- |
| [PostgreSQL](https://www.postgresql.org/) | 10.X, 11.X, 12.X, 13.X, 14.X, 15.X |
| [MySQL](https://www.mysql.com/) | 5.7, 8.X |

`SQLALCHEMY_DATABASE_URI`にて次のデータベース ドライバと接続文字列を使用します。:

| Database | PyPI package | 接続文字列 |
| --- | --- | --- |
| [PostgreSQL](https://www.postgresql.org/) | `pip install psycopg2` | `postgresql://<UserName>:<DBPassword>@<Database Host>/<Database Name>` |
| [MySQL](https://www.mysql.com/) | `pip install mysqlclient` | `mysql://<UserName>:<DBPassword>@<Database Host>/<Database Name>` |


### WSGI HTTPサーバ上での実行

 debug時などは下記コマンドにて NGINX 実行できますが、
 
```
  debi run -p 8088 --with-threads --reload --debugger --host=0.0.0.0
```

Gunicorn 非同期モードで使用することをお勧めします。

```
./docker//run-server.sh
```


 Gunicorn を使用していない場合は、`debi_config.py`ファイルにて
 `flask-compress``COMPRESS_REGISTER = False`
を設定して使用を無効にすることができます。


Refer to the [Gunicorn documentation](https://docs.gunicorn.org/en/stable/design.html) for more information. _Note that the development web server (`debi run` or `flask run`) is not intended for production use._

### HTTPS 設定

ロードバランサーまたはリバースプロキシ(nginxなど)を介してHTTPSアップストリームを設定し、トラフィックがSupersetアプリケーションに到達する前にSSL/TLSオフロードを実行できます。この設定では、Alerts & Reportsのチャートのスナップショットを撮るCeleryワーカーからのローカルトラフィックは、イングレスポイントの背後からURLでSupersetにアクセスできます。
Gunicorn(Python Webサーバー)の場合 [SSL in Gunicorn](https://docs.gunicorn.org/en/stable/settings.html#ssl) 

リバースプロキシを使用してSSL暗号化を提供する場合は`X-Forwarded-For/X-Forwarded-Proto`と明示的な定義が必要です。

`debi_config.py`ファイルにて次のように設定できます。

`ENABLE_PROXY_FIX = True`


### カスタム OAuth2 構成
DEBI 2.0 は Flask-AppBuilder (FAB) 上に構築されており、多くのプロバイダーを (Google、Azureなど)を介して接続するように構成を OAuth2 承認サーバー実装に置き換えます。

使用するには pip package [`Authlib`](https://authlib.org/) 導入が必要です。


`debi_config.py`　ファイルの変更箇所

```
from flask_appbuilder.security.manager import AUTH_OAUTH

# Set the authentication type to OAuth
AUTH_TYPE = AUTH_OAUTH

OAUTH_PROVIDERS = [
    {   'name':'egaSSO',
        'token_key':'access_token', # Name of the token in the response of access_token_url
        'icon':'fa-address-card',   # Icon for the provider
        'remote_app': {
            'client_id':'myClientId',  # Client Id (Identify Superset application)
            'client_secret':'MySecret', # Secret for this Client Id (Identify Superset application)
            'client_kwargs':{
                'scope': 'read'               # Scope for the Authorization
            },
            'access_token_method':'POST',    # HTTP Method to call access_token_url
            'access_token_params':{        # Additional parameters for calls to access_token_url
                'client_id':'myClientId'
            },
            'jwks_uri':'https://myAuthorizationServe/adfs/discovery/keys', # may be required to generate token
            'access_token_headers':{    # Additional headers for calls to access_token_url
                'Authorization': 'Basic Base64EncodedClientIdAndSecret'
            },
            'api_base_url':'https://myAuthorizationServer/oauth2AuthorizationServer/',
            'access_token_url':'https://myAuthorizationServer/oauth2AuthorizationServer/token',
            'authorize_url':'https://myAuthorizationServer/oauth2AuthorizationServer/authorize'
        }
    }
]

# Will allow user self registration, allowing to create Flask users from Authorized User
AUTH_USER_REGISTRATION = True

# The default user self registration role
AUTH_USER_REGISTRATION_ROLE = "Public"
```

`oauth_user_info`を拡張してオーバーライドする `CustomSsoSecurityManager`を作成します。

```
class CustomSsoSecurityManager(SupersetSecurityManager):

    def oauth_user_info(self, provider, response=None):
        logging.debug("Oauth2 provider: {0}.".format(provider))
        if provider == 'egaSSO':
            # As example, this line request a GET to base_url + '/' + userDetails with Bearer  Authentication,
    # and expects that authorization server checks the token, and response with user details
            me = self.appbuilder.sm.oauth_remotes[provider].get('userDetails').data
            logging.debug("user_data: {0}".format(me))
            return { 'name' : me['name'], 'email' : me['email'], 'id' : me['user_name'], 'username' : me['user_name'], 'first_name':'', 'last_name':''}
    ...
```



### LDAP 認証

FAB は、LDAP サーバーに対するユーザー資格情報の認証をサポートしています。 LDAP を使用するには、[python-ldap](https://www.python-ldap.org/en/latest/installing.html) パッケージをインストールする必要があります。 詳細については[、FAB の LDAP ドキュメント](https://flask-appbuilder.readthedocs.io/en/latest/security.html#authentication-ldap)を参照してください。

### LDAPまたはOAUTHグループをDEBI・ロール[](https://github.com/MagariDIS/docs/wiki#mapping-ldap-or-oauth-groups-to-debi-roles "Direct link to Mapping LDAP or OAUTH groups to DEBI 2.0 roles")にマッピングする

Flask-AppBuilder のAUTH\_ROLES\_MAPPINGは、LDAP/OAUTH グループ名から FAB ロールにマッピングするディクショナリです。 これは、LDAPまたはOAuthを使用して認証するユーザーにロールを割り当てるために使用されます。

#### OAUTHグループをDEBI・ロール[](https://github.com/MagariDIS/docs/wiki#mapping-oauth-groups-to-debi-roles "Direct link to Mapping OAUTH groups to DEBI 2.0 roles")にマッピングする

次のAUTH\_ROLES\_MAPPINGディクショナリは、OAUTHグループ「debi\_users」をDEBIロール「Gamma」および「Alpha」にマッピングし、OAUTHグループ「debi\_admins」をDEBIロール「Admin」にマッピングします。

AUTH\_ROLES\_MAPPING = { "debi\_users": \["ガンマ","アルファ"\], "debi\_admins": \["管理者"\], }

#### LDAPグループからDEBI・ロール[](https://github.com/MagariDIS/docs/wiki#mapping-ldap-groups-to-debi-roles "Direct link to Mapping LDAP groups to DEBI 2.0 roles")へのマッピング

次のAUTH\_ROLES\_MAPPINGディクショナリは、LDAP DN "cn=debi\_users,ou=groups,dc=example,dc=com" をDEBIロール "Gamma" と "Alpha" にマップし、LDAP DN "cn=debi\_admins,ou=groups,dc=example,dc=com" をDEBIロール "Admin" にマップします。

AUTH\_ROLES\_MAPPING = { "cn=debi\_users,ou=groups,dc=example,dc=com": \["ガンマ","アルファ"\], "cn=debi\_admins,ou=groups,dc=example,dc=com": \["管理者"\], }

注:これにはAUTH\_LDAP\_SEARCHを設定する必要があります。詳しくは、(FAB Security documentation)\[https://flask-appbuilder.readthedocs.io/en/latest/security.html\]を参照してください。

#### SSOログイン時にDEBIユーザーロールと同期する

また、AUTH\_ROLES\_SYNC\_AT\_LOGIN構成変数を使用して、Flask-AppBuilder がユーザーのロールを LDAP/OAUTH グループと同期する頻度を制御することもできます。AUTH\_ROLES\_SYNC\_AT\_LOGIN が True に設定されている場合、Flask-AppBuilder はユーザーがログインするたびにユーザーのロールを同期します。AUTH\_ROLES\_SYNC\_AT\_LOGIN が False に設定されている場合、Flask-AppBuilder は、ユーザーの初回登録時にのみユーザーのロールを同期します。

### Flask アプリの構成フック[](https://github.com/MagariDIS/docs/wiki#flask-app-configuration-hook "Direct link to Flask app Configuration Hook")

`FLASK_APP_MUTATOR`は、ご使用の環境で提供できる構成機能であり、 appオブジェクトであり、任意の方法で変更できます。たとえば、セットアップ セッションの Cookie の有効期限を 24 時間に追加します。`FLASK_APP_MUTATOR``debi_config.py`

```
from flask import session
from flask import Flask


def make_session_permanent():
    '''
    Enable maxAge for the cookie 'session'
    '''
    session.permanent = True

# Set up max age of session to 24 hours
PERMANENT_SESSION_LIFETIME = timedelta(hours=24)
def FLASK_APP_MUTATOR(app: Flask) -> None:
    app.before_request_funcs.setdefault(None, []).append(make_session_permanent)

```

