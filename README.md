# AWS AgentCore Workshop

Workshop content converted from Jupyter notebooks + supporting files.

## Runtime

- [[runtime/strands bedrock agent|Strands with Bedrock Models]]
- [[runtime/hosting mcp server|Hosting MCP Server]]
- [[runtime/hosting mcp server iam|Hosting MCP Server (IAM)]]
- [[runtime/streaming response|Streaming Response]]
- [[runtime/runtime context|Runtime Context]]
- [[runtime/large payloads|Large Payloads]]

## Gateway

- [[gateway/lambda to mcp oauth|Lambda to MCP (OAuth)]]
- [[gateway/lambda to mcp iam|Lambda to MCP (IAM)]]
- [[gateway/openapi to mcp|OpenAPI to MCP]]
- [[gateway/smithy to mcp|Smithy to MCP]]
- [[gateway/gateway search|Gateway Search]]

Specs: [[gateway/google calendar openapi|Google Calendar]] | [[gateway/nasa mars openapi|NASA Mars]] | [[gateway/s3 apis|S3]] | [[gateway/calc api|Calc]] | [[gateway/restaurant api|Restaurant]]

## Identity and Policy

### Identity (Auth)
- [[identity and policy/inbound auth|Inbound Auth]]
- [[identity and policy/outbound auth openai|Outbound Auth (OpenAI)]]
- [[identity and policy/outbound auth 3lo|Outbound Auth (3-Legged OAuth)]]
- [[identity and policy/outbound auth github|Outbound Auth (GitHub)]]

### Policy (Access Control)
- [[identity and policy/getting started|Getting Started]]
- [[identity and policy/nl policy authoring|Natural Language Policy Authoring]]
- [[identity and policy/fine grained access control|Fine-Grained Access Control]]

## Memory

### Short-Term
- [[memory/short term personal agent|Personal Agent]]
- [[memory/short term memory manager|Memory Manager]]

### Long-Term
- [[memory/long term overview|Overview]]

#### LangGraph Hooks
- [[memory/langgraph custom preferences|Custom User Preferences]]
- [[memory/langgraph episodic memory|Episodic Memory]]

#### LlamaIndex Memory Tool
- [[memory/llamaindex academic research|Academic Research]]
- [[memory/llamaindex investment advisor|Investment Advisor]]
- [[memory/llamaindex legal analyzer|Legal Analyzer]]
- [[memory/llamaindex medical assistant|Medical Assistant]]

#### Strands Hooks
- [[memory/strands hooks culinary self managed|Culinary (Self-Managed)]]
- [[memory/strands hooks culinary with citations|Culinary (with Citations)]]
- [[memory/strands hooks customer support inbuilt|Customer Support (Inbuilt)]]
- [[memory/strands hooks customer support override|Customer Support (Override)]]
- [[memory/strands hooks meeting notes|Meeting Notes]]
- [[memory/strands hooks math assistant|Math Assistant]]

#### Strands Memory Tool
- [[memory/strands tool culinary|Culinary Assistant]]
- [[memory/strands tool debugging|Debugging Assistant]]

#### Multi-Agent
- [[memory/multi agent healthcare|Healthcare]]
- [[memory/multi agent travel booking|Travel Booking]]

## Tools

### Code Interpreter
- [[tools/code interpreter/data analysis langchain|Data Analysis (Langchain)]]
- [[tools/code interpreter/data analysis strands|Data Analysis (Strands)]]

### Browser
- [[tools/browser/nova act getting started|NovaAct Getting Started]]
- [[tools/browser/nova act live view|NovaAct Live View]]
- [[tools/browser/browser use getting started|BrowserUse Getting Started]]
- [[tools/browser/strands getting started|Strands Getting Started]]
- [[tools/browser/browser observability|Observability]]
- [[tools/browser/live view embed dcv|Live View (DCV)]]
- [[tools/browser/web bot auth|Web Bot Auth]]
- [[tools/browser/public browser private vpc|Public Browser from Private VPC]]
- [[tools/browser/vpc browser from vpc|VPC Browser from VPC]]
- [[tools/browser/domain filtering|Domain Filtering]]
- [[tools/browser/browser profile|Browser Profile]]
- [[tools/browser/browser proxy|Browser Proxy]]
- [[tools/browser/browser extensions|Browser Extensions]]

## Observability

### Runtime-Hosted
- [[observability/runtime strands|Strands]]
- [[observability/runtime crewai|CrewAI]]
- [[observability/runtime llamaindex|LlamaIndex]]
- [[observability/runtime multi agent|Multi-Agent (Strands + LangGraph)]]

### Standalone
- [[observability/standalone strands|Strands Observability]]

### Advanced
- [[observability/data protection|Data Protection]]

## Evaluations

- [[evaluations/prereqs|Prerequisites]]
- [[evaluations/custom evaluators|Custom Evaluators]]

### Running Evaluations
- [[evaluations/strands on demand eval|Strands On-Demand]]
- [[evaluations/strands online eval|Strands Online]]
- [[evaluations/langgraph on demand eval|LangGraph On-Demand]]
- [[evaluations/langgraph online eval|LangGraph Online]]

### Advanced
- [[evaluations/boto3 eval by session|Boto3 Eval by Session]]
- [[evaluations/boto3 eval pipeline|Boto3 Eval Pipeline]]
- [[evaluations/simulating interactions langgraph|Simulating Interactions (LangGraph)]]
- [[evaluations/simulating interactions strands|Simulating Interactions (Strands)]]
- [[evaluations/groundtruth session discovery|Ground Truth Session Discovery]]
- [[evaluations/groundtruth multi session|Ground Truth Multi-Session]]
- [[evaluations/groundtruth evaluation|Ground Truth Evaluation]]

### Results
- [[evaluations/using eval results|Evaluation Analyzer]]
- [[evaluations/example agent output|Example Agent Output]]
