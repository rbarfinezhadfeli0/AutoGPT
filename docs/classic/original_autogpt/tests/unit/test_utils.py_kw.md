# Keywords: test_utils.py

## File
`classic/original_autogpt/tests/unit/test_utils.py`

## Keywords Index

- **valid_json_response**: Identifier: valid_json_response [↗](test_utils.py_docs.md#valid-json-response)
- **invalid_json_response**: Identifier: invalid_json_response [↗](test_utils.py_docs.md#invalid-json-response)
- **test_get_bulletin_from_web_success**: Identifier: test_get_bulletin_from_web_success [↗](test_utils.py_docs.md#test-get-bulletin-from-web-success)
- **test_get_bulletin_from_web_failure**: Identifier: test_get_bulletin_from_web_failure [↗](test_utils.py_docs.md#test-get-bulletin-from-web-failure)
- **test_get_bulletin_from_web_exception**: Identifier: test_get_bulletin_from_web_exception [↗](test_utils.py_docs.md#test-get-bulletin-from-web-exception)
- **test_get_latest_bulletin_no_file**: Identifier: test_get_latest_bulletin_no_file [↗](test_utils.py_docs.md#test-get-latest-bulletin-no-file)
- **test_get_latest_bulletin_with_file**: Identifier: test_get_latest_bulletin_with_file [↗](test_utils.py_docs.md#test-get-latest-bulletin-with-file)
- **test_get_latest_bulletin_with_new_bulletin**: Identifier: test_get_latest_bulletin_with_new_bulletin [↗](test_utils.py_docs.md#test-get-latest-bulletin-with-new-bulletin)
- **test_get_latest_bulletin_new_bulletin_same_as_old_bulletin**: Identifier: test_get_latest_bulletin_new_bulletin_same_as_old_bulletin [↗](test_utils.py_docs.md#test-get-latest-bulletin-new-bulletin-same-as-old-bulletin)
- **test_get_current_git_branch**: Identifier: test_get_current_git_branch [↗](test_utils.py_docs.md#test-get-current-git-branch)
- **test_get_current_git_branch_success**: Identifier: test_get_current_git_branch_success [↗](test_utils.py_docs.md#test-get-current-git-branch-success)
- **test_get_current_git_branch_failure**: Identifier: test_get_current_git_branch_failure [↗](test_utils.py_docs.md#test-get-current-git-branch-failure)
- **test_extract_json_from_response**: Identifier: test_extract_json_from_response [↗](test_utils.py_docs.md#test-extract-json-from-response)
- **test_extract_json_from_response_wrapped_in_code_block**: Identifier: test_extract_json_from_response_wrapped_in_code_block [↗](test_utils.py_docs.md#test-extract-json-from-response-wrapped-in-code-block)
- **test_extract_json_from_response_wrapped_in_code_block_with_language**: Identifier: test_extract_json_from_response_wrapped_in_code_block_with_language [↗](test_utils.py_docs.md#test-extract-json-from-response-wrapped-in-code-block-with-language)
- **test_extract_json_from_response_json_contained_in_string**: Identifier: test_extract_json_from_response_json_contained_in_string [↗](test_utils.py_docs.md#test-extract-json-from-response-json-contained-in-string)
- **mock_env_file_path**: Identifier: mock_env_file_path [↗](test_utils.py_docs.md#mock-env-file-path)
- **mock_env_file**: Identifier: mock_env_file [↗](test_utils.py_docs.md#mock-env-file)
- **mock_environ**: Identifier: mock_environ [↗](test_utils.py_docs.md#mock-environ)
- **test_set_env_config_value_updates_existing_key**: Identifier: test_set_env_config_value_updates_existing_key [↗](test_utils.py_docs.md#test-set-env-config-value-updates-existing-key)
- **test_set_env_config_value_uncomments_and_updates_disabled_key**: Identifier: test_set_env_config_value_uncomments_and_updates_disabled_key [↗](test_utils.py_docs.md#test-set-env-config-value-uncomments-and-updates-disabled-key)
- **test_set_env_config_value_adds_new_key**: Identifier: test_set_env_config_value_adds_new_key [↗](test_utils.py_docs.md#test-set-env-config-value-adds-new-key)
- **json**: Import: json [↗](test_utils.py_docs.md#json)
- **os**: Import: os [↗](test_utils.py_docs.md#os)
- **pathlib**: Import: pathlib [↗](test_utils.py_docs.md#pathlib)
- **Path**: Import: Path [↗](test_utils.py_docs.md#path)
- **unittest.mock**: Import: unittest.mock [↗](test_utils.py_docs.md#unittest-mock)
- **patch**: Import: patch [↗](test_utils.py_docs.md#patch)
- **pytest**: Import: pytest [↗](test_utils.py_docs.md#pytest)
- **requests**: Import: requests [↗](test_utils.py_docs.md#requests)
- **forge.json.parsing**: Import: forge.json.parsing [↗](test_utils.py_docs.md#forge-json-parsing)
- **extract_dict_from_json**: Import: extract_dict_from_json [↗](test_utils.py_docs.md#extract-dict-from-json)
- **git**: Import: git [↗](test_utils.py_docs.md#git)
- **InvalidGitRepositoryError**: Import: InvalidGitRepositoryError [↗](test_utils.py_docs.md#invalidgitrepositoryerror)
- **autogpt.app.utils**: Import: autogpt.app.utils [↗](test_utils.py_docs.md#autogpt-app-utils)
- **tests.utils**: Import: tests.utils [↗](test_utils.py_docs.md#tests-utils)
- **skip_in_ci**: Import: skip_in_ci [↗](test_utils.py_docs.md#skip-in-ci)
- **web**: Import: web [↗](test_utils.py_docs.md#web)
- **ENV_FILE_PATH**: Constant: ENV_FILE_PATH [↗](test_utils.py_docs.md#env-file-path)
- **EXISTING_KEY**: Constant: EXISTING_KEY [↗](test_utils.py_docs.md#existing-key)
- **NEW_VALUE**: Constant: NEW_VALUE [↗](test_utils.py_docs.md#new-value)
- **DISABLED_KEY**: Constant: DISABLED_KEY [↗](test_utils.py_docs.md#disabled-key)
- **ENABLED_NEW_VALUE**: Constant: ENABLED_NEW_VALUE [↗](test_utils.py_docs.md#enabled-new-value)
- **NEW_KEY**: Constant: NEW_KEY [↗](test_utils.py_docs.md#new-key)


---
*Total keywords extracted: 44*
*Generated: 2025-11-15T12:56:23.991628*
