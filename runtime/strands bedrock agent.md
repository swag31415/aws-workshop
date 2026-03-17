# Hosting Strands Agents with Bedrock Models on AgentCore Runtime

## Overview

Deploy a Strands Agent (with Bedrock model) to AgentCore Runtime. Uses a simple agent with `get_weather` and `calculator` tools.

| Info | Details |
|:-----|:--------|
| Framework | Strands Agents |
| Model | Claude Haiku 4.5 |
| Complexity | Easy |
| SDK | AgentCore Python SDK + boto3 |

![[../assets/runtime_hosting_agent_strands_with_bedrock_model_architecture_runtime.png]]

## Prerequisites

- Python 3.10+
- AWS credentials
- Amazon Bedrock AgentCore SDK
- Strands Agents

```python
!pip install --force-reinstall -U -r requirements.txt --quiet
```

## 1. Create and Test Locally

![[../assets/runtime_hosting_agent_strands_with_bedrock_model_architecture_local.png]]

```python
%%writefile strands_claude.py
from strands import Agent, tool
from strands_tools import calculator
import argparse
import json
from strands.models import BedrockModel

@tool
def weather():
    """ Get weather """
    return "sunny"

model_id = "global.anthropic.claude-haiku-4-5-20251001-v1:0"
model = BedrockModel(model_id=model_id)
agent = Agent(
    model=model,
    tools=[calculator, weather],
    system_prompt="You're a helpful assistant. You can do simple math calculation, and tell the weather."
)

def strands_agent_bedrock(payload):
    user_input = payload.get("prompt")
    response = agent(user_input)
    return response.message['content'][0]['text']

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("payload", type=str)
    args = parser.parse_args()
    response = strands_agent_bedrock(json.loads(args.payload))
```

```python
!python strands_claude.py '{"prompt": "What is the weather now?"}'
```

## 2. Prepare for AgentCore Runtime

Add the `BedrockAgentCoreApp` wrapper and `@app.entrypoint` decorator:

```python
%%writefile strands_claude.py
from strands import Agent, tool
from strands_tools import calculator
import argparse
import json
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from strands.models import BedrockModel

app = BedrockAgentCoreApp()

@tool
def weather():
    """ Get weather """
    return "sunny"

model_id = "global.anthropic.claude-haiku-4-5-20251001-v1:0"
model = BedrockModel(model_id=model_id)
agent = Agent(
    model=model,
    tools=[calculator, weather],
    system_prompt="You're a helpful assistant. You can do simple math calculation, and tell the weather."
)

@app.entrypoint
def strands_agent_bedrock(payload):
    user_input = payload.get("prompt")
    print("User input:", user_input)
    response = agent(user_input)
    return response.message['content'][0]['text']

if __name__ == "__main__":
    app.run()
```

`BedrockAgentCoreApp` automatically creates an HTTP server on port 8080 with `/invocations` and `/ping` endpoints, handles content types, response formats, and error handling.

## 3. Deploy to AgentCore Runtime

### Configure

![[../assets/runtime_hosting_agent_strands_with_bedrock_model_configure.png]]

```python
from bedrock_agentcore_starter_toolkit import Runtime
from boto3.session import Session
boto_session = Session()
region = boto_session.region_name

agentcore_runtime = Runtime()
agent_name = "strands_claude_getting_started"
response = agentcore_runtime.configure(
    entrypoint="strands_claude.py",
    auto_create_execution_role=True,
    auto_create_ecr=True,
    requirements_file="requirements.txt",
    region=region,
    agent_name=agent_name
)
response
```

### Launch

![[../assets/runtime_hosting_agent_strands_with_bedrock_model_launch.png]]

```python
launch_result = agentcore_runtime.launch()
```

### Wait for Ready

```python
import time
status_response = agentcore_runtime.status()
status = status_response.endpoint['status']
end_status = ['READY', 'CREATE_FAILED', 'DELETE_FAILED', 'UPDATE_FAILED']
while status not in end_status:
    time.sleep(10)
    status_response = agentcore_runtime.status()
    status = status_response.endpoint['status']
    print(status)
status
```

## 4. Invoke the Runtime

![[../assets/runtime_hosting_agent_strands_with_bedrock_model_invoke.png]]

### Via SDK

```python
invoke_response = agentcore_runtime.invoke({"prompt": "How is the weather now?"})
invoke_response
```

```python
from IPython.display import Markdown, display
import json
response_text = invoke_response['response'][0]
display(Markdown(response_text))
```

### Via boto3

```python
import boto3
agent_arn = launch_result.agent_arn
agentcore_client = boto3.client(
    'bedrock-agentcore',
    region_name=region
)

boto3_response = agentcore_client.invoke_agent_runtime(
    agentRuntimeArn=agent_arn,
    qualifier="DEFAULT",
    payload=json.dumps({"prompt": "What is 2+2?"})
)

runtime_session_id = boto3_response.get('runtimeSessionId')
print(f"Runtime Session ID: {runtime_session_id}")

if "text/event-stream" in boto3_response.get("contentType", ""):
    content = []
    for line in boto3_response["response"].iter_lines(chunk_size=1):
        if line:
            line = line.decode("utf-8")
            if line.startswith("data: "):
                line = line[6:]
                print(line)
                content.append(line)
    display(Markdown("\n".join(content)))
else:
    try:
        events = []
        for event in boto3_response.get("response", []):
            events.append(event)
    except Exception as e:
        events = [f"Error reading EventStream: {e}"]
    display(Markdown(json.loads(events[0].decode("utf-8"))))
```

## 5. Session Lifecycle

> [!tip] AgentCore Runtime costs are based on vCPU and Memory. Always stop sessions or configure idle timeouts to avoid undesired costs.

### Stop a Session

Releases the microVM for that session while keeping the runtime alive for new ones.

```python
if runtime_session_id:
    agentcore_client.stop_runtime_session(
        agentRuntimeArn=agent_arn,
        runtimeSessionId=runtime_session_id,
        qualifier='DEFAULT'
    )
    print(f"Session '{runtime_session_id}' stopped")
else:
    print("No session ID available to stop")
```

### Lifecycle Configuration (Shorter Idle Timeout)

You can create runtimes with different idle timeouts. Here we create a second runtime with a 5-minute timeout:

```python
agentcore_runtime_short = Runtime()
agent_name_short = "strands_claude_short_timeout"

response_short = agentcore_runtime_short.configure(
    entrypoint="strands_claude.py",
    auto_create_execution_role=True,
    auto_create_ecr=True,
    requirements_file="requirements.txt",
    region=region,
    agent_name=agent_name_short
)

launch_result_short = agentcore_runtime_short.launch()
print(f"Second runtime launched: {launch_result_short.agent_id}")

# Wait for ready
status_response_short = agentcore_runtime_short.status()
status_short = status_response_short.endpoint['status']
while status_short not in ['READY', 'CREATE_FAILED', 'DELETE_FAILED', 'UPDATE_FAILED']:
    time.sleep(10)
    status_response_short = agentcore_runtime_short.status()
    status_short = status_response_short.endpoint['status']
    print(f"Short timeout runtime status: {status_short}")

# Update with shorter idle timeout via boto3
agentcore_control_client = boto3.client('bedrock-agentcore-control', region_name=region)
current_runtime = agentcore_control_client.get_agent_runtime(
    agentRuntimeId=launch_result_short.agent_id
)

update_response = agentcore_control_client.update_agent_runtime(
    agentRuntimeId=launch_result_short.agent_id,
    agentRuntimeArtifact=current_runtime['agentRuntimeArtifact'],
    roleArn=current_runtime['roleArn'],
    networkConfiguration=current_runtime['networkConfiguration'],
    lifecycleConfiguration={
        'idleRuntimeSessionTimeout': 300  # 5 minutes
    }
)
print(f"Runtime updated with 5-minute idle timeout")

invoke_response_short = agentcore_runtime_short.invoke({"prompt": "What is 3+3?"})
print(f"Second runtime response: {invoke_response_short['response'][0]}")
```

## Cleanup

```python
launch_result.ecr_uri, launch_result.agent_id, launch_result.ecr_uri.split('/')[1]
```

```python
import boto3

agentcore_client = boto3.client('bedrock-agentcore', region_name=region)
agentcore_control_client = boto3.client('bedrock-agentcore-control', region_name=region)
ecr_client = boto3.client('ecr', region_name=region)

# Stop active session
if 'runtime_session_id' in locals() and runtime_session_id:
    try:
        agentcore_client.stop_runtime_session(
            agentRuntimeArn=launch_result.agent_arn,
            runtimeSessionId=runtime_session_id,
            qualifier='DEFAULT'
        )
        print(f"Session '{runtime_session_id}' stopped")
    except Exception as e:
        print(f"Failed to stop session '{runtime_session_id}': {e}")

# Delete runtimes
try:
    agentcore_control_client.delete_agent_runtime(agentRuntimeId=launch_result.agent_id)
    print(f"Original runtime '{launch_result.agent_id}' deleted")
except Exception as e:
    print(f"Failed to delete original runtime: {e}")

if 'launch_result_short' in locals():
    try:
        agentcore_control_client.delete_agent_runtime(agentRuntimeId=launch_result_short.agent_id)
        print(f"Short-timeout runtime '{launch_result_short.agent_id}' deleted")
    except Exception as e:
        print(f"Failed to delete short-timeout runtime: {e}")

# Delete ECR repos
try:
    ecr_client.delete_repository(repositoryName=launch_result.ecr_uri.split('/')[1], force=True)
    print(f"ECR repository '{launch_result.ecr_uri.split('/')[1]}' deleted")
except Exception as e:
    print(f"Failed to delete ECR repository: {e}")

if 'launch_result_short' in locals():
    try:
        ecr_client.delete_repository(repositoryName=launch_result_short.ecr_uri.split('/')[1], force=True)
        print(f"Second ECR repository '{launch_result_short.ecr_uri.split('/')[1]}' deleted")
    except Exception as e:
        print(f"Failed to delete second ECR repository: {e}")
```
