# Keywords: creds_manager.py

## File
`autogpt_platform/backend/backend/integrations/creds_manager.py`

## Keywords Index

- **IntegrationCredentialsManager**: Identifier: IntegrationCredentialsManager [↗](creds_manager.py_docs.md#integrationcredentialsmanager)
- **__init__**: Identifier: __init__ [↗](creds_manager.py_docs.md#--init--)
- **locks**: Identifier: locks [↗](creds_manager.py_docs.md#locks)
- **create**: Identifier: create [↗](creds_manager.py_docs.md#create)
- **exists**: Identifier: exists [↗](creds_manager.py_docs.md#exists)
- **get**: Identifier: get [↗](creds_manager.py_docs.md#get)
- **acquire**: Identifier: acquire [↗](creds_manager.py_docs.md#acquire)
- **docstring**: Identifier: docstring [↗](creds_manager.py_docs.md#docstring)
- **cached_getter**: Identifier: cached_getter [↗](creds_manager.py_docs.md#cached-getter)
- **get_credentials**: Identifier: get_credentials [↗](creds_manager.py_docs.md#get-credentials)
- **refresh_if_needed**: Identifier: refresh_if_needed [↗](creds_manager.py_docs.md#refresh-if-needed)
- **update**: Identifier: update [↗](creds_manager.py_docs.md#update)
- **delete**: Identifier: delete [↗](creds_manager.py_docs.md#delete)
- **_acquire_lock**: Identifier: _acquire_lock [↗](creds_manager.py_docs.md#-acquire-lock)
- **_locked**: Identifier: _locked [↗](creds_manager.py_docs.md#-locked)
- **release_all_locks**: Identifier: release_all_locks [↗](creds_manager.py_docs.md#release-all-locks)
- **_get_provider_oauth_handler**: Identifier: _get_provider_oauth_handler [↗](creds_manager.py_docs.md#-get-provider-oauth-handler)
- **logging**: Import: logging [↗](creds_manager.py_docs.md#logging)
- **os**: Import: os [↗](creds_manager.py_docs.md#os)
- **contextlib**: Import: contextlib [↗](creds_manager.py_docs.md#contextlib)
- **asynccontextmanager**: Import: asynccontextmanager [↗](creds_manager.py_docs.md#asynccontextmanager)
- **datetime**: Import: datetime [↗](creds_manager.py_docs.md#datetime)
- **typing**: Import: typing [↗](creds_manager.py_docs.md#typing)
- **TYPE_CHECKING**: Import: TYPE_CHECKING [↗](creds_manager.py_docs.md#type-checking)
- **autogpt_libs.utils.synchronize**: Import: autogpt_libs.utils.synchronize [↗](creds_manager.py_docs.md#autogpt-libs-utils-synchronize)
- **AsyncRedisKeyedMutex**: Import: AsyncRedisKeyedMutex [↗](creds_manager.py_docs.md#asyncrediskeyedmutex)
- **redis.asyncio.lock**: Import: redis.asyncio.lock [↗](creds_manager.py_docs.md#redis-asyncio-lock)
- **Lock**: Import: Lock [↗](creds_manager.py_docs.md#lock)
- **backend.data.model**: Import: backend.data.model [↗](creds_manager.py_docs.md#backend-data-model)
- **Credentials**: Import: Credentials [↗](creds_manager.py_docs.md#credentials)
- **backend.data.redis_client**: Import: backend.data.redis_client [↗](creds_manager.py_docs.md#backend-data-redis-client)
- **get_redis_async**: Import: get_redis_async [↗](creds_manager.py_docs.md#get-redis-async)
- **backend.integrations.credentials_store**: Import: backend.integrations.credentials_store [↗](creds_manager.py_docs.md#backend-integrations-credentials-store)
- **IntegrationCredentialsStore**: Import: IntegrationCredentialsStore [↗](creds_manager.py_docs.md#integrationcredentialsstore)
- **backend.integrations.oauth**: Import: backend.integrations.oauth [↗](creds_manager.py_docs.md#backend-integrations-oauth)
- **CREDENTIALS_BY_PROVIDER**: Import: CREDENTIALS_BY_PROVIDER [↗](creds_manager.py_docs.md#credentials-by-provider)
- **backend.integrations.providers**: Import: backend.integrations.providers [↗](creds_manager.py_docs.md#backend-integrations-providers)
- **ProviderName**: Import: ProviderName [↗](creds_manager.py_docs.md#providername)
- **backend.util.exceptions**: Import: backend.util.exceptions [↗](creds_manager.py_docs.md#backend-util-exceptions)
- **MissingConfigError**: Import: MissingConfigError [↗](creds_manager.py_docs.md#missingconfigerror)
- **backend.util.settings**: Import: backend.util.settings [↗](creds_manager.py_docs.md#backend-util-settings)
- **Settings**: Import: Settings [↗](creds_manager.py_docs.md#settings)
- **BaseOAuthHandler**: Import: BaseOAuthHandler [↗](creds_manager.py_docs.md#baseoauthhandler)
- **being**: Import: being [↗](creds_manager.py_docs.md#being)
- **blocking**: Import: blocking [↗](creds_manager.py_docs.md#blocking)


---
*Total keywords extracted: 45*
*Generated: 2025-11-15T12:56:31.533991*
