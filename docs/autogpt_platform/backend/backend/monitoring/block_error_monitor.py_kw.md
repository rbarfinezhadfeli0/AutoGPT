# Keywords: block_error_monitor.py

## File
`autogpt_platform/backend/backend/monitoring/block_error_monitor.py`

## Keywords Index

- **BlockStatsWithSamples**: Identifier: BlockStatsWithSamples [↗](block_error_monitor.py_docs.md#blockstatswithsamples)
- **error_rate**: Identifier: error_rate [↗](block_error_monitor.py_docs.md#error-rate)
- **BlockErrorMonitor**: Identifier: BlockErrorMonitor [↗](block_error_monitor.py_docs.md#blockerrormonitor)
- **__init__**: Identifier: __init__ [↗](block_error_monitor.py_docs.md#--init--)
- **check_block_error_rates**: Identifier: check_block_error_rates [↗](block_error_monitor.py_docs.md#check-block-error-rates)
- **_get_block_stats_from_db**: Identifier: _get_block_stats_from_db [↗](block_error_monitor.py_docs.md#-get-block-stats-from-db)
- **_generate_critical_alerts**: Identifier: _generate_critical_alerts [↗](block_error_monitor.py_docs.md#-generate-critical-alerts)
- **_generate_top_blocks_alert**: Identifier: _generate_top_blocks_alert [↗](block_error_monitor.py_docs.md#-generate-top-blocks-alert)
- **_get_error_samples_for_block**: Identifier: _get_error_samples_for_block [↗](block_error_monitor.py_docs.md#-get-error-samples-for-block)
- **_extract_error_message**: Identifier: _extract_error_message [↗](block_error_monitor.py_docs.md#-extract-error-message)
- **_mask_sensitive_data**: Identifier: _mask_sensitive_data [↗](block_error_monitor.py_docs.md#-mask-sensitive-data)
- **_group_similar_errors**: Identifier: _group_similar_errors [↗](block_error_monitor.py_docs.md#-group-similar-errors)
- **report_block_error_rates**: Identifier: report_block_error_rates [↗](block_error_monitor.py_docs.md#report-block-error-rates)
- **logging**: Import: logging [↗](block_error_monitor.py_docs.md#logging)
- **re**: Import: re [↗](block_error_monitor.py_docs.md#re)
- **datetime**: Import: datetime [↗](block_error_monitor.py_docs.md#datetime)
- **pydantic**: Import: pydantic [↗](block_error_monitor.py_docs.md#pydantic)
- **BaseModel**: Import: BaseModel [↗](block_error_monitor.py_docs.md#basemodel)
- **backend.data.block**: Import: backend.data.block [↗](block_error_monitor.py_docs.md#backend-data-block)
- **get_block**: Import: get_block [↗](block_error_monitor.py_docs.md#get-block)
- **backend.data.execution**: Import: backend.data.execution [↗](block_error_monitor.py_docs.md#backend-data-execution)
- **ExecutionStatus**: Import: ExecutionStatus [↗](block_error_monitor.py_docs.md#executionstatus)
- **backend.util.clients**: Import: backend.util.clients [↗](block_error_monitor.py_docs.md#backend-util-clients)
- **backend.util.metrics**: Import: backend.util.metrics [↗](block_error_monitor.py_docs.md#backend-util-metrics)
- **sentry_capture_error**: Import: sentry_capture_error [↗](block_error_monitor.py_docs.md#sentry-capture-error)
- **backend.util.settings**: Import: backend.util.settings [↗](block_error_monitor.py_docs.md#backend-util-settings)
- **Config**: Import: Config [↗](block_error_monitor.py_docs.md#config)
- **the**: Import: the [↗](block_error_monitor.py_docs.md#the)
- **execution**: Import: execution [↗](block_error_monitor.py_docs.md#execution)
- **MASKED**: Constant: MASKED [↗](block_error_monitor.py_docs.md#masked)
- **UUID**: Constant: UUID [↗](block_error_monitor.py_docs.md#uuid)
- **HASH**: Constant: HASH [↗](block_error_monitor.py_docs.md#hash)
- **URL**: Constant: URL [↗](block_error_monitor.py_docs.md#url)
- **EMAIL**: Constant: EMAIL [↗](block_error_monitor.py_docs.md#email)


---
*Total keywords extracted: 34*
*Generated: 2025-11-15T12:56:32.480177*
