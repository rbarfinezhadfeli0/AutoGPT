# Keywords: one_shot.py

## File
`classic/original_autogpt/autogpt/agents/prompt_strategies/one_shot.py`

## Keywords Index

- **AssistantThoughts**: Identifier: AssistantThoughts [↗](one_shot.py_docs.md#assistantthoughts)
- **summary**: Identifier: summary [↗](one_shot.py_docs.md#summary)
- **OneShotAgentActionProposal**: Identifier: OneShotAgentActionProposal [↗](one_shot.py_docs.md#oneshotagentactionproposal)
- **OneShotAgentPromptConfiguration**: Identifier: OneShotAgentPromptConfiguration [↗](one_shot.py_docs.md#oneshotagentpromptconfiguration)
- **OneShotAgentPromptStrategy**: Identifier: OneShotAgentPromptStrategy [↗](one_shot.py_docs.md#oneshotagentpromptstrategy)
- **__init__**: Identifier: __init__ [↗](one_shot.py_docs.md#--init--)
- **llm_classification**: Identifier: llm_classification [↗](one_shot.py_docs.md#llm-classification)
- **build_prompt**: Identifier: build_prompt [↗](one_shot.py_docs.md#build-prompt)
- **build_system_prompt**: Identifier: build_system_prompt [↗](one_shot.py_docs.md#build-system-prompt)
- **response_format_instruction**: Identifier: response_format_instruction [↗](one_shot.py_docs.md#response-format-instruction)
- **_generate_intro_prompt**: Identifier: _generate_intro_prompt [↗](one_shot.py_docs.md#-generate-intro-prompt)
- **_generate_os_info**: Identifier: _generate_os_info [↗](one_shot.py_docs.md#-generate-os-info)
- **_generate_commands_list**: Identifier: _generate_commands_list [↗](one_shot.py_docs.md#-generate-commands-list)
- **parse_response_content**: Identifier: parse_response_content [↗](one_shot.py_docs.md#parse-response-content)
- **parsed_response**: Identifier: parsed_response [↗](one_shot.py_docs.md#parsed-response)
- **__future__**: Import: __future__ [↗](one_shot.py_docs.md#--future--)
- **annotations**: Import: annotations [↗](one_shot.py_docs.md#annotations)
- **json**: Import: json [↗](one_shot.py_docs.md#json)
- **platform**: Import: platform [↗](one_shot.py_docs.md#platform)
- **re**: Import: re [↗](one_shot.py_docs.md#re)
- **logging**: Import: logging [↗](one_shot.py_docs.md#logging)
- **Logger**: Import: Logger [↗](one_shot.py_docs.md#logger)
- **distro**: Import: distro [↗](one_shot.py_docs.md#distro)
- **forge.config.ai_directives**: Import: forge.config.ai_directives [↗](one_shot.py_docs.md#forge-config-ai-directives)
- **AIDirectives**: Import: AIDirectives [↗](one_shot.py_docs.md#aidirectives)
- **forge.config.ai_profile**: Import: forge.config.ai_profile [↗](one_shot.py_docs.md#forge-config-ai-profile)
- **AIProfile**: Import: AIProfile [↗](one_shot.py_docs.md#aiprofile)
- **forge.json.parsing**: Import: forge.json.parsing [↗](one_shot.py_docs.md#forge-json-parsing)
- **extract_dict_from_json**: Import: extract_dict_from_json [↗](one_shot.py_docs.md#extract-dict-from-json)
- **forge.llm.prompting**: Import: forge.llm.prompting [↗](one_shot.py_docs.md#forge-llm-prompting)
- **ChatPrompt**: Import: ChatPrompt [↗](one_shot.py_docs.md#chatprompt)
- **forge.llm.prompting.utils**: Import: forge.llm.prompting.utils [↗](one_shot.py_docs.md#forge-llm-prompting-utils)
- **format_numbered_list**: Import: format_numbered_list [↗](one_shot.py_docs.md#format-numbered-list)
- **forge.llm.providers.schema**: Import: forge.llm.providers.schema [↗](one_shot.py_docs.md#forge-llm-providers-schema)
- **forge.models.action**: Import: forge.models.action [↗](one_shot.py_docs.md#forge-models-action)
- **ActionProposal**: Import: ActionProposal [↗](one_shot.py_docs.md#actionproposal)
- **forge.models.config**: Import: forge.models.config [↗](one_shot.py_docs.md#forge-models-config)
- **SystemConfiguration**: Import: SystemConfiguration [↗](one_shot.py_docs.md#systemconfiguration)
- **forge.models.json_schema**: Import: forge.models.json_schema [↗](one_shot.py_docs.md#forge-models-json-schema)
- **JSONSchema**: Import: JSONSchema [↗](one_shot.py_docs.md#jsonschema)
- **forge.models.utils**: Import: forge.models.utils [↗](one_shot.py_docs.md#forge-models-utils)
- **ModelWithSummary**: Import: ModelWithSummary [↗](one_shot.py_docs.md#modelwithsummary)
- **forge.utils.exceptions**: Import: forge.utils.exceptions [↗](one_shot.py_docs.md#forge-utils-exceptions)
- **InvalidAgentResponseError**: Import: InvalidAgentResponseError [↗](one_shot.py_docs.md#invalidagentresponseerror)
- **pydantic**: Import: pydantic [↗](one_shot.py_docs.md#pydantic)
- **Field**: Import: Field [↗](one_shot.py_docs.md#field)
- **your**: Import: your [↗](one_shot.py_docs.md#your)
- **LLM**: Import: LLM [↗](one_shot.py_docs.md#llm)


---
*Total keywords extracted: 48*
*Generated: 2025-11-15T12:56:23.954255*
