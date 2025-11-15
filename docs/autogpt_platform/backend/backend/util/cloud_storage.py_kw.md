# Keywords: cloud_storage.py

## File
`autogpt_platform/backend/backend/util/cloud_storage.py`

## Keywords Index

- **CloudStorageConfig**: Identifier: CloudStorageConfig [↗](cloud_storage.py_docs.md#cloudstorageconfig)
- **__init__**: Identifier: __init__ [↗](cloud_storage.py_docs.md#--init--)
- **CloudStorageHandler**: Identifier: CloudStorageHandler [↗](cloud_storage.py_docs.md#cloudstoragehandler)
- **_get_async_gcs_client**: Identifier: _get_async_gcs_client [↗](cloud_storage.py_docs.md#-get-async-gcs-client)
- **gcloud**: Identifier: gcloud [↗](cloud_storage.py_docs.md#gcloud)
- **close**: Identifier: close [↗](cloud_storage.py_docs.md#close)
- **__aenter__**: Identifier: __aenter__ [↗](cloud_storage.py_docs.md#--aenter--)
- **__aexit__**: Identifier: __aexit__ [↗](cloud_storage.py_docs.md#--aexit--)
- **_get_sync_gcs_client**: Identifier: _get_sync_gcs_client [↗](cloud_storage.py_docs.md#-get-sync-gcs-client)
- **parse_cloud_path**: Identifier: parse_cloud_path [↗](cloud_storage.py_docs.md#parse-cloud-path)
- **is_cloud_path**: Identifier: is_cloud_path [↗](cloud_storage.py_docs.md#is-cloud-path)
- **store_file**: Identifier: store_file [↗](cloud_storage.py_docs.md#store-file)
- **_store_file_gcs**: Identifier: _store_file_gcs [↗](cloud_storage.py_docs.md#-store-file-gcs)
- **retrieve_file**: Identifier: retrieve_file [↗](cloud_storage.py_docs.md#retrieve-file)
- **_retrieve_file_gcs**: Identifier: _retrieve_file_gcs [↗](cloud_storage.py_docs.md#-retrieve-file-gcs)
- **_validate_file_access**: Identifier: _validate_file_access [↗](cloud_storage.py_docs.md#-validate-file-access)
- **generate_signed_url**: Identifier: generate_signed_url [↗](cloud_storage.py_docs.md#generate-signed-url)
- **_generate_signed_url_gcs**: Identifier: _generate_signed_url_gcs [↗](cloud_storage.py_docs.md#-generate-signed-url-gcs)
- **delete_expired_files**: Identifier: delete_expired_files [↗](cloud_storage.py_docs.md#delete-expired-files)
- **_delete_expired_files_gcs**: Identifier: _delete_expired_files_gcs [↗](cloud_storage.py_docs.md#-delete-expired-files-gcs)
- **delete_if_expired**: Identifier: delete_if_expired [↗](cloud_storage.py_docs.md#delete-if-expired)
- **check_file_expired**: Identifier: check_file_expired [↗](cloud_storage.py_docs.md#check-file-expired)
- **_check_file_expired_gcs**: Identifier: _check_file_expired_gcs [↗](cloud_storage.py_docs.md#-check-file-expired-gcs)
- **get_cloud_storage_handler**: Identifier: get_cloud_storage_handler [↗](cloud_storage.py_docs.md#get-cloud-storage-handler)
- **shutdown_cloud_storage_handler**: Identifier: shutdown_cloud_storage_handler [↗](cloud_storage.py_docs.md#shutdown-cloud-storage-handler)
- **cleanup_expired_files_async**: Identifier: cleanup_expired_files_async [↗](cloud_storage.py_docs.md#cleanup-expired-files-async)
- **uses**: Identifier: uses [↗](cloud_storage.py_docs.md#uses)
- **asyncio**: Import: asyncio [↗](cloud_storage.py_docs.md#asyncio)
- **logging**: Import: logging [↗](cloud_storage.py_docs.md#logging)
- **os.path**: Import: os.path [↗](cloud_storage.py_docs.md#os-path)
- **uuid**: Import: uuid [↗](cloud_storage.py_docs.md#uuid)
- **datetime**: Import: datetime [↗](cloud_storage.py_docs.md#datetime)
- **typing**: Import: typing [↗](cloud_storage.py_docs.md#typing)
- **Tuple**: Import: Tuple [↗](cloud_storage.py_docs.md#tuple)
- **aiohttp**: Import: aiohttp [↗](cloud_storage.py_docs.md#aiohttp)
- **gcloud.aio**: Import: gcloud.aio [↗](cloud_storage.py_docs.md#gcloud-aio)
- **storage**: Import: storage [↗](cloud_storage.py_docs.md#storage)
- **google.cloud**: Import: google.cloud [↗](cloud_storage.py_docs.md#google-cloud)
- **backend.util.settings**: Import: backend.util.settings [↗](cloud_storage.py_docs.md#backend-util-settings)
- **Config**: Import: Config [↗](cloud_storage.py_docs.md#config)
- **settings**: Import: settings [↗](cloud_storage.py_docs.md#settings)
- **cloud**: Import: cloud [↗](cloud_storage.py_docs.md#cloud)
- **Google**: Import: Google [↗](cloud_storage.py_docs.md#google)
- **path**: Import: path [↗](cloud_storage.py_docs.md#path)
- **GCS**: Import: GCS [↗](cloud_storage.py_docs.md#gcs)
- **matching**: Import: matching [↗](cloud_storage.py_docs.md#matching)
- **GET**: Constant: GET [↗](cloud_storage.py_docs.md#get)


---
*Total keywords extracted: 47*
*Generated: 2025-11-15T12:56:31.701127*
