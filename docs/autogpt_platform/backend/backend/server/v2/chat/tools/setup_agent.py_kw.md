# Keywords: setup_agent.py

## File
`autogpt_platform/backend/backend/server/v2/chat/tools/setup_agent.py`

## Keywords Index

- **AgentDetails**: Identifier: AgentDetails [↗](setup_agent.py_docs.md#agentdetails)
- **SetupAgentTool**: Identifier: SetupAgentTool [↗](setup_agent.py_docs.md#setupagenttool)
- **name**: Identifier: name [↗](setup_agent.py_docs.md#name)
- **description**: Identifier: description [↗](setup_agent.py_docs.md#description)
- **parameters**: Identifier: parameters [↗](setup_agent.py_docs.md#parameters)
- **requires_auth**: Identifier: requires_auth [↗](setup_agent.py_docs.md#requires-auth)
- **_execute**: Identifier: _execute [↗](setup_agent.py_docs.md#-execute)
- **_add_graph_execution_schedule**: Identifier: _add_graph_execution_schedule [↗](setup_agent.py_docs.md#-add-graph-execution-schedule)
- **creds_manager**: Identifier: creds_manager [↗](setup_agent.py_docs.md#creds-manager)
- **from**: Identifier: from [↗](setup_agent.py_docs.md#from)
- **_get_or_add_library_agent**: Identifier: _get_or_add_library_agent [↗](setup_agent.py_docs.md#-get-or-add-library-agent)
- **provider**: Identifier: provider [↗](setup_agent.py_docs.md#provider)
- **cred_type**: Identifier: cred_type [↗](setup_agent.py_docs.md#cred-type)
- **logging**: Import: logging [↗](setup_agent.py_docs.md#logging)
- **typing**: Import: typing [↗](setup_agent.py_docs.md#typing)
- **Any**: Import: Any [↗](setup_agent.py_docs.md#any)
- **pydantic**: Import: pydantic [↗](setup_agent.py_docs.md#pydantic)
- **BaseModel**: Import: BaseModel [↗](setup_agent.py_docs.md#basemodel)
- **backend.data.graph**: Import: backend.data.graph [↗](setup_agent.py_docs.md#backend-data-graph)
- **get_graph**: Import: get_graph [↗](setup_agent.py_docs.md#get-graph)
- **backend.data.model**: Import: backend.data.model [↗](setup_agent.py_docs.md#backend-data-model)
- **CredentialsMetaInput**: Import: CredentialsMetaInput [↗](setup_agent.py_docs.md#credentialsmetainput)
- **backend.data.user**: Import: backend.data.user [↗](setup_agent.py_docs.md#backend-data-user)
- **get_user_by_id**: Import: get_user_by_id [↗](setup_agent.py_docs.md#get-user-by-id)
- **backend.integrations.creds_manager**: Import: backend.integrations.creds_manager [↗](setup_agent.py_docs.md#backend-integrations-creds-manager)
- **IntegrationCredentialsManager**: Import: IntegrationCredentialsManager [↗](setup_agent.py_docs.md#integrationcredentialsmanager)
- **backend.server.v2.chat.config**: Import: backend.server.v2.chat.config [↗](setup_agent.py_docs.md#backend-server-v2-chat-config)
- **ChatConfig**: Import: ChatConfig [↗](setup_agent.py_docs.md#chatconfig)
- **backend.server.v2.chat.model**: Import: backend.server.v2.chat.model [↗](setup_agent.py_docs.md#backend-server-v2-chat-model)
- **ChatSession**: Import: ChatSession [↗](setup_agent.py_docs.md#chatsession)
- **backend.server.v2.chat.tools.get_required_setup_info**: Import: backend.server.v2.chat.tools.get_required_setup_info [↗](setup_agent.py_docs.md#backend-server-v2-chat-tools-get-required-setup-info)
- **backend.server.v2.chat.tools.models**: Import: backend.server.v2.chat.tools.models [↗](setup_agent.py_docs.md#backend-server-v2-chat-tools-models)
- **backend.server.v2.library**: Import: backend.server.v2.library [↗](setup_agent.py_docs.md#backend-server-v2-library)
- **db**: Import: db [↗](setup_agent.py_docs.md#db)
- **model**: Import: model [↗](setup_agent.py_docs.md#model)
- **backend.util.clients**: Import: backend.util.clients [↗](setup_agent.py_docs.md#backend-util-clients)
- **get_scheduler_client**: Import: get_scheduler_client [↗](setup_agent.py_docs.md#get-scheduler-client)
- **backend.util.timezone_utils**: Import: backend.util.timezone_utils [↗](setup_agent.py_docs.md#backend-util-timezone-utils)
- **BaseTool**: Import: BaseTool [↗](setup_agent.py_docs.md#basetool)
- **ErrorResponse**: Import: ErrorResponse [↗](setup_agent.py_docs.md#errorresponse)
- **get_agent_details**: Import: get_agent_details [↗](setup_agent.py_docs.md#get-agent-details)
- **get_agent_details.**: Import: get_agent_details. [↗](setup_agent.py_docs.md#get-agent-details-)
- **request**: Import: request [↗](setup_agent.py_docs.md#request)
- **user**: Import: user [↗](setup_agent.py_docs.md#user)
- **schema**: Import: schema [↗](setup_agent.py_docs.md#schema)
- **the**: Import: the [↗](setup_agent.py_docs.md#the)
- **another**: Import: another [↗](setup_agent.py_docs.md#another)
- **credentials_provider**: Import: credentials_provider [↗](setup_agent.py_docs.md#credentials-provider)
- **credentials_types**: Import: credentials_types [↗](setup_agent.py_docs.md#credentials-types)
- **UTC**: Constant: UTC [↗](setup_agent.py_docs.md#utc)


---
*Total keywords extracted: 50*
*Generated: 2025-11-15T12:56:32.378724*
