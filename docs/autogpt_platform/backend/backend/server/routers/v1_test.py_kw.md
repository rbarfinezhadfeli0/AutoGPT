# Keywords: v1_test.py

## File
`autogpt_platform/backend/backend/server/routers/v1_test.py`

## Keywords Index

- **setup_app_auth**: Identifier: setup_app_auth [↗](v1_test.py_docs.md#setup-app-auth)
- **test_get_or_create_user_route**: Identifier: test_get_or_create_user_route [↗](v1_test.py_docs.md#test-get-or-create-user-route)
- **test_update_user_email_route**: Identifier: test_update_user_email_route [↗](v1_test.py_docs.md#test-update-user-email-route)
- **test_get_graph_blocks**: Identifier: test_get_graph_blocks [↗](v1_test.py_docs.md#test-get-graph-blocks)
- **test_execute_graph_block**: Identifier: test_execute_graph_block [↗](v1_test.py_docs.md#test-execute-graph-block)
- **mock_execute**: Identifier: mock_execute [↗](v1_test.py_docs.md#mock-execute)
- **test_execute_graph_block_not_found**: Identifier: test_execute_graph_block_not_found [↗](v1_test.py_docs.md#test-execute-graph-block-not-found)
- **test_get_user_credits**: Identifier: test_get_user_credits [↗](v1_test.py_docs.md#test-get-user-credits)
- **test_request_top_up**: Identifier: test_request_top_up [↗](v1_test.py_docs.md#test-request-top-up)
- **test_get_auto_top_up**: Identifier: test_get_auto_top_up [↗](v1_test.py_docs.md#test-get-auto-top-up)
- **test_configure_auto_top_up**: Identifier: test_configure_auto_top_up [↗](v1_test.py_docs.md#test-configure-auto-top-up)
- **to**: Identifier: to [↗](v1_test.py_docs.md#to)
- **test_configure_auto_top_up_validation_errors**: Identifier: test_configure_auto_top_up_validation_errors [↗](v1_test.py_docs.md#test-configure-auto-top-up-validation-errors)
- **test_get_graphs**: Identifier: test_get_graphs [↗](v1_test.py_docs.md#test-get-graphs)
- **test_get_graph**: Identifier: test_get_graph [↗](v1_test.py_docs.md#test-get-graph)
- **test_get_graph_not_found**: Identifier: test_get_graph_not_found [↗](v1_test.py_docs.md#test-get-graph-not-found)
- **test_delete_graph**: Identifier: test_delete_graph [↗](v1_test.py_docs.md#test-delete-graph)
- **test_invalid_json_request**: Identifier: test_invalid_json_request [↗](v1_test.py_docs.md#test-invalid-json-request)
- **test_missing_required_field**: Identifier: test_missing_required_field [↗](v1_test.py_docs.md#test-missing-required-field)
- **test_upload_file_success**: Identifier: test_upload_file_success [↗](v1_test.py_docs.md#test-upload-file-success)
- **test_upload_file_no_filename**: Identifier: test_upload_file_no_filename [↗](v1_test.py_docs.md#test-upload-file-no-filename)
- **test_upload_file_invalid_expiration**: Identifier: test_upload_file_invalid_expiration [↗](v1_test.py_docs.md#test-upload-file-invalid-expiration)
- **test_upload_file_virus_scan_failure**: Identifier: test_upload_file_virus_scan_failure [↗](v1_test.py_docs.md#test-upload-file-virus-scan-failure)
- **test_upload_file_cloud_storage_failure**: Identifier: test_upload_file_cloud_storage_failure [↗](v1_test.py_docs.md#test-upload-file-cloud-storage-failure)
- **test_upload_file_size_limit_exceeded**: Identifier: test_upload_file_size_limit_exceeded [↗](v1_test.py_docs.md#test-upload-file-size-limit-exceeded)
- **test_upload_file_gcs_not_configured_fallback**: Identifier: test_upload_file_gcs_not_configured_fallback [↗](v1_test.py_docs.md#test-upload-file-gcs-not-configured-fallback)
- **json**: Import: json [↗](v1_test.py_docs.md#json)
- **datetime**: Import: datetime [↗](v1_test.py_docs.md#datetime)
- **io**: Import: io [↗](v1_test.py_docs.md#io)
- **BytesIO**: Import: BytesIO [↗](v1_test.py_docs.md#bytesio)
- **unittest.mock**: Import: unittest.mock [↗](v1_test.py_docs.md#unittest-mock)
- **AsyncMock**: Import: AsyncMock [↗](v1_test.py_docs.md#asyncmock)
- **fastapi**: Import: fastapi [↗](v1_test.py_docs.md#fastapi)
- **fastapi.testclient**: Import: fastapi.testclient [↗](v1_test.py_docs.md#fastapi-testclient)
- **pytest**: Import: pytest [↗](v1_test.py_docs.md#pytest)
- **pytest_mock**: Import: pytest_mock [↗](v1_test.py_docs.md#pytest-mock)
- **starlette.datastructures**: Import: starlette.datastructures [↗](v1_test.py_docs.md#starlette-datastructures)
- **HTTPException**: Import: HTTPException [↗](v1_test.py_docs.md#httpexception)
- **pytest_snapshot.plugin**: Import: pytest_snapshot.plugin [↗](v1_test.py_docs.md#pytest-snapshot-plugin)
- **Snapshot**: Import: Snapshot [↗](v1_test.py_docs.md#snapshot)
- **backend.server.routers.v1**: Import: backend.server.routers.v1 [↗](v1_test.py_docs.md#backend-server-routers-v1)
- **backend.data.credit**: Import: backend.data.credit [↗](v1_test.py_docs.md#backend-data-credit)
- **AutoTopUpConfig**: Import: AutoTopUpConfig [↗](v1_test.py_docs.md#autotopupconfig)
- **backend.data.graph**: Import: backend.data.graph [↗](v1_test.py_docs.md#backend-data-graph)
- **GraphModel**: Import: GraphModel [↗](v1_test.py_docs.md#graphmodel)
- **upload_file**: Import: upload_file [↗](v1_test.py_docs.md#upload-file)
- **autogpt_libs.auth.jwt_utils**: Import: autogpt_libs.auth.jwt_utils [↗](v1_test.py_docs.md#autogpt-libs-auth-jwt-utils)
- **get_jwt_payload**: Import: get_jwt_payload [↗](v1_test.py_docs.md#get-jwt-payload)
- **UTC**: Constant: UTC [↗](v1_test.py_docs.md#utc)


---
*Total keywords extracted: 49*
*Generated: 2025-11-15T12:56:32.330721*
