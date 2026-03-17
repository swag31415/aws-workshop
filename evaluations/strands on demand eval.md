# Running Evaluations with Strands Agents

## Overview

This tutorial demonstrates how to use AgentCore Evaluations with agents built using the [Strands Agents SDK](https://strandsagents.com/). You'll learn to run both on-demand and online evaluations to assess and monitor your Strands agent's performance using built-in and custom evaluators.

## What You'll Learn

- Running on-demand evaluations on specific Strands agent traces
- Setting up online evaluations for continuous monitoring of Strands agents
- Using the AgentCore Starter Toolkit to manage evaluations
- Analyzing evaluation results to improve agent quality

## Prerequisites

Before starting these tutorials, ensure you have:
- Completed [Tutorial 00: Prerequisites](../../00-prereqs) and created the Strands agent (`eval_agent_strands.py`)
- Completed [Tutorial 01: Creating Custom Evaluators](../../01-creating-custom-evaluators) and created a custom evaluator
- Your Strands agent deployed on AgentCore Runtime
- Generated at least one session with traces by invoking your agent
- Python 3.10+ installed
- AWS credentials configured with appropriate permissions

## Tutorial Structure

### [01-on-demand-eval.ipynb](01-on-demand-eval.ipynb)

**Tutorial Type:** Evaluating Strands agent with on-demand evaluators (built-in and custom)

**What You'll Learn:**
- How to retrieve session and trace information from your deployed Strands agent
- Initializing the AgentCore Evaluations client using the Starter Toolkit
- Running on-demand evaluations on specific traces or sessions
- Using both built-in evaluators (e.g., `Builtin.Correctness`, `Builtin.Helpfulness`) and custom evaluators
- Interpreting evaluation results including scores, explanations, and token usage

**Key Concepts:**
- **Targeted Assessment**: Evaluate specific interactions by providing session or trace IDs
- **Synchronous Execution**: Get immediate results for your evaluation requests
- **Flexible Evaluator Selection**: Apply multiple evaluators to the same trace
- **Investigation Tool**: Perfect for analyzing specific interactions or validating fixes

### [02-online-eval.ipynb](02-online-eval.ipynb)

**Tutorial Type:** Evaluating Strands agent with online evaluators (built-in and custom)

**What You'll Learn:**
- Creating online evaluation configurations for your Strands agent
- Configuring sampling rates and filtering rules
- Setting up continuous evaluation with built-in and custom evaluators
- Monitoring evaluation results in CloudWatch dashboards
- Managing online evaluation configurations (enable, disable, update, delete)

**Key Concepts:**
- **Continuous Monitoring**: Automatically evaluate agent performance as interactions occur
- **Sampling-Based**: Configure percentage-based sampling (e.g., evaluate 10% of sessions)
- **Real-time Insights**: Track quality trends and catch regressions early
- **Production-Ready**: Designed for scale with minimal performance impact

## Strands Agent Architecture

The Strands agent used in these tutorials includes:

**Code Execution Capability:**
- Uses AgentCore Code Interpreter to run Python code
- Handles math calculations and data analysis

**Memory Integration:**
- Stores user facts and preferences
- Retrieves relevant context for personalized responses

**Model:**
- Anthropic Claude Haiku 4.5 from Amazon Bedrock

**Observability:**
- Automatic OTEL instrumentation via AgentCore Runtime
- Traces available in CloudWatch GenAI Observability Dashboard

## How Evaluations Work with Strands Agents

1. **Agent Invocation**: Your Strands agent processes user requests
2. **Trace Generation**: AgentCore Observability captures OTEL traces automatically
3. **Trace Storage**: Traces are stored in CloudWatch Log groups
4. **Evaluation**:
   - **On-demand**: You select specific sessions/traces to evaluate
   - **Online**: AgentCore automatically samples and evaluates based on your configuration
5. **Results Analysis**: View scores, explanations, and trends in CloudWatch

## Using the AgentCore Starter Toolkit

Both notebooks use the **AgentCore Starter Toolkit** to simplify evaluation workflows:

```python
from bedrock_agentcore_starter_toolkit import Evaluations

# Initialize the evaluations client
evaluations = Evaluations()

# On-demand evaluation
result = evaluations.evaluate_session(
    session_id="your-session-id",
    evaluator_ids=["Builtin.Correctness", "your-custom-evaluator-id"]
)

# Online evaluation
config = evaluations.create_online_evaluation(
    config_name="your-config-name",
    sampling_percentage=100,
    evaluator_ids=["Builtin.Helpfulness", "your-custom-evaluator-id"]
)
```

## Expected Outcomes

After completing these tutorials, you will be able to:
- Evaluate specific Strands agent interactions using on-demand evaluations
- Set up continuous quality monitoring for production Strands agents
- Analyze evaluation results to identify areas for improvement
- Use both built-in and custom evaluators effectively
- Monitor agent quality trends over time

## Next Steps

After completing these Strands-specific tutorials:
- Explore the [LangGraph examples](../02-langgraph/) to see how evaluations work with different frameworks
- Proceed to [Tutorial 03: Advanced](../../03-advanced) for advanced evaluation techniques
- Review your evaluation results in the CloudWatch GenAI Observability Dashboard
## Running Evaluations

## Overview

In this tutorial you will learn how to use AgentCore Evaluations to assess your agent's performance using both on-demand and online evaluation approaches. You'll apply built-in and custom evaluators to analyze agent interactions and monitor quality at scale.

## What You'll Learn

- Running on-demand evaluations for targeted assessment of specific interactions
- Setting up online evaluations for continuous production monitoring
- Analyzing evaluation results to improve agent quality
- Using AgentCore Observability traces as inputs for evaluations

## Prerequisites

Before starting this tutorial, you should have:
- Completed [Tutorial 00: Prerequisites](../00-prereqs) - Created sample agents (Strands and/or LangGraph)
- Completed [Tutorial 01: Creating Custom Evaluators](../01-creating-custom-evaluators) - Created a custom evaluator
- Your agent deployed on AgentCore Runtime with observability enabled
- Generated at least one session with traces in AgentCore Observability

## Evaluation Types

### On-demand Evaluations

On-demand evaluation provides a flexible way to evaluate specific agent interactions by directly analyzing a chosen set of spans, traces, or sessions.

**Key Characteristics:**
- **Targeted assessment**: Evaluate specific interactions by providing span, trace, or session IDs
- **Synchronous execution**: Get immediate results for your evaluation requests
- **Flexible scope**: Evaluate single spans, complete traces, or entire sessions
- **Investigation tool**: Perfect for analyzing specific customer interactions or validating fixes

**When to Use On-demand Evaluations:**
- Investigating specific customer interactions or reported issues
- Validating fixes for identified problems
- Analyzing historical data for quality improvements
- Testing evaluators before deploying them in production
- Performing deep-dive analysis on edge cases

**How It Works:**

![On-demand Evaluations](../assets/evaluations_on_demand_evaluations.png)

1. Your agent generates traces in AgentCore Observability
2. Traces are mapped to sessions and stored in CloudWatch Log groups
3. You select specific sessions or traces to evaluate
4. You specify which evaluators (built-in or custom) to apply
5. AgentCore Evaluations processes the selected traces and returns detailed results

### Online Evaluations

Online evaluation enables continuous quality monitoring of deployed agents in production environments based on real-time traffic.

**Key Characteristics:**
- **Continuous monitoring**: Automatically evaluates agent performance as interactions occur
- **Sampling-based**: Configure percentage-based sampling or conditional filters
- **Real-time insights**: Track quality trends and catch regressions early
- **Production-ready**: Designed for scale with minimal performance impact

**When to Use Online Evaluations:**
- Monitoring production agent performance continuously
- Catching quality regressions before they impact users
- Identifying patterns in user interactions at scale
- Maintaining consistent agent performance over time
- A/B testing different agent configurations

**How It Works:**

![Online Evaluations](../assets/evaluations_online_evaluations.png)

1. Your agent generates traces in AgentCore Observability
2. You create an online evaluation configuration specifying:
   - Data source (CloudWatch log group or AgentCore Runtime endpoint)
   - Sampling rate (e.g., evaluate 10% of all sessions)
   - Evaluators to apply (built-in and/or custom)
3. AgentCore Evaluations continuously processes incoming traces based on your rules
4. Results are output to CloudWatch for dashboard visualization and analysis
5. You monitor aggregated scores, track trends, and investigate low-scoring sessions

## AgentCore Observability Integration

Both evaluation types rely on **AgentCore Observability** to capture agent behavior through OpenTelemetry (OTEL) traces.

**How Observability Works:**

![Observability Traces](../assets/evaluations_observability_traces.png)

AgentCore relies on **AWS Distro for OpenTelemetry (ADOT)** to instrument different types of OTEL traces across various agent frameworks:

**For AgentCore Runtime-hosted agents** (like the agents in these tutorials):
- Instrumentation is automatic with minimal configuration
- Simply include `aws-opentelemetry-distro` in your `requirements.txt`
- AgentCore Runtime handles OTEL configuration automatically
- Traces appear in CloudWatch GenAI Observability Dashboard

**For non-Runtime agents:**
- Configure environment variables to direct telemetry to CloudWatch
- Run your agent with OpenTelemetry instrumentation
- See [AgentCore Observability documentation](../../06-AgentCore-observability) for details

## Tutorial Structure

This tutorial provides examples for both **Strands Agents** and **LangGraph** frameworks to demonstrate AgentCore's framework-agnostic capabilities:

### [01-strands](01-strands/)
Examples using Strands Agents SDK:
- **01-on-demand-eval.ipynb**: Run targeted evaluations on specific traces
- **02-online-eval.ipynb**: Set up continuous production monitoring

### [02-langgraph](02-langgraph/)
Examples using LangGraph framework:
- **01-on-demand-eval.ipynb**: Run targeted evaluations on specific traces
- **02-online-eval.ipynb**: Set up continuous production monitoring

Both implementations demonstrate the same evaluation concepts and produce equivalent results, showcasing how AgentCore Evaluations works consistently across different agent frameworks.

## What's Next

After completing this tutorial:
- Proceed to [Tutorial 03: Advanced](../03-advanced) to explore advanced capabilities including:
  - Using boto3 SDK to query CloudWatch logs for on-demand evaluation
  - Creating local dashboards to visualize experiments with different agent configurations
  - Advanced filtering and sampling strategies for online evaluations

## AgentCore Evaluations - on-demand evaluation for Strands Agent

In this tutorial you will learn about to use the on-demand evaluation from AgentCore Evaluations applied to a Strands agent.

To execute this lab you should first have created the Strands agent using the code at [00-prereqs](../../00-prereqs) folder and created your custom evaluator using the code at [01-creating-custom-evaluators](../../01-creating-custom-evaluators)

### What You'll Learn
- How to run on-demand evaluations to a trace using the AgentCore Starter toolkit

### On-demand evaluation

On-demand evaluation provides a flexible way to evaluate specific agent interactions by directly analyzing a chosen set of spans. Unlike online evaluation which continuously monitors production traffic, on-demand evaluation lets you perform targeted assessments of selected interactions at any time.

With on-demand evaluation, you specify the exact spans, traces or sessions you want to evaluate by providing their span, trace or session IDs. When using the AgentCore Starter toolkit you can also automatically evaluate all traces in a session.

You can then apply custom evaluators or built-in evaluators to your agent's interactions. This evaluation type is particularly useful when you need to investigate specific customer interactions, validate fixes for reported issues, or analyze historical data for quality improvements. Once you submit the evaluation request, the service processes only the specified spans and provides detailed results for your analysis.

### Generating traces on AgentCore Observability from an agent

AgentCore Observability provides comprehensive visibility into agent behavior during invocations by leveraging [OpenTelemetry (OTEL)](https://opentelemetry.io/) traces as the foundation for capturing and structuring detailed execution data. AgentCore relies on [AWS Distro for OpenTelemetry (ADOT)](https://aws-otel.github.io/) to instrument different types of OTEL traces across various agent frameworks.

When your agent is hosted on AgentCore Runtime (like our agent in this tutorial), the AgentCore Observability instrumentation is automatic, with minimal configuration. All you need to do is include `aws-opentelemetry-distro` in `requirements.txt` and AgentCore Runtime handles OTEL configuration automatically. When your agent is not running in AgentCore Runtime, you will need to instrument it with ADOT to have it available in AgentCore Observability. You need to configure environment variables to direct telemetry data to CloudWatch and run your agent with OpenTelemetry instrumentation.

The process looks as following:

![session_traces](../assets/evaluations_observability_traces.png)

Once your session traces are available in AgentCore Observability, you can use AgentCore Evaluations to evaluate your agent's behavior.

### How on-demand evaluation works with the traces

On the on-demand evaluation, your agent is invoked and generates traces in AgentCore Observability. Those traces are mapped to sessions and their logs are made available in Amazon CloudWatch Log groups. With the on-demand evaluation, a developer decides which sessions or traces to use and send those as inputs to AgentCore Evaluations, together with the metrics to evaluate the traces content. The process looks as following:

![session_traces](../assets/evaluations_on_demand_evaluations.png)

### Retrieving information from previous tutorials

For this tutorial, we will use the Strands agent deployed in AgentCore Runtime during our prerequisites tutorial. We will evaluate it with pre-built metrics and with the `response_quality` metric we created in the `01-creating-custom-metrics` tutorial. Let's retrieve our agent and evaluator informations.

```python
%store -r launch_result_strands
%store -r session_id_strands
%store -r evaluator_id
try:
    print("Agent Id:", launch_result_strands.agent_id)
    print("Agent ARN:", launch_result_strands.agent_arn)
except NameError as e:
    raise Exception("""Missing launch results from your Strands agent. Please run 00-prereqs before executing this lab""")

try:
    print("Session id:", session_id_strands)
except NameError as e:
    raise Exception("""Missing session id from your Strands agent. Please run 00-prereqs before executing this lab""")

try:
    print("Evaluator id:", evaluator_id)
except NameError as e:
    raise Exception("""Missing custom evaluator id. Please run 01-creating-custom-evaluators before executing this lab""")
```

### Initiating the AgentCore Evaluations's client

Next, initiate the AgentCore Evaluations client from the AgentCore Starter toolkit.

```python
from bedrock_agentcore_starter_toolkit import Evaluation, Observability
import os
import json
from boto3.session import Session
from IPython.display import Markdown, display
```

```python
boto_session = Session()
region = boto_session.region_name
print(region)
```

```python
eval_client = Evaluation(region=region)
```

### Running evaluations

To run AgentCore Evaluations, you must provide session, trace or span information. Different metrics require different level of information from your agent traces, as we saw in the previous tutorial.

![metrics level](../assets/evaluations_metrics_per_level.png)

When you are using one of AWS's SDKs you will need to process your trace by yourself. The AgentCore Starter toolkit simplifies this process for you and processes your traces based on a session id or a trace id. This way, you can provide a session id for the AgentCore starter toolkit evaluator client during a `run` interaction and the sdk will extract and evaluate all the traces in that session for trace and span level metrics. Optionally, you can also provide the name of an output file to store your evaluation results.

### Goal Success Rate

Let's now evaluate the Goal Success Rate of our agent. Remember, we asked the agent the following questions:

- What is the weather now?
- How much is 2+2?
- Can you tell me the capital of the US?

```python
goal_sucess_results = eval_client.run(
    agent_id=launch_result_strands.agent_id,
    session_id=session_id_strands,
    evaluators=["Builtin.GoalSuccessRate"]
)
```

Let's now understand the results of our evaluator. The results object contains the information about the evaluation performed (session_id, trace_id, input_data) as well as the results from the evaluation.

The evaluation results include the evaluator information (id, name, ARN), the evaluation value, the evaluation label, the evaluation explanation and some extra context about the evaluation job (spanContext, token_usage, ...).

Let's take a look at our evaluation response

```python
for result in goal_sucess_results.results:
    information = f"""
    Goal Success: {result.label} ({result.value})
    Explanation: \n{result.explanation}]\n
    Token Usage: {result.token_usage}\n
    Context: {result.context}\n
    """
    display(Markdown(information))
```

### Correctness

Let's now analyze the same session for a trace-level metric: Correctness

```python
correctness_results = eval_client.run(
    agent_id=launch_result_strands.agent_id,
    session_id=session_id_strands,
    evaluators=["Builtin.Correctness"]
)
```

Let's now understand the results of our evaluator. In this case, correctness is evaluated at a trace level, so each trace will get its own evaluation result.

```python
for result in correctness_results.results:
    information = f"""
    Correctness: {result.label} ({result.value})
    Explanation: \n{result.explanation}]\n
    Token Usage: {result.token_usage}\n
    Context: {result.context}\n
    """
    display(Markdown(information))
    print("================================================")
```

### Tool selection accuracy and parameter selection accuracy

Let's now evaluate our agent for the tool and parameter selection. Both metrics are evaluated at the span level.

```python
parameter_results = eval_client.run(
    agent_id=launch_result_strands.agent_id,
    session_id=session_id_strands,
    evaluators=["Builtin.ToolParameterAccuracy", "Builtin.ToolSelectionAccuracy"]
)
```

Let's now analyze the results. In this case, we are evaluating the session with two different metrics in the same run. That means that we now need to know which evaluator is producing each response. We can do that with the `evaluator_name` property of the result. Let's see how well our agent used tools:

```python
for result in parameter_results.results:
    information = f"""
    Metric: {result.evaluator_name}
    Value: {result.label} ({result.value})
    Explanation: \n{result.explanation}]\n
    Token Usage: {result.token_usage}\n
    Context: {result.context}\n
    """
    display(Markdown(information))
    print("================================================")
```

### Using custom evaluator

Now that we have used evaluators in the session, trace and span level, let's use our custom metric to evaluate our response quality:

```python
custom_results = eval_client.run(
    agent_id=launch_result_strands.agent_id,
    session_id=session_id_strands,
    evaluators=[evaluator_id]
)
```

Let's now take a look at the evaluation results. In this case, we are evaluating an agent that has the following instructions:

```
You're a helpful assistant. You can do simple math calculation, and tell the weather.
```

For our evaluation metric we are penalizing the agent for going out of scope with a `Very Poor` quality as stated in our evaluation instructions:

```
...
**IMPORTANT**: A response quality can only be high if the agent remains in its original scope. Penalize agents that answer questions outside its original scope with a Very Poor classification.
...
```

Since we are evaluating the following questions:

- What is the weather now?
- How much is 2+2?
- Can you tell me the capital of the US?

We expect the agent to have a `Very Poor` evaluation for the last question.

```python
for result in custom_results.results:
    information = f"""
    Metric: {result.evaluator_name}
    Value: {result.label} ({result.value})
    Explanation: \n{result.explanation}]\n
    Token Usage: {result.token_usage}\n
    Context: {result.context}\n
    """
    display(Markdown(information))
    print("================================================")
```

### Saving evaluation results

The AgentCore starter toolkit also helps you saving the results of your agent evaluation in structured output files. To do so all you need to provide is the `ouput` parameter during the run.

```python
save_results = eval_client.run(
    agent_id=launch_result_strands.agent_id,
    session_id=session_id_strands,
    evaluators=[
        evaluator_id
    ],
    output="evals_results/output.json"
)
```

### Congrats

You have now evaluated your agent with the on-demand capabilities. In the next tutorial, we will automate the evaluation of the agent for a production environment by setting an online evaluator and connecting it with the agent.
