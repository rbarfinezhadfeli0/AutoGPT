# Keywords: jwt_utils_test.py

## File
`autogpt_platform/autogpt_libs/autogpt_libs/auth/jwt_utils_test.py`

## Keywords Index

- **mock_config**: Identifier: mock_config [↗](jwt_utils_test.py_docs.md#mock-config)
- **create_token**: Identifier: create_token [↗](jwt_utils_test.py_docs.md#create-token)
- **test_parse_jwt_token_valid**: Identifier: test_parse_jwt_token_valid [↗](jwt_utils_test.py_docs.md#test-parse-jwt-token-valid)
- **test_parse_jwt_token_expired**: Identifier: test_parse_jwt_token_expired [↗](jwt_utils_test.py_docs.md#test-parse-jwt-token-expired)
- **test_parse_jwt_token_invalid_signature**: Identifier: test_parse_jwt_token_invalid_signature [↗](jwt_utils_test.py_docs.md#test-parse-jwt-token-invalid-signature)
- **test_parse_jwt_token_malformed**: Identifier: test_parse_jwt_token_malformed [↗](jwt_utils_test.py_docs.md#test-parse-jwt-token-malformed)
- **test_parse_jwt_token_wrong_audience**: Identifier: test_parse_jwt_token_wrong_audience [↗](jwt_utils_test.py_docs.md#test-parse-jwt-token-wrong-audience)
- **test_parse_jwt_token_missing_audience**: Identifier: test_parse_jwt_token_missing_audience [↗](jwt_utils_test.py_docs.md#test-parse-jwt-token-missing-audience)
- **test_get_jwt_payload_with_valid_token**: Identifier: test_get_jwt_payload_with_valid_token [↗](jwt_utils_test.py_docs.md#test-get-jwt-payload-with-valid-token)
- **test_get_jwt_payload_no_credentials**: Identifier: test_get_jwt_payload_no_credentials [↗](jwt_utils_test.py_docs.md#test-get-jwt-payload-no-credentials)
- **test_get_jwt_payload_invalid_token**: Identifier: test_get_jwt_payload_invalid_token [↗](jwt_utils_test.py_docs.md#test-get-jwt-payload-invalid-token)
- **test_verify_user_with_valid_user**: Identifier: test_verify_user_with_valid_user [↗](jwt_utils_test.py_docs.md#test-verify-user-with-valid-user)
- **test_verify_user_with_admin**: Identifier: test_verify_user_with_admin [↗](jwt_utils_test.py_docs.md#test-verify-user-with-admin)
- **test_verify_user_admin_only_with_regular_user**: Identifier: test_verify_user_admin_only_with_regular_user [↗](jwt_utils_test.py_docs.md#test-verify-user-admin-only-with-regular-user)
- **test_verify_user_no_payload**: Identifier: test_verify_user_no_payload [↗](jwt_utils_test.py_docs.md#test-verify-user-no-payload)
- **test_verify_user_missing_sub**: Identifier: test_verify_user_missing_sub [↗](jwt_utils_test.py_docs.md#test-verify-user-missing-sub)
- **test_verify_user_empty_sub**: Identifier: test_verify_user_empty_sub [↗](jwt_utils_test.py_docs.md#test-verify-user-empty-sub)
- **test_verify_user_none_sub**: Identifier: test_verify_user_none_sub [↗](jwt_utils_test.py_docs.md#test-verify-user-none-sub)
- **test_verify_user_missing_role_admin_check**: Identifier: test_verify_user_missing_role_admin_check [↗](jwt_utils_test.py_docs.md#test-verify-user-missing-role-admin-check)
- **test_jwt_with_additional_claims**: Identifier: test_jwt_with_additional_claims [↗](jwt_utils_test.py_docs.md#test-jwt-with-additional-claims)
- **test_jwt_with_numeric_sub**: Identifier: test_jwt_with_numeric_sub [↗](jwt_utils_test.py_docs.md#test-jwt-with-numeric-sub)
- **test_jwt_with_very_long_sub**: Identifier: test_jwt_with_very_long_sub [↗](jwt_utils_test.py_docs.md#test-jwt-with-very-long-sub)
- **test_jwt_with_special_characters_in_claims**: Identifier: test_jwt_with_special_characters_in_claims [↗](jwt_utils_test.py_docs.md#test-jwt-with-special-characters-in-claims)
- **test_jwt_with_future_iat**: Identifier: test_jwt_with_future_iat [↗](jwt_utils_test.py_docs.md#test-jwt-with-future-iat)
- **test_jwt_with_different_algorithms**: Identifier: test_jwt_with_different_algorithms [↗](jwt_utils_test.py_docs.md#test-jwt-with-different-algorithms)
- **os**: Import: os [↗](jwt_utils_test.py_docs.md#os)
- **datetime**: Import: datetime [↗](jwt_utils_test.py_docs.md#datetime)
- **jwt**: Import: jwt [↗](jwt_utils_test.py_docs.md#jwt)
- **pytest**: Import: pytest [↗](jwt_utils_test.py_docs.md#pytest)
- **fastapi**: Import: fastapi [↗](jwt_utils_test.py_docs.md#fastapi)
- **HTTPException**: Import: HTTPException [↗](jwt_utils_test.py_docs.md#httpexception)
- **fastapi.security**: Import: fastapi.security [↗](jwt_utils_test.py_docs.md#fastapi-security)
- **HTTPAuthorizationCredentials**: Import: HTTPAuthorizationCredentials [↗](jwt_utils_test.py_docs.md#httpauthorizationcredentials)
- **pytest_mock**: Import: pytest_mock [↗](jwt_utils_test.py_docs.md#pytest-mock)
- **MockerFixture**: Import: MockerFixture [↗](jwt_utils_test.py_docs.md#mockerfixture)
- **autogpt_libs.auth**: Import: autogpt_libs.auth [↗](jwt_utils_test.py_docs.md#autogpt-libs-auth)
- **config**: Import: config [↗](jwt_utils_test.py_docs.md#config)
- **autogpt_libs.auth.config**: Import: autogpt_libs.auth.config [↗](jwt_utils_test.py_docs.md#autogpt-libs-auth-config)
- **Settings**: Import: Settings [↗](jwt_utils_test.py_docs.md#settings)
- **autogpt_libs.auth.models**: Import: autogpt_libs.auth.models [↗](jwt_utils_test.py_docs.md#autogpt-libs-auth-models)
- **User**: Import: User [↗](jwt_utils_test.py_docs.md#user)
- **JWT_VERIFY_KEY**: Constant: JWT_VERIFY_KEY [↗](jwt_utils_test.py_docs.md#jwt-verify-key)


---
*Total keywords extracted: 42*
*Generated: 2025-11-15T12:56:31.117198*
