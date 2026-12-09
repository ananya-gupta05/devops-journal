# AgentCore Day 1 (8 Dec 2026)

## What I built
A script on my Mac calls a tool through an AgentCore Gateway over MCP, and the tool runs in a Lambda. Region ap-south-1.

    mcp_call.py (Mac) -> AgentCore Gateway (TestGateway) -> Lambda day1-tools -> result back to the script

## Components (one line each)
- Runtime: serverless hosting for agent code. Each session runs in its own isolated microVM. Works with any framework or model.
- Gateway: turns Lambda functions, OpenAPI specs and other APIs into MCP tools that agents can discover and call. Handles inbound auth and outbound credentials.
- Identity: manages identity and credentials for agents. Inbound = who may call the agent or gateway. Outbound = how it authenticates to other services. Outbound credentials live in a credential provider.
- Memory: short-term memory keeps context inside one session. Long-term memory keeps insights across sessions. Concept only for now.
- Observability: OpenTelemetry-style traces, metrics and logs end up in CloudWatch. CloudTrail records API activity for audit.

## API Gateway vs AgentCore Gateway
- API Gateway publishes REST, HTTP and WebSocket APIs to apps and users (auth, throttling, routing to Lambda or other backends).
- AgentCore Gateway publishes tools to agents over MCP. It can turn Lambda functions, OpenAPI specs, MCP servers and even API Gateway APIs into MCP tools.
- They can work together. Both have inbound auth (who may call it) and outbound auth (how it calls the target). Note: the Gateway docs say it also fronts HTTP targets and inference now, not only MCP tools.

## How the pieces connect
- Lambda = the tool (does the work). Gateway = the front door. mcp_call.py = a client standing in for an agent.
- MCP is JSON messages over HTTPS. list_tools() sends tools/list, call_tool() sends tools/call.
- Tool name is <target name>___<tool name>. The prefix says which target the tool belongs to. The Lambda handler strips it with split("___", 1)[1].
- In the handler, event holds the tool arguments. context.client_context.custom["bedrockAgentCoreToolName"] holds the tool name.
- Two roles: the Lambda's execution role (created with aws iam create-role) lets the Lambda write logs. The gateway's role (created by agentcore deploy through CloudFormation) lets the gateway invoke the Lambda.
- AWS checks permissions on whoever is calling. When I ran aws lambda invoke, the caller was me. When the Gateway calls, the caller is the gateway role. Same Lambda, two different checks.

## Commands I ran and what each does
- aws sts get-caller-identity: who am I (account, user, ARN)
- export AWS_REGION=ap-south-1: use Mumbai for this terminal session
- python3 -m venv .venv, source .venv/bin/activate: private Python environment for this folder
- pip install boto3 mcp: boto3 is the AWS SDK for Python, mcp is the MCP client library
- npm install -g @aws/agentcore: installs the AgentCore CLI
- zip fn.zip lambda_function.py: Lambda takes code as a zip
- aws iam create-role: creates the Lambda's role. The trust policy JSON says the Lambda service may assume it.
- aws iam attach-role-policy: gives the role permission to write logs (AWSLambdaBasicExecutionRole)
- aws lambda create-function: registers the function with runtime, handler (file.function) and role
- aws lambda get-function --query: reads the function details and picks out the ARN
- aws lambda invoke --client-context: calls the Lambda directly with a fake tool name. Same job as ctx() in test_local.py
- agentcore create / add gateway / add gateway-target: only edit local config files, nothing exists in AWS yet
- agentcore deploy: builds CloudFormation from the config and creates the gateway, target and gateway role
- agentcore status --json: shows what is deployed, including the gateway ARN
- aws cloudformation describe-stack-resources: lists the real resources in the stack

## Fumbles: symptom -> cause -> fix
1. ValidationException, the role ARN was missing ":r" -> zsh reads $VAR:r as a modifier that strips the extension, so $ACCOUNT:role became $ACCOUNT then "ole" -> write ${ACCOUNT}:role. Use braces whenever a variable sits next to a colon.
2. aws lambda invoke ResourceNotFoundException -> I put "nope" in --function-name instead of in the tool name inside the client context -> fixed the command. The old out.json was still there from the earlier call, so cat showed a stale result. Delete the output file before re-running.
3. ImportError streamablehttp_client -> the newer mcp library renamed it to streamable_http_client and takes headers through an http client (create_mcp_http_client) -> updated mcp_call.py.

## Side effects of agentcore deploy (they stay after cleanup)
- A CDKToolkit bootstrap stack in ap-south-1
- CloudWatch Transaction Search turned on for the account and region

## Still to do today
- Break/fix: remove the gateway's Lambda invoke permission. Predict which of tools/list and tools/call breaks.
- Break/fix: change the tool schema (add add_numbers to the Lambda and tools.json)
- Cleanup

## Break/Fix #2 - Gateway IAM Permissions [DONE]

### Experiment
- Retrieved the Gateway execution role through CloudFormation.
- Inspected its inline and attached IAM policies.
- Backed up the original inline policy.
- Removed only the lambda:InvokeFunction statement.
- Retained the existing S3 permissions.

### Observations
- MCP tool discovery continued to work.
- Tool invocation returned an internal error.
- MCP response contained is_error=True.

### Root Cause
Gateway lacked permission to invoke the target Lambda.
Tool discovery and tool execution are independent operations.

### Fix
- Restored the original IAM policy.
- Allowed time for IAM propagation.
- Retested the MCP client successfully.

### Learnings
- IAM inline policies vs managed policies.
- IAM policy statements, actions and resources.
- Retrieving CloudFormation-managed resources using AWS CLI.
- Backing up and restoring IAM policies.
- IAM eventual consistency.
- A successful tools/list request does not guarantee
  successful tools/call execution.

## Break/Fix #3 - Adding a New MCP Tool [DONE]

### Implementation
- Added add_numbers logic to lambda_function.py.
- Defined its input schema in tools.json.
- Declared a and b as required numeric arguments.
- Validated Python syntax and JSON structure.
- Fixed incorrect project-level schema file.

### Deployment Experiment
1. Updated Lambda independently.
2. Ran the MCP client before redeploying Gateway.
3. Only the original two tools were discoverable.
4. Redeployed the AgentCore project.
5. All three tools became discoverable.
6. Called add_numbers with a=2 and b=3.
7. Successfully received {"sum": 5}.

### Learnings
- Lambda contains the implementation.
- Tool schema defines the interface contract.
- AgentCore Gateway exposes the MCP tool catalogue.
- Gateway does not automatically discover new Lambda logic.
- agentcore.json references the external tools.json file.
- Schema changes require updating the Gateway target.
- Lambda code and Gateway schema have independent deployments.
- CDK and CloudFormation manage Gateway infrastructure.
- MCP tools/list and tools/call serve different purposes.

### Invalid Input Handling (Theory)
- Omitting b violates the required input schema.
- Gateway is expected to reject invalid arguments.
- If the request reaches Lambda, event["b"] raises KeyError.
- Backend validation provides defence in depth.
- Invalid-input rejection was discussed but not tested practically.

## MCP Python Client - Additional Learnings

- asyncio and asynchronous execution.
- Environment variables using os.environ.
- Optional bearer token authentication.
- Async context managers.
- Streamable HTTP transport.
- MCP ClientSession and initialization.
- Tool discovery and invocation.
- JSON serialization and deserialization.
- Extracting response content using res.content[0].text.
- Handling MCP error responses.
- Formatting tool requests and responses.

