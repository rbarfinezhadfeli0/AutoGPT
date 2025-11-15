# Keywords: cloud_storage_test.py

## File
`autogpt_platform/backend/backend/util/cloud_storage_test.py`

## Keywords Index

- **TestCloudStorageHandler**: Identifier: TestCloudStorageHandler [↗](cloud_storage_test.py_docs.md#testcloudstoragehandler)
- **config**: Identifier: config [↗](cloud_storage_test.py_docs.md#config)
- **handler**: Identifier: handler [↗](cloud_storage_test.py_docs.md#handler)
- **test_parse_cloud_path_gcs**: Identifier: test_parse_cloud_path_gcs [↗](cloud_storage_test.py_docs.md#test-parse-cloud-path-gcs)
- **test_parse_cloud_path_invalid**: Identifier: test_parse_cloud_path_invalid [↗](cloud_storage_test.py_docs.md#test-parse-cloud-path-invalid)
- **test_is_cloud_path**: Identifier: test_is_cloud_path [↗](cloud_storage_test.py_docs.md#test-is-cloud-path)
- **test_store_file_gcs**: Identifier: test_store_file_gcs [↗](cloud_storage_test.py_docs.md#test-store-file-gcs)
- **test_retrieve_file_gcs**: Identifier: test_retrieve_file_gcs [↗](cloud_storage_test.py_docs.md#test-retrieve-file-gcs)
- **test_retrieve_file_not_found**: Identifier: test_retrieve_file_not_found [↗](cloud_storage_test.py_docs.md#test-retrieve-file-not-found)
- **test_generate_signed_url_gcs**: Identifier: test_generate_signed_url_gcs [↗](cloud_storage_test.py_docs.md#test-generate-signed-url-gcs)
- **test_unsupported_provider**: Identifier: test_unsupported_provider [↗](cloud_storage_test.py_docs.md#test-unsupported-provider)
- **test_delete_expired_files_gcs**: Identifier: test_delete_expired_files_gcs [↗](cloud_storage_test.py_docs.md#test-delete-expired-files-gcs)
- **mock_download_metadata**: Identifier: mock_download_metadata [↗](cloud_storage_test.py_docs.md#mock-download-metadata)
- **test_check_file_expired_gcs**: Identifier: test_check_file_expired_gcs [↗](cloud_storage_test.py_docs.md#test-check-file-expired-gcs)
- **test_cleanup_expired_files_async**: Identifier: test_cleanup_expired_files_async [↗](cloud_storage_test.py_docs.md#test-cleanup-expired-files-async)
- **test_cleanup_expired_files_async_error**: Identifier: test_cleanup_expired_files_async_error [↗](cloud_storage_test.py_docs.md#test-cleanup-expired-files-async-error)
- **with**: Identifier: with [↗](cloud_storage_test.py_docs.md#with)
- **test_validate_file_access_system_files**: Identifier: test_validate_file_access_system_files [↗](cloud_storage_test.py_docs.md#test-validate-file-access-system-files)
- **test_validate_file_access_user_files_success**: Identifier: test_validate_file_access_user_files_success [↗](cloud_storage_test.py_docs.md#test-validate-file-access-user-files-success)
- **test_validate_file_access_user_files_no_user_id**: Identifier: test_validate_file_access_user_files_no_user_id [↗](cloud_storage_test.py_docs.md#test-validate-file-access-user-files-no-user-id)
- **test_validate_file_access_user_files_wrong_user**: Identifier: test_validate_file_access_user_files_wrong_user [↗](cloud_storage_test.py_docs.md#test-validate-file-access-user-files-wrong-user)
- **test_validate_file_access_legacy_files**: Identifier: test_validate_file_access_legacy_files [↗](cloud_storage_test.py_docs.md#test-validate-file-access-legacy-files)
- **test_validate_file_access_invalid_path**: Identifier: test_validate_file_access_invalid_path [↗](cloud_storage_test.py_docs.md#test-validate-file-access-invalid-path)
- **test_retrieve_file_with_authorization**: Identifier: test_retrieve_file_with_authorization [↗](cloud_storage_test.py_docs.md#test-retrieve-file-with-authorization)
- **test_store_file_with_user_id**: Identifier: test_store_file_with_user_id [↗](cloud_storage_test.py_docs.md#test-store-file-with-user-id)
- **test_store_file_with_graph_exec_id**: Identifier: test_store_file_with_graph_exec_id [↗](cloud_storage_test.py_docs.md#test-store-file-with-graph-exec-id)
- **test_store_file_with_both_user_and_exec_id**: Identifier: test_store_file_with_both_user_and_exec_id [↗](cloud_storage_test.py_docs.md#test-store-file-with-both-user-and-exec-id)
- **test_validate_file_access_execution_files_success**: Identifier: test_validate_file_access_execution_files_success [↗](cloud_storage_test.py_docs.md#test-validate-file-access-execution-files-success)
- **test_validate_file_access_execution_files_no_exec_id**: Identifier: test_validate_file_access_execution_files_no_exec_id [↗](cloud_storage_test.py_docs.md#test-validate-file-access-execution-files-no-exec-id)
- **test_validate_file_access_execution_files_wrong_exec_id**: Identifier: test_validate_file_access_execution_files_wrong_exec_id [↗](cloud_storage_test.py_docs.md#test-validate-file-access-execution-files-wrong-exec-id)
- **test_retrieve_file_with_exec_authorization**: Identifier: test_retrieve_file_with_exec_authorization [↗](cloud_storage_test.py_docs.md#test-retrieve-file-with-exec-authorization)
- **test_generate_signed_url_with_exec_authorization**: Identifier: test_generate_signed_url_with_exec_authorization [↗](cloud_storage_test.py_docs.md#test-generate-signed-url-with-exec-authorization)
- **unittest.mock**: Import: unittest.mock [↗](cloud_storage_test.py_docs.md#unittest-mock)
- **AsyncMock**: Import: AsyncMock [↗](cloud_storage_test.py_docs.md#asyncmock)
- **pytest**: Import: pytest [↗](cloud_storage_test.py_docs.md#pytest)
- **backend.util.cloud_storage**: Import: backend.util.cloud_storage [↗](cloud_storage_test.py_docs.md#backend-util-cloud-storage)
- **CloudStorageConfig**: Import: CloudStorageConfig [↗](cloud_storage_test.py_docs.md#cloudstorageconfig)
- **GCS.**: Import: GCS. [↗](cloud_storage_test.py_docs.md#gcs-)
- **datetime**: Import: datetime [↗](cloud_storage_test.py_docs.md#datetime)
- **cleanup_expired_files_async**: Import: cleanup_expired_files_async [↗](cloud_storage_test.py_docs.md#cleanup-expired-files-async)


---
*Total keywords extracted: 40*
*Generated: 2025-11-15T12:56:31.645586*
