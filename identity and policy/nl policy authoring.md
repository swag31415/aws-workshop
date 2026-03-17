# AgentCore Policy - Natural Language Policy Authoring (NL2Cedar)

A hands-on demo of generating Cedar policies from natural language using Amazon Bedrock AgentCore Policy's NL2Cedar capability.

## 🚀 Quick Start

1. **Install dependencies**: `pip install -r requirements.txt`
2. **Open notebook**: `jupyter notebook NL-Authoring-Policy.ipynb`
3. **Follow the steps** in the notebook

> **Note**: This demo builds on the Getting-Started tutorial. If you haven't completed it, the notebook will automatically set up the required infrastructure.

## Overview

This demo showcases how to write authorization requirements in natural language and automatically convert them to Cedar syntax. The NL2Cedar capability helps you:

- Write policies in plain English instead of Cedar syntax
- Generate multiple policies from multi-line statements
- Create principal-based policies with identity attributes
- Verify that generated policies match your requirements

## What You'll Learn

- ✅ Generate Cedar policies from natural language descriptions
- ✅ Create simple single-statement policies
- ✅ Generate multiple policies from multi-line statements
- ✅ Write principal-scoped policies with identity attributes
- ✅ Understand different policy constructions and patterns

## Prerequisites

Before starting, ensure you have:

- AWS CLI configured with appropriate credentials
- Python 3.10+ with boto3 1.42.0+ installed
- `bedrock_agentcore_starter_toolkit` package installed
- Access to AWS Lambda (for target functions)
- Completed the **01-Getting-Started** tutorial (or let the notebook set it up automatically)

## Demo Scenario

This demo uses the **insurance underwriting system** from the Getting-Started tutorial with 3 Lambda tools:

1. **ApplicationTool** - Creates insurance applications
   - Parameters: `applicant_region`, `coverage_amount`

2. **RiskModelTool** - Invokes risk scoring model
   - Parameters: `API_classification`, `data_governance_approval`

3. **ApprovalTool** - Approves underwriting decisions
   - Parameters: `claim_amount`, `risk_level`

## Natural Language Policy Examples

### 1. Simple Single-Statement Policy

**Natural Language:**
```
Allow all users to invoke the application tool when the coverage amount
is under 1 million and the application region is US or CAN
```

**Generated Cedar Policy:**
```cedar
permit(
  principal,
  action == AgentCore::Action::"ApplicationToolTarget___create_application",
  resource == AgentCore::Gateway::"<gateway-arn>"
) when {
  (context.input.coverage_amount < 1000000) &&
  ((context.input.applicant_region == "US") ||
   (context.input.applicant_region == "CAN"))
};
```

### 2. Multi-Line Statements

**Natural Language:**
```
Allow all users to invoke the risk model tool when data governance approval is true.
Block users from calling the application tool unless coverage amount is present.
```

**Result:** Generates **2 separate policies** - one permit and one forbid policy.

### 3. Principal-Based Policies

**Natural Language:**
```
Allow principals with username "test-user" to invoke the risk model tool
```

**Generated Cedar Policy:**
```cedar
permit(
  principal,
  action == AgentCore::Action::"RiskModelToolTarget___invoke_risk_model",
  resource == AgentCore::Gateway::"<gateway-arn>"
) when {
  (principal.hasTag("username")) &&
  (principal.getTag("username") == "test-user")
};
```

**Natural Language:**
```
Forbid principals to access the approval tool unless they have
the scope group:Controller
```

**Generated Cedar Policy:**
```cedar
forbid(
  principal,
  action == AgentCore::Action::"ApprovalToolTarget",
  resource == AgentCore::Gateway::"<gateway-arn>"
) when {
  !((principal.hasTag("scope")) &&
    (principal.getTag("scope") like "*group:Controller*"))
};
```

**Natural Language:**
```
Block principals from using risk model tool and approval tool
unless the principal has role "senior-adjuster"
```

**Generated Cedar Policy:**
```cedar
forbid(
  principal,
  action in [AgentCore::Action::"RiskModelToolTarget",
             AgentCore::Action::"ApprovalToolTarget"],
  resource == AgentCore::Gateway::"<gateway-arn>"
) when {
  !((principal.hasTag("role")) &&
    (principal.getTag("role") == "senior-adjuster"))
};
```

## How NL2Cedar Works

1. **Schema Awareness**: The Gateway target schemas are provided to NL2Cedar to help the foundation model understand tool names and parameters

2. **Natural Language Input**: You provide authorization requirements in plain English

3. **Cedar Generation**: The system generates syntactically correct Cedar policies

4. **Policy Creation**: Generated policies can be directly created in your Policy Engine

## Workflow

The notebook guides you through:

1. **Environment Setup** - Verify credentials and dependencies
2. **Infrastructure Check** - Automatically set up Gateway if needed (from Getting-Started)
3. **Policy Engine Creation** - Create a Policy Engine for NL2Cedar policies
4. **Simple Policy Generation** - Generate a single policy from natural language
5. **Policy Creation** - Create the generated policy in the Policy Engine
6. **Multi-Line Generation** - Generate multiple policies from multi-line statements
7. **Principal-Based Policies** - Create identity-aware policies
8. **Cleanup** - Remove all created resources

## Best Practices

1. **Be Specific**: Clearly state the tool name, parameters, and conditions
2. **Use Exact Parameter Names**: Reference parameters as they appear in the Gateway schema
3. **Specify Principal Attributes**: For identity-based policies, mention the exact tag name
4. **One Concept Per Line**: For multi-line generation, separate distinct policies with consistent delimiters
5. **Test Generated Policies**: Always review generated Cedar syntax before deploying

## Additional Resources

- **Example Policies**: [Supported Cedar Policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/example-policies.html)
- **Getting Started Tutorial**: `../01-Getting-Started/README.md`

**Happy Building!** 🚀
## Amazon Bedrock AgentCore Policy - NL2Cedar Demo

## Overview

Welcome to the Amazon Bedrock AgentCore Policy hands-on demo! This notebook will guide you through the complete workflow of generating Cedar policies from natural language. This notebook will demonstrate the various types of policies that can be generated and demonstrate how to understand various policy constuctions.

### What is Natural Language Authoring in Amazon Bedrock AgentCore Policy?

NL2Cedar - Natural Language Authoring of Cedar Policies helps you write authorization requirements in natural language which are automatically convert to Cedar syntax as well as verified that the generated policies match your requirements.

## Prerequisites

Before starting, ensure you have:

- ✅ AWS CLI configured with appropriate credentials
- ✅ Python 3.10+ with boto3 installed
- ✅ `bedrock_agentcore_starter_toolkit` package installed
- ✅ Access to AWS Lambda (for target functions)

01-Getting-Started/AgentCore-Policy-Demo.ipynb sets up a Gateway for Insurance Underwriting Use case, woth 3 Lambda targets. We will use the same gateway setup.

Let's get started! 🚀
## Step 0: Environment Setup

First, let's verify our environment and import necessary libraries.

```python
%pip install -r requirements.txt
```

```python
# Import required libraries
import sys
import os
from pathlib import Path
import subprocess
import boto3
import json
import logging
import time

# Add the scripts directory to Python path
scripts_dir = Path.cwd() / "scripts"
if str(scripts_dir) not in sys.path:
    sys.path.insert(0, str(scripts_dir))

# Verify region
session = boto3.Session()
region = session.region_name or "us-east-1"

# Verify AWS credentials
try:
    sts = session.client("sts")
    identity = sts.get_caller_identity()
    print("✅ AWS Credentials Verified")
    print(f"   Account: {identity['Account']}")
    print(f"   User/Role: {identity['Arn']}")
except Exception as e:
    print(f"❌ AWS Credentials Error: {e}")
    print("   Please configure AWS CLI with: aws configure")
```

### Check if Gateway Setup from 08-AgentCore-policy/01-Getting-Started/AgentCore-Policy-Demo.ipynb exists. If not, the next step will setup a gateway for insurance underwriting with 3 Lambda targets

```python
# Check if Gateway for Insurance Underwriting exists

# Get the path to the Getting-Started directory
current_dir = Path.cwd()
getting_started_dir = current_dir.parent / "01-Getting-Started"
config_file = getting_started_dir / "config.json"
scripts_dir = getting_started_dir / "scripts"

print("🔍 Checking for configuration...")
print(f"Looking for: {config_file.relative_to(current_dir.parent.parent)}")

if config_file.exists():
    print("✅ Configuration file found!")

    # Optionally, verify it has the required fields
    import json

    try:
        with open(config_file, "r") as f:
            config = json.load(f)

        required_fields = ["lambdas", "gateway", "region"]
        missing_fields = [field for field in required_fields if field not in config]

        if missing_fields:
            print(f"⚠️  Warning: Config file is missing fields: {missing_fields}")
            print("   You may need to re-run the setup scripts.")
        else:
            print("✅ Configuration is complete!")

    except json.JSONDecodeError:
        print("⚠️  Warning: Config file exists but is not valid JSON")

else:
    print("❌ Configuration file not found!")
    print("\n" + "=" * 70)
    print("Setting up infrastructure...")
    print("=" * 70)

    # Change to the Getting-Started directory to run scripts
    os.chdir(getting_started_dir)

    try:
        # Step 1: Deploy Lambda functions
        print("\n📦 Step 1: Deploying Lambda functions...")
        print("-" * 70)
        deploy_lambda_script = scripts_dir / "lambda-target-setup" / "deploy_lambdas.py"
        result = subprocess.run(
            [sys.executable, str(deploy_lambda_script)], capture_output=True, text=True
        )
        print(result.stdout)

        # Step 2: Setup Gateway
        print("\n🌐 Step 2: Setting up AgentCore Gateway...")
        print("-" * 70)
        setup_gateway_script = scripts_dir / "setup_gateway.py"
        result = subprocess.run(
            [sys.executable, str(setup_gateway_script)], capture_output=True, text=True
        )
        print(result.stdout)

        print("\n" + "=" * 70)
        print("✅ Infrastructure setup complete!")
        print("=" * 70)

        # Verify config was created
        if config_file.exists():
            print(f"✅ Configuration file created: {config_file}")
        else:
            print("⚠️  Warning: Setup completed but config.json was not created")

    except Exception as e:
        print(f"\n❌ Setup failed: {e}")
        print("\nPlease run the setup scripts manually:")
        print(f"1. cd {getting_started_dir}")
        print("2. python scripts/lambda-target-setup/deploy_lambdas.py")
        print("3. python scripts/setup_gateway.py")
    finally:
        # Change back to original directory
        os.chdir(current_dir)

print("\n" + "=" * 70)
```
## Step 1: Create a Policy Engine

Now we'll create a Policy Engine to hold our Cedar policies

A Policy Engine is a collection of policies. It can be associated with a gateway for real-time enforcement of policies on the inbound traffic.
We will be creating policies in this policy engine in the upcoming steps

### Create Policy Engine

First, we'll create a Policy Engine to hold our Cedar policies:

```python
from bedrock_agentcore_starter_toolkit.operations.policy.client import PolicyClient

policy_client = PolicyClient(region_name=region)
policy_client.logger.setLevel(logging.INFO)

# Create a Policy Engine
print("🔧 Creating Policy Engine...")
engine = policy_client.create_or_get_policy_engine(
    name="InsurancePolicyEngine_NL2Cedar",
    description="Policy engine for insurance underwriting governance",
)
print(f"✓ Policy Engine: {engine['policyEngineId']}\n")

# Save Policy Engine in the configuration file
with open(config_file, "r") as f:
    config = json.load(f)

# Add policy engine information (without removing existing data)
config["policy_engine_id"] = engine["policyEngineId"]
config["policy_engine_arn"] = engine["policyEngineArn"]

# Write back the updated config
with open(config_file, "w") as f:
    json.dump(config, f, indent=2)
```

## Step 2: Generate policy from natural language

Now we will generate a Cedar policy from natural language using NL2Cedar capability. The policy creation using NL2Cedar involves two steps: first, the generation of a Cedar policy from natural language, and then creation of the policy in the Policy engine.

> **💡 Tip**: The schema of the targets on the Gateway are provided to the NL2Cedar capability to help the foundation model understand the names of the targets and the parameters.

The Gateway has 3 Lambda targets:
1. Application Tool: Simplified Application Creation (Mocked Up for Demo purpose)
 Creates insurance applications with applicant region and coverage amount
 Parameters:
 - applicant_region: Customer's geographic region
 - coverage_amount: Requested insurance coverage amount

2. Risk Model Tool: Simplified Risk Model Access (Mocked Up for Demo purpose)
 Invokes risk scoring model and returns assessment
 Parameters:
 - API_classification: API classification (public, internal, restricted)
 - data_governance_approval: Whether data governance has approved model usage

3. Approval Tool: - Insurance Approval Process (Mocked Up for Demo purpose)
 Approves underwriting decisions and claim amounts
 Parameters:
 - claim_amount: Insurance claim/coverage amount
 - risk_level: Risk level assessment (low, medium, high, critical)

 Our natural language statements can refer to any of these targets and introduce constraints on agent-tool access based on these parameters.

```python
# Create Cedar policy
print("\n📝 Generating Cedar Policy from Natural language...")
print("\n📝 Simple natural language statement")

nl_input = "Allow all users to invoke the application tool when the coverage amount is under 1 million and the application region is US or CAN"

result = policy_client.generate_policy(
    policy_engine_id=config["policy_engine_id"],
    name=f"nl_policy_{int(time.time())}",
    resource={"arn": config["gateway"]["gateway_arn"]},
    content={"rawText": nl_input},
    fetch_assets=True,
)
```

```python
if result.get("status") == "GENERATED" and result.get("generatedPolicies"):
    generated_policy = result["generatedPolicies"][0]
    cedar_statement = (
        generated_policy.get("definition", {}).get("cedar", {}).get("statement", "N/A")
    )

    print("Generated Cedar Policy:")
    print("=" * 60)
    print(cedar_statement)
    print("=" * 60)
```

## Step 2: Create a policy from the generated Cedar policy

```python
if result.get("status") == "GENERATED" and result.get("generatedPolicies"):
    generated_policy = result["generatedPolicies"][0]
    application_creation_policy = policy_client.create_policy(
        policy_engine_id=config["policy_engine_id"],
        name="application_creation_policy",
        description="Allow application creation when coverage is under $1M and region is US or CA",
        definition=generated_policy.get("definition", {}),
    )
```
## Other types of policy generations from natural language

### 1. Multi-line statements
When multi-line statements are provided, multiple policies will be generated and present in the result['generatedPolicies']. The consistently appearing delimited (be it comma, full stop, semi-colon, etc) will be picked up to distinguish between individual policy statements

```python
print("\n📝 Multi-line statement")

nl_input = """Allow all users to invoke the risk model tool when data governance approval is true.
Block users from calling the application tool unless coverage amount is present"""

result = policy_client.generate_policy(
    policy_engine_id=config["policy_engine_id"],
    name=f"nl_policy_{int(time.time())}",
    resource={"arn": config["gateway"]["gateway_arn"]},
    content={"rawText": nl_input},
    fetch_assets=True,
)

if result.get("status") == "GENERATED" and result.get("generatedPolicies"):
    for generated_policy in result["generatedPolicies"]:
        cedar_statement = (
            generated_policy.get("definition", {})
            .get("cedar", {})
            .get("statement", "N/A")
        )

        print("Generated Cedar Policy:")
        print("=" * 60)
        print(cedar_statement)
        print("=" * 60)
```

### 2. Principal Related Policy Statements
It is possible to create policies that assert conditions based on the principal scope, which is relayed through the idP representation in the form of the OAuth access token. As you can configure what attributes are stored in the OAuth token which can be custom, for NL2Cedar generation, providing the exact tag would help NL2Cedar create the correct Cedar policy

```python
print("\n📝 Principal Scope statements")

nl_inputs = [
    'Allow principals with username "test-user" to invoke the risk model tool',
    str(
        'Forbid principals to access the approval tool unless they have the scope group:Controller <idp_claims>["scope"]</idp_claims>'
    ),
    str(
        'Block principals from using risk model tool and approval tool unless the principal has role "senior-adjuster"'
    ),
]

for nl_input in nl_inputs:
    result = policy_client.generate_policy(
        policy_engine_id=config["policy_engine_id"],
        name=f"nl_policy_{int(time.time())}",
        resource={"arn": config["gateway"]["gateway_arn"]},
        content={"rawText": nl_input},
        fetch_assets=True,
    )

    if result.get("status") == "GENERATED" and result.get("generatedPolicies"):
        for generated_policy in result["generatedPolicies"]:
            cedar_statement = (
                generated_policy.get("definition", {})
                .get("cedar", {})
                .get("statement", "N/A")
            )
            print("=" * 60)
            print(f"Natural Language: {nl_input}")
            print("Generated Cedar Policy:")
            print("=" * 60)
            print(cedar_statement)
            print("=" * 60)
```
## CleanUp

```python
from bedrock_agentcore_starter_toolkit.operations.gateway.client import GatewayClient
from bedrock_agentcore_starter_toolkit.operations.policy.client import PolicyClient

with open(config_file, "r") as f:
    config = json.load(f)

# Clean up Policy Engine first
print("🧹 Cleaning up Policy Engine...")
policy_client = PolicyClient(region_name=config["region"])
policy_client.cleanup_policy_engine(config["policy_engine_id"])
print("✓ Policy Engine cleaned up\n")

# Then clean up Gateway
print("🧹 Cleaning up Gateway...")
gateway_client = GatewayClient(region_name=config["region"])
gateway_client.cleanup_gateway(
    config["gateway"]["gateway_id"], config["gateway"]["client_info"]
)
print("✅ Cleanup complete!")
```
