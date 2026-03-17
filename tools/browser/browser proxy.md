# AgentCore Browser with Squid Proxy

This example deploys an Amazon Bedrock AgentCore Browser that routes all web traffic through a Squid forward proxy running on EC2. The proxy authenticates requests via Secrets Manager and ships access logs to S3, giving you a full audit trail of every URL the browser visits.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│  VPC (10.0.0.0/16)                                  │
│                                                     │
│  ┌─────────────────────┐  ┌──────────────────────┐  │
│  │  Private Subnet     │  │  Public Subnet       │  │
│  │                     │  │                      │  │
│  │  AgentCore Browser  │──│  Squid EC2 (:3128)   │──── Internet
│  │  (VPC mode)         │  │  ├─ basic auth       │  │
│  │                     │  │  ├─ access logs → S3 │  │
│  └─────────────────────┘  │  └─ creds ← Secrets Mgr │
│                           └──────────────────────┘  │
│                                                     │
│  S3 Bucket (squid-logs)    Secrets Manager (creds)  │
└─────────────────────────────────────────────────────┘
```

The browser's security group only allows egress to Squid on port 3128 — there is no NAT Gateway, so the proxy is the sole path to the internet.

## Quick Deploy

To create the stack using CloudFormation, use following script:

[![Launch Stack](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](agentcore-browser-proxy.yaml)

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| VpcCidr | `10.0.0.0/16` | CIDR block for the VPC |
| AvailabilityZone | — | AZ for all subnets |
| BrowserName | `proxy_browser` | AgentCore Browser name |
| SquidInstanceType | `t3.micro` | EC2 instance type for Squid |

Proxy credentials (username + random password) are auto-generated in Secrets Manager.

## What Gets Deployed

| Resource | Purpose |
|----------|---------|
| VPC + 2 subnets | Network isolation |
| EC2 (Squid) | Forward proxy with basic auth |
| Secrets Manager secret | Proxy credentials (auto-generated) |
| S3 bucket | Squid access logs (90-day lifecycle) |
| AgentCore Browser | VPC mode, egress locked to proxy |
| IAM roles | Least-privilege for browser + EC2 |

## Verify the Proxy

After deployment, get the stack outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name agentcore-browser-proxy \
  --query 'Stacks[0].Outputs' --output table
```

### Option A: Notebook

```bash
pip install -r requirements.txt
```

Load `verify_proxy.ipynb` in Kiro IDE or your favorite IDE.

### Option B: Script

```bash
pip install -r requirements.txt
python verify_proxy.py
```

Both will:

1. Read the Browser ID, Squid IPs, and secret ARN from CloudFormation
2. Start a browser session with `proxyConfiguration` pointing to Squid
3. Navigate to `icanhazip.com` and compare the observed IP to Squid's public IP
4. Print PASS if they match

### Proxy Configuration Structure

The `proxyConfiguration` passed to `start_browser_session()`:

```json
{
  "proxies": [{
    "externalProxy": {
      "server": "<squid-private-ip>",
      "port": 3128,
      "credentials": {
        "basicAuth": {
          "secretArn": "arn:aws:secretsmanager:..."
        }
      }
    }
  }]
}
```

You can also add `domainPatterns` to route only specific domains through the proxy, and use `bypass.domainPatterns` to skip the proxy for certain domains.

## Access Logs

Squid access logs are synced to S3 every 5 minutes:

```
s3://<stack>-squid-logs-<account>/squid-logs/YYYY/MM/DD/HH/<instance>-access.log.<n>
```

List recent logs:

```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name agentcore-browser-proxy \
  --query 'Stacks[0].Outputs[?OutputKey==`LogBucketName`].OutputValue' --output text)
aws s3 ls "s3://$BUCKET/squid-logs/" --recursive
```

## Files

| File | Description |
|------|-------------|
| `agentcore-browser-proxy.yaml` | CloudFormation template |
| `verify_proxy.py` | CLI verification script |
| `verify_proxy.ipynb` | Notebook version with S3 log check |
| `requirements.txt` | Python dependencies |

## Cleanup

```bash
# Empty the log bucket first (required before stack deletion)
BUCKET=$(aws cloudformation describe-stacks --stack-name agentcore-browser-proxy \
  --query 'Stacks[0].Outputs[?OutputKey==`LogBucketName`].OutputValue' --output text)
aws s3 rm "s3://$BUCKET" --recursive

aws cloudformation delete-stack --stack-name agentcore-browser-proxy
```

## Security Considerations

- Browser runs in a private subnet with no direct internet access
- All web traffic is forced through the authenticated Squid proxy
- Proxy credentials are stored in Secrets Manager (never in plaintext)
- S3 log bucket has public access blocked and server-side encryption
- Squid security group only accepts connections from the browser security group

## Verify Browser Proxy Routing

This notebook verifies that the AgentCore Browser routes traffic through the Squid proxy

deployed by `agentcore-browser-proxy.yaml`.

The stack deploys:

- **Squid proxy** on EC2 in a public subnet (with basic auth via Secrets Manager)
- **AgentCore Browser** in a private subnet (VPC mode, egress locked to Squid:3128)
- **S3 bucket** receiving Squid access logs every 5 minutes

### Prerequisites

1. Deploy the `agentcore-browser-proxy.yaml` CloudFormation stack
2. Install dependencies and **restart your kernel**:

```python
!pip install -qU -r requirements.txt
```

### 1. Read CloudFormation outputs

Pull the Browser ID, Squid IPs, and Secrets Manager ARN from the stack.

```python
import boto3
from urllib.parse import urlparse
from botocore.auth import SigV4Auth
from botocore.awsrequest import AWSRequest

STACK_NAME = "agentcore-browser-proxy"

session = boto3.Session()
REGION = session.region_name
print(f"Region: {REGION}")
browser_client = session.client("bedrock-agentcore")

cfn = session.client("cloudformation")
outputs = {o["OutputKey"]: o["OutputValue"]
           for o in cfn.describe_stacks(StackName=STACK_NAME)["Stacks"][0]["Outputs"]}

BROWSER_ID = outputs["BrowserId"]
SQUID_IP = outputs["SquidPrivateIp"]
SQUID_PUBLIC_IP = outputs["SquidPublicIp"]
SECRET_ARN = outputs["ProxySecretArn"]
LOG_BUCKET = outputs["LogBucketName"]

print(f"Browser ID:       {BROWSER_ID}")
print(f"Squid private IP: {SQUID_IP}")
print(f"Squid public IP:  {SQUID_PUBLIC_IP}")
print(f"Log bucket:       {LOG_BUCKET}")
```

### 2. Start a proxied browser session

Build the `proxyConfiguration` pointing to the Squid instance and start a session.

The browser will route all web traffic through the proxy.

```python
proxy_config = {
    "proxies": [{
        "externalProxy": {
            "server": SQUID_IP,
            "port": 3128,
            "credentials": {
                "basicAuth": {"secretArn": SECRET_ARN}
            },
        }
    }]
}

response = browser_client.start_browser_session(
    browserIdentifier=BROWSER_ID,
    proxyConfiguration=proxy_config,
)
session_id = response["sessionId"]
ws_url = (
    f"wss://bedrock-agentcore.{REGION}.amazonaws.com"
    f"/browser-streams/{BROWSER_ID}/sessions/{session_id}/automation"
)
print(f"Session ID: {session_id}")

# Sign the WebSocket URL with SigV4
credentials = session.get_credentials()
https_url = ws_url.replace("wss://", "https://")
parsed = urlparse(https_url)
request = AWSRequest(method="GET", url=https_url, headers={"host": parsed.netloc})
SigV4Auth(credentials, "bedrock-agentcore", REGION).add_auth(request)
headers = {k: v for k, v in request.headers.items()}
```

### 3. Verify proxy routing

Connect via Playwright and navigate to an IP detection service.

If the proxy is working, the observed IP should match the Squid instance's public IP.

```python
from playwright.async_api import async_playwright

async with async_playwright() as p:
    browser = await p.chromium.connect_over_cdp(ws_url, headers=headers)
    page = (
        browser.contexts[0].pages[0]
        if browser.contexts
        else await browser.new_context().new_page()
    )

    print("Checking browser's public IP via icanhazip.com...")
    await page.goto("https://icanhazip.com", timeout=15000, wait_until="domcontentloaded")
    observed_ip = (await page.inner_text("body")).strip()

    print(f"\n{'=' * 50}")
    print(f"Expected IP (Squid public): {SQUID_PUBLIC_IP}")
    print(f"Observed IP (browser):      {observed_ip}")
    match = observed_ip == SQUID_PUBLIC_IP
    print(f"Result: {'PASS' if match else 'FAIL'} — traffic {'is' if match else 'is NOT'} routed through proxy")
    print(f"{'=' * 50}")

    await browser.close()
```

### 4. Stop the session

```python
browser_client.stop_browser_session(browserIdentifier=BROWSER_ID, sessionId=session_id)
print(f"Session {session_id} stopped")
```

### Troubleshooting

- **IP mismatch**: Check that the browser security group only allows egress to Squid:3128
- **Connection timeout**: Verify Squid is running — SSH to the EC2 instance and check `systemctl status squid`
- **Auth errors**: Verify the Secrets Manager secret matches the Squid htpasswd — check `/var/log/squid/access.log` on the instance
- **No S3 logs**: Logs sync every 5 minutes via cron — check `/var/log/user-data.log` on the instance for setup errors
