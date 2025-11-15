# Keywords: activity_status_generator_test.py

## File
`autogpt_platform/backend/backend/executor/activity_status_generator_test.py`

## Keywords Index

- **mock_node_executions**: Identifier: mock_node_executions [↗](activity_status_generator_test.py_docs.md#mock-node-executions)
- **mock_execution_stats**: Identifier: mock_execution_stats [↗](activity_status_generator_test.py_docs.md#mock-execution-stats)
- **mock_execution_stats_with_graph_error**: Identifier: mock_execution_stats_with_graph_error [↗](activity_status_generator_test.py_docs.md#mock-execution-stats-with-graph-error)
- **mock_blocks**: Identifier: mock_blocks [↗](activity_status_generator_test.py_docs.md#mock-blocks)
- **TestBuildExecutionSummary**: Identifier: TestBuildExecutionSummary [↗](activity_status_generator_test.py_docs.md#testbuildexecutionsummary)
- **test_build_summary_with_successful_execution**: Identifier: test_build_summary_with_successful_execution [↗](activity_status_generator_test.py_docs.md#test-build-summary-with-successful-execution)
- **test_build_summary_with_failed_execution**: Identifier: test_build_summary_with_failed_execution [↗](activity_status_generator_test.py_docs.md#test-build-summary-with-failed-execution)
- **test_build_summary_with_missing_blocks**: Identifier: test_build_summary_with_missing_blocks [↗](activity_status_generator_test.py_docs.md#test-build-summary-with-missing-blocks)
- **test_build_summary_with_graph_error**: Identifier: test_build_summary_with_graph_error [↗](activity_status_generator_test.py_docs.md#test-build-summary-with-graph-error)
- **test_build_summary_with_different_error_formats**: Identifier: test_build_summary_with_different_error_formats [↗](activity_status_generator_test.py_docs.md#test-build-summary-with-different-error-formats)
- **TestLLMCall**: Identifier: TestLLMCall [↗](activity_status_generator_test.py_docs.md#testllmcall)
- **test_structured_llm_call_success**: Identifier: test_structured_llm_call_success [↗](activity_status_generator_test.py_docs.md#test-structured-llm-call-success)
- **test_structured_llm_call_validation_error**: Identifier: test_structured_llm_call_validation_error [↗](activity_status_generator_test.py_docs.md#test-structured-llm-call-validation-error)
- **TestGenerateActivityStatusForExecution**: Identifier: TestGenerateActivityStatusForExecution [↗](activity_status_generator_test.py_docs.md#testgenerateactivitystatusforexecution)
- **test_generate_status_success**: Identifier: test_generate_status_success [↗](activity_status_generator_test.py_docs.md#test-generate-status-success)
- **mock_run**: Identifier: mock_run [↗](activity_status_generator_test.py_docs.md#mock-run)
- **test_generate_status_feature_disabled**: Identifier: test_generate_status_feature_disabled [↗](activity_status_generator_test.py_docs.md#test-generate-status-feature-disabled)
- **test_generate_status_no_api_key**: Identifier: test_generate_status_no_api_key [↗](activity_status_generator_test.py_docs.md#test-generate-status-no-api-key)
- **test_generate_status_exception_handling**: Identifier: test_generate_status_exception_handling [↗](activity_status_generator_test.py_docs.md#test-generate-status-exception-handling)
- **test_generate_status_with_graph_name_fallback**: Identifier: test_generate_status_with_graph_name_fallback [↗](activity_status_generator_test.py_docs.md#test-generate-status-with-graph-name-fallback)
- **TestIntegration**: Identifier: TestIntegration [↗](activity_status_generator_test.py_docs.md#testintegration)
- **test_full_integration_flow**: Identifier: test_full_integration_flow [↗](activity_status_generator_test.py_docs.md#test-full-integration-flow)
- **test_manager_integration_with_disabled_feature**: Identifier: test_manager_integration_with_disabled_feature [↗](activity_status_generator_test.py_docs.md#test-manager-integration-with-disabled-feature)
- **datetime**: Import: datetime [↗](activity_status_generator_test.py_docs.md#datetime)
- **unittest.mock**: Import: unittest.mock [↗](activity_status_generator_test.py_docs.md#unittest-mock)
- **AsyncMock**: Import: AsyncMock [↗](activity_status_generator_test.py_docs.md#asyncmock)
- **pytest**: Import: pytest [↗](activity_status_generator_test.py_docs.md#pytest)
- **backend.blocks.llm**: Import: backend.blocks.llm [↗](activity_status_generator_test.py_docs.md#backend-blocks-llm)
- **LlmModel**: Import: LlmModel [↗](activity_status_generator_test.py_docs.md#llmmodel)
- **backend.data.execution**: Import: backend.data.execution [↗](activity_status_generator_test.py_docs.md#backend-data-execution)
- **ExecutionStatus**: Import: ExecutionStatus [↗](activity_status_generator_test.py_docs.md#executionstatus)
- **backend.data.model**: Import: backend.data.model [↗](activity_status_generator_test.py_docs.md#backend-data-model)
- **GraphExecutionStats**: Import: GraphExecutionStats [↗](activity_status_generator_test.py_docs.md#graphexecutionstats)
- **backend.executor.activity_status_generator**: Import: backend.executor.activity_status_generator [↗](activity_status_generator_test.py_docs.md#backend-executor-activity-status-generator)
- **pydantic**: Import: pydantic [↗](activity_status_generator_test.py_docs.md#pydantic)
- **SecretStr**: Import: SecretStr [↗](activity_status_generator_test.py_docs.md#secretstr)
- **AIStructuredResponseGeneratorBlock**: Import: AIStructuredResponseGeneratorBlock [↗](activity_status_generator_test.py_docs.md#aistructuredresponsegeneratorblock)
- **APIKeyCredentials**: Import: APIKeyCredentials [↗](activity_status_generator_test.py_docs.md#apikeycredentials)
- **COMPLETED**: Constant: COMPLETED [↗](activity_status_generator_test.py_docs.md#completed)
- **FAILED**: Constant: FAILED [↗](activity_status_generator_test.py_docs.md#failed)


---
*Total keywords extracted: 40*
*Generated: 2025-11-15T12:56:31.642646*
