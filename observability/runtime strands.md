# AgentCore Observability on Amazon CloudWatch for Bedrock AgentCore Runtime Agents

This repository contains examples to showcase AgentCore Observability for Strands, CrewAI, and LlamaIndex agents hosted on Amazon Bedrock AgentCore Runtime using Amazon OpenTelemetry Python Instrumentation and Amazon CloudWatch. Observability helps developers trace, debug, and monitor agent performance in production through unified operational dashboards. With support for OpenTelemetry compatible telemetry and detailed visualizations of each step of the agent workflow, Amazon CloudWatch GenAI Observability enables developers to easily gain visibility into agent behavior and maintain quality standards at scale.

## Framework Examples

### Strands Agents

[Strands](https://strandsagents.com/latest/) provides a framework for building LLM applications with complex workflows, focusing on model-driven agentic development.

**Location**: `Strands Agents/`
- Tutorial: `runtime_with_strands_and_bedrock_models.ipynb`
- Features: Weather and calculator tools with Amazon Bedrock models

### CrewAI

[CrewAI](https://www.crewai.com/) enables multi-agent collaboration with role-based agent orchestration.

**Location**: `CrewAI/`
- Tutorial: `runtime-with-crewai-and-bedrock-models.ipynb`
- Features: Collaborative agent patterns

### LlamaIndex

[LlamaIndex](https://www.llamaindex.ai/) provides data framework for LLM applications with advanced retrieval and reasoning capabilities.

**Location**: `LlamaIndex/`
- Tutorial: `runtime_with_llamaindex_and_bedrock_models.ipynb`
- Features: FunctionAgent with arithmetic tools and comprehensive observability

## Getting Started

Each framework folder contains:

- A Jupyter notebook demonstrating AgentCore Runtime deployment and CloudWatch observability
- A requirements.txt file listing necessary dependencies
- A README.md with framework-specific instructions

## Usage

1. Navigate to the directory of the framework you want to explore
2. Install the requirements: `pip install -r requirements.txt`
3. Configure your AWS credentials
4. Open and run the Jupyter notebook

## Cleanup

After completing the examples:

1. Remove AgentCore Runtime deployments
2. Clean up any created ECR repositories
3. Delete CloudWatch log groups if no longer needed
## Hosting Strands Agents with Amazon Bedrock models in Amazon Bedrock AgentCore Runtime

## Overview

This tutorial shows how to host your existing agent, using Amazon Bedrock AgentCore Runtime. We will provide examples using Amazon Bedrock models and non-Bedrock models such as Azure OpenAI and Gemini. We will also showcase Observability through CloudWatch using AWS Opentelemetry Instrumentation and AgentCore Observability.

## Architecture

This tutorial shows how to deploy an existing agent to AgentCore runtime.

This example uses a Strands Agent using Amazon Bedrock models

In our example we will use a very simple agent with two tools: `get_weather` and `get_time`.

![](../assets/runtime_hosting_agent_strands_with_bedrock_model_architecture_runtime.png)

## Prerequisites

You need:

- Python 3.10+
- AWS credentials
- Amazon Bedrock AgentCore SDK
- Strands Agents
- Docker running
- Amazon CloudWatch Access
- Enable [transaction search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Enable-TransactionSearch.html) on Amazon CloudWatch.

```python
!pip install --force-reinstall -U -r requirements.txt --quiet
```

## Creating your agents and experimenting locally

Before we deploy our agents to AgentCore Runtime, let's develop and run them locally for experimentation purposes.

For production agentic applications we will need to decouple the agent creation process from the agent invocation one. With AgentCore Runtime, we will decorate the invocation part of our agent with the `@app.entrypoint` decorator and have it as the entry point for our runtime. Let's first look how each agent is developed during the experimentation phase.

The architecture here will look as following:

![](../assets/observability_Agentcore_runtime_hosted_Strands_Agents_architecture_local.png)

```python
%%writefile strands_claude.py
from strands import Agent, tool
from strands_tools import calculator # Import the calculator tool
import argparse
import json
from strands.models import BedrockModel

# Create a custom tool
@tool
def weather():
    """ Get weather """ # Dummy implementation
    return "sunny"

model_id = "global.anthropic.claude-haiku-4-5-20251001-v1:0"
model = BedrockModel(
    model_id=model_id,
)
agent = Agent(
    model=model,
    tools=[calculator, weather],
    system_prompt="You're a helpful assistant. You can do simple math calculation, and tell the weather."
)

def strands_agent_bedrock(payload):
    """
    Invoke the agent with a payload
    """
    user_input = payload.get("prompt")
    response = agent(user_input)
    return response.message['content'][0]['text']

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("payload", type=str)
    args = parser.parse_args()
    response = strands_agent_bedrock(json.loads(args.payload))
    print(response)
```

```python
!python strands_claude.py '{"prompt": "What is the weather now?"}'
```

## Preparing your agent for deployment on AgentCore Runtime

Let's now deploy our agents to AgentCore Runtime. To do so we need to:

- Import the Runtime App with `from bedrock_agentcore.runtime import BedrockAgentCoreApp`
- Initialize the App in our code with `app = BedrockAgentCoreApp()`
- Decorate the invocation function with the `@app.entrypoint` decorator
- Let AgentCoreRuntime control the running of the agent with `app.run()`

### Strands Agents with Amazon Bedrock model

Let's start with our Strands Agent using Amazon Bedrock model. All the others will work exactly the same.

```python
%%writefile strands_claude.py
from strands import Agent, tool
from strands_tools import calculator # Import the calculator tool
import argparse
import json
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from strands.models import BedrockModel

app = BedrockAgentCoreApp()

# Create a custom tool
@tool
def weather():
    """ Get weather """ # Dummy implementation
    return "sunny"

model_id = "global.anthropic.claude-haiku-4-5-20251001-v1:0"
model = BedrockModel(
    model_id=model_id,
)
agent = Agent(
    model=model,
    tools=[calculator, weather],
    system_prompt="You're a helpful assistant. You can do simple math calculation, and tell the weather."
)

@app.entrypoint
def strands_agent_bedrock(payload):
    """
    Invoke the agent with a payload
    """
    user_input = payload.get("prompt")
    print("User input:", user_input)
    response = agent(user_input)
    return response.message['content'][0]['text']

if __name__ == "__main__":
    app.run()
```

## What happens behind the scenes?

When you use `BedrockAgentCoreApp`, it automatically:

- Creates an HTTP server that listens on the port 8080
- Implements the required `/invocations` endpoint for processing the agent's requirements
- Implements the `/ping` endpoint for health checks (very important for asynchronous agents)
- Handles proper content types and response formats
- Manages error handling according to the AWS standards

## Deploying the agent to AgentCore Runtime

The `CreateAgentRuntime` operation supports comprehensive configuration options, letting you specify container images, environment variables and encryption settings. You can also configure protocol settings (HTTP, MCP) and authorization mechanisms to control how your clients communicate with the agent.

**Note:** Operations best practice is to package code as container and push to ECR using CI/CD pipelines and IaC

In this tutorial can will the Amazon Bedrock AgentCode Python SDK to easily package your artifacts and deploy them to AgentCore runtime.

### Configure AgentCore Runtime deployment

Next we will use our starter toolkit to configure the AgentCore Runtime deployment with an entrypoint, the execution role we just created and a requirements file. We will also configure the starter kit to auto create the Amazon ECR repository on launch.

During the configure step, your docker file will be generated based on your application code.

Please note that when using the `bedrock_agentcore_starter_toolkit` to configure your agent, it takes care of the opentelemetry instrumentation.

When configuring for containerized environment (such as docker) add the following command, an example is given below:

`CMD ["opentelemetry-instrument", "python", "runtime_agent_main.py"]`

![](../assets/runtime_hosting_agent_strands_with_bedrock_model_configure.png)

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
    agent_name=agent_name,
    memory_mode='NO_MEMORY'
)
response
```

### Launching agent to AgentCore Runtime

Now that we've got a docker file, let's launch the agent to the AgentCore Runtime. This will create the Amazon ECR repository and the AgentCore Runtime

![](../assets/runtime_hosting_agent_strands_with_bedrock_model_launch.png)

```python
launch_result = agentcore_runtime.launch()
launch_result
```

### Checking for the AgentCore Runtime Status

Now that we've deployed the AgentCore Runtime, let's check for it's deployment status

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

### Invoking AgentCore Runtime

Finally, we can invoke our AgentCore Runtime with a payload

![](../assets/runtime_hosting_agent_strands_with_bedrock_model_invoke.png)

```python
invoke_response = agentcore_runtime.invoke({"prompt": "How is the weather now?"})
invoke_response
```

### Processing invocation results

We can now process our invocation results to include it in an application

```python
from IPython.display import Markdown, display
import json
response_text = invoke_response['response'][0]
display(Markdown(response_text))
```

### Invoking AgentCore Runtime with boto3

Now that your AgentCore Runtime was created you can invoke it with any AWS SDK. For instance, you can use the boto3 `invoke_agent_runtime` method for it.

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

### AgentCore Observability on Amazon CloudWatch

To summarize, please follow the below steps to enable observability from AgentCore runtime hosted agents :

- Enable Transaction Search on Amazon CloudWatch
- The runtime agent is instrumented using opentelemtry command : `opentelemetry-instrument python any_runtime_agent.py`
- The requirements.txt file contains `aws-opentelemetry-distro` listed while deploying the agent on Bedrock Agentcore Runtime.

## Bedrock AgentCore Overview on GenAI Observability dashboard

You are able to view all your Agents that have observability in them and filter the data based on time frames, some examples are provided below :

![genai-observability.png](attachment:genai-observability.png)

In the main dashboard you are able to view runtime metrics accross all agents as shown below:

![runtime-all-agent-metrics.png](attachment:runtime-all-agent-metrics.png)

Now, if you click on the agent you just deployed you will be taken to a dashboard for the runtime metrics specific to this agent, you can also filter the data by a custom time frame:

![runtime-metrics-per-agent.png](attachment:runtime-metrics-per-agent.png)

In the Sessions View tab, you can navigate to all the sessions associated with this agent:

![Agent-sessions-view.png](attachment:Agent-sessions-view.png)

In the Trace View tab, you can look into the traces and span information for this agent on runtime.

![Agentcore-trace.png](attachment:Agentcore-trace.png)

Please click through the various features of GenAI observability dashboard to get more detailed information on traces.

## Cleanup (Optional)

Let's now clean up the AgentCore Runtime created

```python
launch_result.ecr_uri, launch_result.agent_id, launch_result.ecr_uri.split('/')[1]
```

```python
agentcore_control_client = boto3.client(
    'bedrock-agentcore-control',
    region_name=region
)
ecr_client = boto3.client(
    'ecr',
    region_name=region

)

runtime_delete_response = agentcore_control_client.delete_agent_runtime(
    agentRuntimeId=launch_result.agent_id,

)

response = ecr_client.delete_repository(
    repositoryName=launch_result.ecr_uri.split('/')[1],
    force=True
)
```
## Congratulations
