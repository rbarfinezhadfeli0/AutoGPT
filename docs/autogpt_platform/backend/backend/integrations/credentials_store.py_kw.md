# Keywords: credentials_store.py

## File
`autogpt_platform/backend/backend/integrations/credentials_store.py`

## Keywords Index

- **IntegrationCredentialsStore**: Identifier: IntegrationCredentialsStore [↗](credentials_store.py_docs.md#integrationcredentialsstore)
- **__init__**: Identifier: __init__ [↗](credentials_store.py_docs.md#--init--)
- **locks**: Identifier: locks [↗](credentials_store.py_docs.md#locks)
- **db_manager**: Identifier: db_manager [↗](credentials_store.py_docs.md#db-manager)
- **add_creds**: Identifier: add_creds [↗](credentials_store.py_docs.md#add-creds)
- **get_all_creds**: Identifier: get_all_creds [↗](credentials_store.py_docs.md#get-all-creds)
- **get_creds_by_id**: Identifier: get_creds_by_id [↗](credentials_store.py_docs.md#get-creds-by-id)
- **get_creds_by_provider**: Identifier: get_creds_by_provider [↗](credentials_store.py_docs.md#get-creds-by-provider)
- **get_authorized_providers**: Identifier: get_authorized_providers [↗](credentials_store.py_docs.md#get-authorized-providers)
- **update_creds**: Identifier: update_creds [↗](credentials_store.py_docs.md#update-creds)
- **delete_creds_by_id**: Identifier: delete_creds_by_id [↗](credentials_store.py_docs.md#delete-creds-by-id)
- **set_ayrshare_profile_key**: Identifier: set_ayrshare_profile_key [↗](credentials_store.py_docs.md#set-ayrshare-profile-key)
- **store_state_token**: Identifier: store_state_token [↗](credentials_store.py_docs.md#store-state-token)
- **_generate_code_challenge**: Identifier: _generate_code_challenge [↗](credentials_store.py_docs.md#-generate-code-challenge)
- **verify_state_token**: Identifier: verify_state_token [↗](credentials_store.py_docs.md#verify-state-token)
- **edit_user_integrations**: Identifier: edit_user_integrations [↗](credentials_store.py_docs.md#edit-user-integrations)
- **_set_user_integration_creds**: Identifier: _set_user_integration_creds [↗](credentials_store.py_docs.md#-set-user-integration-creds)
- **_get_user_integrations**: Identifier: _get_user_integrations [↗](credentials_store.py_docs.md#-get-user-integrations)
- **locked_user_integrations**: Identifier: locked_user_integrations [↗](credentials_store.py_docs.md#locked-user-integrations)
- **base64**: Import: base64 [↗](credentials_store.py_docs.md#base64)
- **hashlib**: Import: hashlib [↗](credentials_store.py_docs.md#hashlib)
- **secrets**: Import: secrets [↗](credentials_store.py_docs.md#secrets)
- **contextlib**: Import: contextlib [↗](credentials_store.py_docs.md#contextlib)
- **asynccontextmanager**: Import: asynccontextmanager [↗](credentials_store.py_docs.md#asynccontextmanager)
- **datetime**: Import: datetime [↗](credentials_store.py_docs.md#datetime)
- **typing**: Import: typing [↗](credentials_store.py_docs.md#typing)
- **Optional**: Import: Optional [↗](credentials_store.py_docs.md#optional)
- **autogpt_libs.utils.synchronize**: Import: autogpt_libs.utils.synchronize [↗](credentials_store.py_docs.md#autogpt-libs-utils-synchronize)
- **AsyncRedisKeyedMutex**: Import: AsyncRedisKeyedMutex [↗](credentials_store.py_docs.md#asyncrediskeyedmutex)
- **pydantic**: Import: pydantic [↗](credentials_store.py_docs.md#pydantic)
- **SecretStr**: Import: SecretStr [↗](credentials_store.py_docs.md#secretstr)
- **backend.data.db**: Import: backend.data.db [↗](credentials_store.py_docs.md#backend-data-db)
- **prisma**: Import: prisma [↗](credentials_store.py_docs.md#prisma)
- **backend.data.model**: Import: backend.data.model [↗](credentials_store.py_docs.md#backend-data-model)
- **backend.data.redis_client**: Import: backend.data.redis_client [↗](credentials_store.py_docs.md#backend-data-redis-client)
- **get_redis_async**: Import: get_redis_async [↗](credentials_store.py_docs.md#get-redis-async)
- **backend.util.settings**: Import: backend.util.settings [↗](credentials_store.py_docs.md#backend-util-settings)
- **Settings**: Import: Settings [↗](credentials_store.py_docs.md#settings)
- **an**: Import: an [↗](credentials_store.py_docs.md#an)
- **backend.data**: Import: backend.data [↗](credentials_store.py_docs.md#backend-data)
- **user**: Import: user [↗](credentials_store.py_docs.md#user)
- **backend.util.clients**: Import: backend.util.clients [↗](credentials_store.py_docs.md#backend-util-clients)
- **get_database_manager_async_client**: Import: get_database_manager_async_client [↗](credentials_store.py_docs.md#get-database-manager-async-client)
- **type**: Import: type [↗](credentials_store.py_docs.md#type)
- **the**: Import: the [↗](credentials_store.py_docs.md#the)
- **FAKE_API_KEY**: Constant: FAKE_API_KEY [↗](credentials_store.py_docs.md#fake-api-key)


---
*Total keywords extracted: 46*
*Generated: 2025-11-15T12:56:31.536820*
