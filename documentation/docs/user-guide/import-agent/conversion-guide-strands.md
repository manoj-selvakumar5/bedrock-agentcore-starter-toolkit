# Complete Guide: Converting Bedrock Agents to AgentCore with Strands

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Understanding the Conversion Process](#understanding-the-conversion-process)
4. [Feature Mapping](#feature-mapping)
5. [Step-by-Step Conversion Guide](#step-by-step-conversion-guide)
6. [Configuration Deep Dive](#configuration-deep-dive)
7. [Migration Patterns](#migration-patterns)
8. [Testing Your Converted Agent](#testing-your-converted-agent)
9. [Deployment Strategies](#deployment-strategies)
10. [Troubleshooting](#troubleshooting)
11. [Best Practices](#best-practices)
12. [Example Scenarios](#example-scenarios)

## Introduction

This guide provides comprehensive instructions for converting Amazon Bedrock Agents to AgentCore using the Strands framework. Strands offers an AWS-native approach to agent development with streamlined patterns, making it ideal for teams already working within the AWS ecosystem.

### Why Convert to AgentCore with Strands?

- **AWS-Native Development**: Seamless integration with AWS services
- **Enhanced Capabilities**: Access to AgentCore primitives (Memory, Code Interpreter, Observability, Gateway)
- **Production-Ready**: Built-in deployment to serverless AgentCore Runtime
- **Framework Flexibility**: Modern, maintainable code structure
- **Cost Optimization**: Leverage serverless infrastructure

### What This Guide Covers

- Complete migration process from Bedrock Agents to AgentCore
- Detailed feature mapping and compatibility
- Hands-on examples and troubleshooting
- Production deployment strategies

## Prerequisites

### Required Software and Tools

1. **AgentCore CLI Installation**
   ```bash
   # Install the AgentCore Starter Toolkit
   pip install agentcore-cli
   
   # Verify installation
   agentcore --version
   ```

2. **AWS Configuration**
   ```bash
   # Configure AWS credentials using one of these methods:
   
   # Option 1: Using AWS CLI
   aws configure
   
   # Option 2: Using ADA (for enterprise users)
   ada credentials update
   
   # Option 3: Environment variables
   export AWS_ACCESS_KEY_ID=your_key_id
   export AWS_SECRET_ACCESS_KEY=your_secret_key
   export AWS_REGION=us-east-1
   ```

3. **Python Environment**
   ```bash
   # Recommended: Python 3.9+
   python --version
   
   # Create virtual environment
   python -m venv agentcore-env
   source agentcore-env/bin/activate  # On Windows: agentcore-env\Scripts\activate
   ```

### Required AWS Permissions

Ensure your AWS credentials have the following permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:GetAgent",
        "bedrock:GetAgentAlias",
        "bedrock:GetAgentActionGroup",
        "bedrock:GetAgentKnowledgeBase",
        "bedrock:ListAgents",
        "bedrock:ListAgentAliases",
        "bedrock:ListAgentActionGroups",
        "bedrock:ListAgentKnowledgeBases"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "lambda:GetFunction",
        "lambda:GetFunctionConfiguration",
        "lambda:InvokeFunction"
      ],
      "Resource": "arn:aws:lambda:*:*:function:*"
    }
  ]
}
```

### Pre-Conversion Checklist

- [ ] Identify the Bedrock Agent ID and Alias ID
- [ ] Document all Action Groups and their Lambda functions
- [ ] List all connected Knowledge Bases
- [ ] Note any custom Guardrails configurations
- [ ] Review Memory settings (short-term and long-term)
- [ ] Identify any Multi-Agent collaborations

## Understanding the Conversion Process

### Architecture Overview

The conversion process transforms your Bedrock Agent into a Strands-based implementation that runs on AgentCore:

```
┌─────────────────────┐           ┌──────────────────────┐
│   Bedrock Agent     │           │  AgentCore + Strands │
├─────────────────────┤           ├──────────────────────┤
│ • Action Groups     │  ──────>  │ • Gateway Tools      │
│ • Knowledge Bases   │           │ • KB Retrieval Tools │
│ • Code Interpreter  │           │ • AC Code Interpreter│
│ • Memory           │           │ • AC Memory          │
│ • Guardrails       │           │ • Bedrock Guardrails │
│ • Orchestration    │           │ • ReAcT Pattern      │
└─────────────────────┘           └──────────────────────┘
```

### Conversion Workflow

```mermaid
flowchart TD
    A[Start: Existing Bedrock Agent] --> B[Run import-agent utility]
    B --> C[Fetch Agent Configuration]
    C --> D[Analyze Components]
    D --> E{Select Target Platform}
    E --> F[Strands Framework]
    F --> G[Map Features]
    G --> H[Generate Code]
    H --> I{Configure Primitives}
    I --> J[Memory Integration]
    I --> K[Code Interpreter Setup]
    I --> L[Observability Config]
    I --> M[Gateway Mapping]
    J --> N[Generate Output Files]
    K --> N
    L --> N
    M --> N
    N --> O{Deploy?}
    O -->|Yes| P[AgentCore Runtime]
    O -->|No| Q[Local Development]
    P --> R[Production Ready]
    Q --> R
```

## Feature Mapping

### Complete Feature Compatibility Matrix

| Bedrock Agent Feature | Strands Implementation | AgentCore Primitive | Notes |
|----------------------|------------------------|-------------------|--------|
| **Action Groups** | Gateway Tools | AgentCore Gateway | Each action group becomes a gateway target |
| **Lambda Functions** | Proxy Lambda Executor | AgentCore Gateway | Maintains compatibility with existing Lambdas |
| **OpenAPI Specs** | Tool Schema Generation | AgentCore Gateway | Automatic Pydantic model generation |
| **Return of Control** | Human Input Tool | - | CLI-based user interaction |
| **Orchestration** | ReAcT Pattern | - | Template-based prompt construction |
| **Guardrails** | Bedrock Guardrails | - | Direct integration with Bedrock |
| **Knowledge Bases** | KB Retrieval Tools | - | AWS SDK-based retrieval |
| **Code Interpreter** | Sandbox Execution | AgentCore Code Interpreter | Secure code execution environment |
| **Short-term Memory** | Sliding Conversation Manager | - | In-memory session storage |
| **Long-term Memory** | Session Summarization | AgentCore Memory | Persistent cross-session memory |
| **Pre-processing** | Input Transformation | - | Applied before orchestration |
| **Post-processing** | Output Transformation | - | Applied after orchestration |
| **User Input** | Human Input Tool | - | Interactive CLI prompts |
| **Traces** | OTEL Logging | AgentCore Observability | CloudWatch integration |
| **Multi-Agent** | Agents-as-Tools | - | Recursive translation and orchestration |
| **Session Management** | Thread-based Sessions | - | Maintains conversation context |
| **Model Configuration** | Bedrock Model Settings | - | Preserves inference parameters |

### Detailed Feature Transformations

#### Action Groups → Gateway Tools

```python
# Bedrock Agent Action Group
action_group = {
    "name": "CustomerServiceActions",
    "lambda_arn": "arn:aws:lambda:us-east-1:123456:function:customer-service",
    "api_schema": "openapi.yaml"
}

# Converts to Strands Gateway Tool
gateway_tool = {
    "gateway_id": "customer-service-gateway",
    "target": "CustomerServiceActions",
    "tools": [
        {"name": "get_customer", "schema": {...}},
        {"name": "update_order", "schema": {...}}
    ],
    "executor": "proxy_lambda"
}
```

#### Knowledge Bases → Retrieval Tools

```python
# Bedrock Knowledge Base
knowledge_base = {
    "kb_id": "KB123456",
    "name": "Product Documentation"
}

# Converts to Strands Retrieval Tool
retrieval_tool = Tool(
    name="retrieve_product_docs",
    description="Search product documentation",
    func=lambda query: kb_client.retrieve(
        knowledgeBaseId="KB123456",
        retrievalQuery={"text": query}
    )
)
```

## Step-by-Step Conversion Guide

### Step 1: Identify Your Bedrock Agent

First, locate your Bedrock Agent details:

```bash
# List all agents in your region
aws bedrock-agent list-agents --region us-east-1

# Get specific agent details
aws bedrock-agent get-agent \
  --agent-id YOUR_AGENT_ID \
  --region us-east-1

# List agent aliases
aws bedrock-agent list-agent-aliases \
  --agent-id YOUR_AGENT_ID \
  --region us-east-1
```

### Step 2: Run the Import Utility (Interactive Mode)

For first-time users, interactive mode provides guided conversion:

```bash
agentcore import-agent
```

You'll be prompted for:

1. **AWS Region Selection**
   ```
   ? Select AWS Region: 
     > us-east-1
       us-west-2
       eu-west-1
   ```

2. **Agent Selection**
   ```
   ? Select Bedrock Agent:
     > CustomerServiceBot (ID: ABCD1234)
       SalesAssistant (ID: EFGH5678)
       TechnicalSupport (ID: IJKL9012)
   ```

3. **Alias Selection**
   ```
   ? Select Agent Alias:
     > TSTALIASID (Test Environment)
       PRODALIASID (Production)
       DEVALIASID (Development)
   ```

4. **Target Platform**
   ```
   ? Choose target platform:
     > strands (1.0.x) - AWS-native framework
       langchain (0.3.x) + langgraph (0.5.x)
   ```

5. **AgentCore Primitives Configuration**
   ```
   ? Enable AgentCore Memory? (Y/n): Y
   ? Enable AgentCore Code Interpreter? (Y/n): Y
   ? Enable AgentCore Observability? (Y/n): Y
   ? Enable AgentCore Gateway? (Y/n): Y
   ```

6. **Deployment Options**
   ```
   ? Deploy to AgentCore Runtime? (y/N): Y
   ? How would you like to run the agent?
     > Run on AgentCore Runtime
       Install dependencies and run locally
       Don't run now
   ```

### Step 3: Run the Import Utility (Command Line Mode)

For automation or CI/CD pipelines:

```bash
# Basic conversion
agentcore import-agent \
  --region us-east-1 \
  --agent-id ABCD1234 \
  --agent-alias-id TSTALIASID \
  --target-platform strands \
  --output-dir ./converted-agent

# Full configuration with all options
agentcore import-agent \
  --region us-east-1 \
  --agent-id ABCD1234 \
  --agent-alias-id PRODALIASID \
  --target-platform strands \
  --output-dir ./production-agent \
  --deploy-runtime \
  --run-option runtime \
  --verbose

# Minimal setup without primitives
agentcore import-agent \
  --region us-east-1 \
  --agent-id ABCD1234 \
  --agent-alias-id TSTALIASID \
  --target-platform strands \
  --disable-memory \
  --disable-code-interpreter \
  --disable-observability \
  --disable-gateway \
  --run-option none
```

### Step 4: Review Generated Files

The utility creates the following structure:

```
./converted-agent/
├── strands_agent.py           # Main agent implementation
├── requirements.txt           # Python dependencies
├── .agentcore-config.yaml    # Deployment configuration
├── README.md                  # Generated documentation
├── tools/                     # Tool implementations
│   ├── __init__.py
│   ├── action_groups.py      # Action group tools
│   ├── knowledge_bases.py    # KB retrieval tools
│   └── code_interpreter.py   # Code execution tools
├── prompts/                   # Agent prompts
│   ├── orchestration.txt     # Main orchestration prompt
│   ├── preprocessing.txt     # Pre-processing prompt
│   └── postprocessing.txt    # Post-processing prompt
└── config/                    # Configuration files
    ├── memory_config.json    # Memory settings
    ├── gateway_config.json   # Gateway configuration
    └── model_config.json     # Model parameters
```

### Step 5: Customize the Generated Code

Review and modify the generated agent:

```python
# strands_agent.py - Key sections to review

# 1. Agent Configuration
AGENT_CONFIG = {
    "model_id": "anthropic.claude-3-sonnet",  # Update model if needed
    "temperature": 0.7,
    "max_tokens": 4096,
    "guardrail_id": "your-guardrail-id"  # Verify guardrail settings
}

# 2. Tool Registration
def register_tools():
    tools = []
    
    # Action Group Tools (via Gateway)
    if ENABLE_GATEWAY:
        tools.extend(load_gateway_tools())
    else:
        tools.extend(load_lambda_tools())
    
    # Knowledge Base Tools
    for kb in KNOWLEDGE_BASES:
        tools.append(create_kb_tool(kb))
    
    # Code Interpreter
    if ENABLE_CODE_INTERPRETER:
        tools.append(create_code_tool())
    
    return tools

# 3. Memory Configuration
def setup_memory():
    if ENABLE_MEMORY:
        return AgentCoreMemory(
            strategy="SessionSummarizer",
            namespace="/summaries/{actor_id}/{session_id}",
            max_sessions=10,
            max_days=30
        )
    else:
        return LocalMemoryManager()

# 4. Orchestration Loop
def orchestrate(query, context):
    # Pre-processing
    if ENABLE_PREPROCESSING:
        query = preprocess(query)
    
    # Main orchestration with ReAcT
    agent = create_strands_agent(
        tools=register_tools(),
        memory=setup_memory(),
        prompt=load_orchestration_prompt()
    )
    
    response = agent.invoke(query, context)
    
    # Post-processing
    if ENABLE_POSTPROCESSING:
        response = postprocess(response)
    
    return response
```

## Configuration Deep Dive

### Command Line Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--region` | String | AWS default | AWS region for Bedrock Agent |
| `--agent-id` | String | Required | Bedrock Agent ID |
| `--agent-alias-id` | String | Required | Agent Alias ID |
| `--target-platform` | String | Required | `strands` or `langchain` |
| `--output-dir` | String | `./output/` | Output directory path |
| `--deploy-runtime` | Boolean | False | Deploy to AgentCore Runtime |
| `--run-option` | String | Interactive | `locally`, `runtime`, `none` |
| `--disable-memory` | Boolean | False | Disable Memory primitive |
| `--disable-code-interpreter` | Boolean | False | Disable Code Interpreter |
| `--disable-observability` | Boolean | False | Disable Observability |
| `--disable-gateway` | Boolean | False | Use direct Lambda calls |
| `--verbose` | Boolean | False | Enable verbose logging |

### AgentCore Primitives Configuration

#### Memory Configuration

```yaml
# .agentcore-config.yaml
memory:
  enabled: true
  strategy: SessionSummarizer
  config:
    max_sessions: 10
    max_days: 30
    summarization_model: anthropic.claude-3-haiku
    namespace_pattern: "/summaries/{actor_id}/{session_id}"
```

#### Code Interpreter Configuration

```yaml
code_interpreter:
  enabled: true
  sandbox_type: agentcore
  timeout_seconds: 300
  max_file_size_mb: 10
  allowed_operations:
    - execute_code
    - write_file
    - read_file
    - list_files
```

#### Observability Configuration

```yaml
observability:
  enabled: true
  provider: agentcore
  log_level: INFO
  traces:
    sample_rate: 1.0
    export_to: cloudwatch
  metrics:
    enabled: true
    namespace: AgentCore/Agents
```

#### Gateway Configuration

```yaml
gateway:
  enabled: true
  gateway_id: auto-generated
  proxy_lambda:
    enabled: true
    timeout: 30
  targets:
    - name: ActionGroup1
      lambda_arn: arn:aws:lambda:region:account:function:name
      schema_type: openapi
    - name: ActionGroup2
      lambda_arn: arn:aws:lambda:region:account:function:name2
      schema_type: function
```

## Migration Patterns

### Pattern 1: Simple Agent with Action Groups

For agents with only Action Groups (no KB, no Code Interpreter):

```bash
agentcore import-agent \
  --agent-id YOUR_AGENT_ID \
  --agent-alias-id YOUR_ALIAS \
  --target-platform strands \
  --disable-code-interpreter \
  --output-dir ./simple-agent
```

**Key Considerations:**
- Focus on Gateway configuration
- Verify Lambda function compatibility
- Test tool invocations thoroughly

### Pattern 2: Knowledge-Intensive Agent

For agents heavily relying on Knowledge Bases:

```bash
agentcore import-agent \
  --agent-id YOUR_AGENT_ID \
  --agent-alias-id YOUR_ALIAS \
  --target-platform strands \
  --output-dir ./knowledge-agent \
  --verbose
```

**Post-conversion steps:**
1. Review KB retrieval tool configurations
2. Optimize retrieval parameters
3. Consider adding result re-ranking

### Pattern 3: Code-Heavy Agent

For agents that use Code Interpreter extensively:

```bash
agentcore import-agent \
  --agent-id YOUR_AGENT_ID \
  --agent-alias-id YOUR_ALIAS \
  --target-platform strands \
  --output-dir ./code-agent
```

**Enhancements to consider:**
```python
# Customize code interpreter settings
CODE_INTERPRETER_CONFIG = {
    "sandbox_type": "agentcore",
    "languages": ["python", "javascript"],
    "libraries": ["pandas", "numpy", "matplotlib"],
    "persistent_storage": True,
    "max_execution_time": 300
}
```

### Pattern 4: Multi-Agent System

For parent agents with collaborators:

```bash
# Convert parent agent first
agentcore import-agent \
  --agent-id PARENT_AGENT_ID \
  --agent-alias-id PARENT_ALIAS \
  --target-platform strands \
  --output-dir ./multi-agent-system

# The utility automatically handles child agents
```

**Multi-agent configuration:**
```python
MULTI_AGENT_CONFIG = {
    "collaboration_mode": "supervisor",  # or "routing"
    "share_conversation": True,
    "max_depth": 5,
    "routing_classifier": {
        "enabled": True,
        "prompt": "routing_prompt.txt"
    }
}
```

## Testing Your Converted Agent

### Local Testing Strategy

#### 1. Environment Setup

```bash
# Navigate to output directory
cd ./converted-agent

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

#### 2. Unit Testing Tools

Create test file `test_agent.py`:

```python
import unittest
from strands_agent import orchestrate, register_tools

class TestConvertedAgent(unittest.TestCase):
    
    def test_tool_registration(self):
        """Test that all tools are registered correctly"""
        tools = register_tools()
        self.assertGreater(len(tools), 0)
        
        # Verify expected tools
        tool_names = [tool.name for tool in tools]
        self.assertIn("retrieve_knowledge", tool_names)
        
    def test_simple_query(self):
        """Test basic agent functionality"""
        response = orchestrate(
            query="What is the weather today?",
            context={"session_id": "test123"}
        )
        self.assertIsNotNone(response)
        
    def test_action_group_invocation(self):
        """Test action group tool execution"""
        response = orchestrate(
            query="Get customer details for ID 12345",
            context={"session_id": "test456"}
        )
        self.assertIn("customer", response.lower())
        
    def test_memory_persistence(self):
        """Test memory functionality"""
        session_id = "memory_test"
        
        # First interaction
        response1 = orchestrate(
            query="My name is John",
            context={"session_id": session_id}
        )
        
        # Second interaction
        response2 = orchestrate(
            query="What is my name?",
            context={"session_id": session_id}
        )
        
        self.assertIn("John", response2)

if __name__ == "__main__":
    unittest.main()
```

#### 3. Integration Testing

```python
# integration_test.py
import asyncio
from strands_agent import create_agent, AgentContext

async def test_full_conversation():
    """Test complete conversation flow"""
    agent = create_agent()
    context = AgentContext(
        session_id="integration_test",
        user_id="test_user"
    )
    
    # Test conversation flow
    queries = [
        "Hello, I need help with my order",
        "Order number is 12345",
        "Can you check the status?",
        "When will it be delivered?"
    ]
    
    for query in queries:
        response = await agent.ainvoke(query, context)
        print(f"Q: {query}")
        print(f"A: {response}\n")
        
        # Add assertions based on expected behavior
        assert response is not None
        assert len(response) > 0

if __name__ == "__main__":
    asyncio.run(test_full_conversation())
```

### Runtime Testing

#### 1. Deploy to AgentCore Runtime

```bash
# Deploy the agent
agentcore deploy --config .agentcore-config.yaml

# Wait for deployment to complete
agentcore status --wait
```

#### 2. Test via CLI

```bash
# Single invocation
agentcore invoke "Test query for my agent"

# Interactive session
agentcore chat --session-id test-session

# With specific parameters
agentcore invoke \
  --query "Process this request" \
  --session-id sess123 \
  --user-id user456 \
  --verbose
```

#### 3. Test via API

```python
import requests

# AgentCore Runtime API endpoint
endpoint = "https://your-runtime-endpoint.amazonaws.com/invoke"

# Test request
response = requests.post(
    endpoint,
    json={
        "query": "Test query",
        "session_id": "api_test",
        "parameters": {
            "temperature": 0.7,
            "max_tokens": 1000
        }
    },
    headers={
        "Authorization": "Bearer YOUR_TOKEN"
    }
)

print(response.json())
```

### Performance Testing

```python
# performance_test.py
import time
import concurrent.futures
from strands_agent import orchestrate

def measure_response_time(query):
    start = time.time()
    response = orchestrate(query, {"session_id": f"perf_{time.time()}"})
    end = time.time()
    return end - start, response

def performance_test():
    queries = [
        "Simple query",
        "Complex query requiring multiple tools",
        "Query with code execution",
        "Knowledge base retrieval query"
    ]
    
    # Sequential testing
    print("Sequential Performance:")
    for query in queries:
        duration, _ = measure_response_time(query)
        print(f"  {query}: {duration:.2f}s")
    
    # Concurrent testing
    print("\nConcurrent Performance:")
    with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
        futures = [executor.submit(measure_response_time, q) for q in queries]
        results = [f.result() for f in futures]
        
    for query, (duration, _) in zip(queries, results):
        print(f"  {query}: {duration:.2f}s")

if __name__ == "__main__":
    performance_test()
```

## Deployment Strategies

### Development Deployment

```bash
# Local development with hot reload
agentcore dev \
  --config .agentcore-config.yaml \
  --port 8080 \
  --reload
```

### Staging Deployment

```yaml
# staging-config.yaml
deployment:
  environment: staging
  runtime:
    replicas: 2
    memory: 2048
    timeout: 60
  monitoring:
    enabled: true
    alert_email: team@example.com
```

```bash
agentcore deploy \
  --config staging-config.yaml \
  --environment staging
```

### Production Deployment

```yaml
# production-config.yaml
deployment:
  environment: production
  runtime:
    replicas: 5
    memory: 4096
    timeout: 120
    auto_scaling:
      enabled: true
      min_replicas: 3
      max_replicas: 10
      target_cpu: 70
  monitoring:
    enabled: true
    log_level: WARNING
    alerts:
      - type: error_rate
        threshold: 0.01
      - type: latency_p99
        threshold: 5000
```

```bash
# Production deployment with validation
agentcore deploy \
  --config production-config.yaml \
  --environment production \
  --validate \
  --rollback-on-failure
```

### Blue-Green Deployment

```bash
# Deploy new version to green environment
agentcore deploy \
  --config production-config.yaml \
  --environment production-green \
  --version v2.0.0

# Test green environment
agentcore test --environment production-green

# Switch traffic to green
agentcore switch-traffic \
  --from production-blue \
  --to production-green \
  --percentage 100
```

## Troubleshooting

### Common Issues and Solutions

#### 1. Authentication Errors

**Error:** `Unable to locate credentials`

**Solution:**
```bash
# Verify AWS credentials
aws sts get-caller-identity

# Set credentials explicitly
export AWS_PROFILE=your-profile
# or
aws configure
```

#### 2. Agent Not Found

**Error:** `Agent with ID XXXX not found`

**Solution:**
```bash
# List available agents
aws bedrock-agent list-agents --region your-region

# Verify agent exists
aws bedrock-agent get-agent \
  --agent-id YOUR_AGENT_ID \
  --region your-region
```

#### 3. Lambda Invocation Failures

**Error:** `Lambda function invocation failed`

**Solution:**
```python
# Add error handling in generated code
def invoke_lambda_with_retry(function_name, payload, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = lambda_client.invoke(
                FunctionName=function_name,
                Payload=json.dumps(payload)
            )
            return json.loads(response['Payload'].read())
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # Exponential backoff
```

#### 4. Memory Issues

**Error:** `Memory primitive initialization failed`

**Solution:**
```bash
# Check memory configuration
cat .agentcore-config.yaml | grep -A 10 memory

# Test memory store connectivity
agentcore test-primitive --type memory
```

#### 5. Knowledge Base Retrieval Errors

**Error:** `Failed to retrieve from knowledge base`

**Solution:**
```python
# Verify KB configuration
kb_config = {
    "knowledge_base_id": "YOUR_KB_ID",
    "retrieval_configuration": {
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "overrideSearchType": "HYBRID"
        }
    }
}

# Test retrieval
response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId=kb_config["knowledge_base_id"],
    retrievalQuery={"text": "test query"},
    retrievalConfiguration=kb_config["retrieval_configuration"]
)
```

### Debug Mode

Enable comprehensive debugging:

```bash
# Set environment variables
export AGENTCORE_DEBUG=true
export AGENTCORE_LOG_LEVEL=DEBUG

# Run with verbose output
agentcore import-agent \
  --agent-id YOUR_AGENT_ID \
  --agent-alias-id YOUR_ALIAS \
  --target-platform strands \
  --verbose \
  --output-dir ./debug-output

# Check debug logs
tail -f ./debug-output/debug.log
```

### Validation Checklist

Before deploying to production, validate:

- [ ] All tools are registered and functional
- [ ] Memory persistence works across sessions
- [ ] Code interpreter executes safely
- [ ] Knowledge base retrieval returns relevant results
- [ ] Guardrails are properly configured
- [ ] Error handling is comprehensive
- [ ] Performance meets requirements
- [ ] Monitoring and alerting are configured
- [ ] Security best practices are followed
- [ ] Documentation is complete

## Best Practices

### 1. Code Organization

```
converted-agent/
├── src/
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── orchestrator.py
│   │   └── config.py
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── action_groups/
│   │   ├── knowledge_bases/
│   │   └── code_interpreter/
│   ├── memory/
│   │   ├── __init__.py
│   │   └── manager.py
│   └── utils/
│       ├── __init__.py
│       └── helpers.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── config/
├── prompts/
└── requirements.txt
```

### 2. Configuration Management

```python
# config.py
import os
from typing import Dict, Any

class AgentConfig:
    """Centralized configuration management"""
    
    def __init__(self):
        self.env = os.getenv("ENVIRONMENT", "development")
        self.config = self._load_config()
    
    def _load_config(self) -> Dict[str, Any]:
        """Load environment-specific configuration"""
        base_config = {
            "model_id": "anthropic.claude-3-sonnet",
            "temperature": 0.7,
            "max_tokens": 4096
        }
        
        env_configs = {
            "development": {
                "debug": True,
                "log_level": "DEBUG"
            },
            "production": {
                "debug": False,
                "log_level": "WARNING"
            }
        }
        
        return {**base_config, **env_configs.get(self.env, {})}
```

### 3. Error Handling

```python
# error_handler.py
from functools import wraps
import logging

logger = logging.getLogger(__name__)

def handle_agent_errors(func):
    """Decorator for comprehensive error handling"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except ValueError as e:
            logger.error(f"Validation error: {e}")
            return {"error": "Invalid input", "details": str(e)}
        except TimeoutError as e:
            logger.error(f"Timeout error: {e}")
            return {"error": "Operation timed out", "retry": True}
        except Exception as e:
            logger.exception(f"Unexpected error: {e}")
            return {"error": "Internal error", "support": "contact-support"}
    return wrapper
```

### 4. Monitoring and Observability

```python
# monitoring.py
import time
from contextlib import contextmanager
from dataclasses import dataclass
from typing import Optional

@dataclass
class Metrics:
    """Agent performance metrics"""
    request_count: int = 0
    error_count: int = 0
    total_latency: float = 0.0
    
    @property
    def average_latency(self) -> float:
        if self.request_count == 0:
            return 0.0
        return self.total_latency / self.request_count
    
    @property
    def error_rate(self) -> float:
        if self.request_count == 0:
            return 0.0
        return self.error_count / self.request_count

@contextmanager
def track_performance(metrics: Metrics, operation: str):
    """Context manager for tracking operation performance"""
    start_time = time.time()
    try:
        yield
        metrics.request_count += 1
    except Exception as e:
        metrics.error_count += 1
        raise
    finally:
        duration = time.time() - start_time
        metrics.total_latency += duration
        logger.info(f"{operation} completed in {duration:.2f}s")
```

### 5. Security Best Practices

```python
# security.py
import os
import hashlib
from typing import Dict, Any

class SecurityManager:
    """Manage security aspects of the agent"""
    
    @staticmethod
    def sanitize_input(user_input: str) -> str:
        """Remove potentially harmful content"""
        # Remove script tags
        sanitized = re.sub(r'<script[^>]*>.*?</script>', '', user_input, flags=re.DOTALL)
        # Remove SQL keywords
        sql_keywords = ['DROP', 'DELETE', 'INSERT', 'UPDATE', 'EXEC']
        for keyword in sql_keywords:
            sanitized = re.sub(rf'\b{keyword}\b', '', sanitized, flags=re.IGNORECASE)
        return sanitized.strip()
    
    @staticmethod
    def validate_api_key(api_key: str) -> bool:
        """Validate API key format and authenticity"""
        if not api_key or len(api_key) < 32:
            return False
        # Add your validation logic
        return True
    
    @staticmethod
    def encrypt_sensitive_data(data: Dict[str, Any]) -> Dict[str, Any]:
        """Encrypt sensitive fields in data"""
        sensitive_fields = ['ssn', 'credit_card', 'password']
        encrypted_data = data.copy()
        
        for field in sensitive_fields:
            if field in encrypted_data:
                encrypted_data[field] = hashlib.sha256(
                    str(encrypted_data[field]).encode()
                ).hexdigest()
        
        return encrypted_data
```

## Example Scenarios

### Scenario 1: Customer Service Bot Migration

**Original Bedrock Agent:**
- Name: CustomerServiceBot
- Action Groups: OrderManagement, CustomerInfo, TicketSystem
- Knowledge Base: Product FAQ, Policies
- Memory: Enabled (short and long-term)

**Conversion Process:**

```bash
# Step 1: Run conversion
agentcore import-agent \
  --agent-id CUSTOMER_SERVICE_BOT_ID \
  --agent-alias-id PROD_ALIAS \
  --target-platform strands \
  --output-dir ./customer-service-bot \
  --deploy-runtime

# Step 2: Customize the agent
cd ./customer-service-bot
```

**Customization Example:**

```python
# Enhance with custom business logic
class CustomerServiceAgent(StrandsAgent):
    def __init__(self):
        super().__init__()
        self.priority_queue = []
        self.escalation_threshold = 3
    
    def process_query(self, query, context):
        # Check for priority keywords
        if self._is_priority(query):
            self.priority_queue.append((query, context))
            return self._handle_priority(query, context)
        
        # Standard processing
        response = super().process_query(query, context)
        
        # Check if escalation needed
        if self._needs_escalation(context):
            self._escalate_to_human(context)
        
        return response
    
    def _is_priority(self, query):
        priority_keywords = ['urgent', 'emergency', 'critical', 'refund']
        return any(keyword in query.lower() for keyword in priority_keywords)
    
    def _needs_escalation(self, context):
        return context.get('failed_attempts', 0) >= self.escalation_threshold
```

### Scenario 2: Technical Documentation Assistant

**Original Bedrock Agent:**
- Name: TechDocsAssistant
- Knowledge Bases: Multiple technical documentation KBs
- Code Interpreter: Enabled
- Action Groups: None

**Conversion and Enhancement:**

```bash
# Convert with focus on knowledge retrieval
agentcore import-agent \
  --agent-id TECH_DOCS_ID \
  --agent-alias-id DOCS_ALIAS \
  --target-platform strands \
  --output-dir ./tech-docs-assistant
```

**Add specialized retrieval logic:**

```python
# Enhanced KB retrieval with re-ranking
class TechnicalDocsAgent(StrandsAgent):
    def __init__(self):
        super().__init__()
        self.reranker = self._initialize_reranker()
    
    def retrieve_documentation(self, query):
        # Multi-KB retrieval
        results = []
        for kb_id in self.knowledge_bases:
            kb_results = self._retrieve_from_kb(kb_id, query)
            results.extend(kb_results)
        
        # Re-rank results based on relevance
        ranked_results = self.reranker.rank(query, results)
        
        # Return top results with confidence scores
        return [
            {
                "content": result.content,
                "source": result.source,
                "confidence": result.score
            }
            for result in ranked_results[:5]
        ]
    
    def generate_code_example(self, documentation):
        """Use code interpreter to generate examples"""
        prompt = f"Based on this documentation, create a working example:\n{documentation}"
        
        return self.code_interpreter.execute(
            prompt,
            language="python",
            timeout=30
        )
```

### Scenario 3: Multi-Agent Financial Advisory System

**Original Bedrock Setup:**
- Parent Agent: FinancialAdvisor
- Child Agents: TaxExpert, InvestmentAnalyst, BudgetPlanner
- Collaboration Mode: Supervisor

**Conversion Approach:**

```bash
# Convert the entire multi-agent system
agentcore import-agent \
  --agent-id FINANCIAL_ADVISOR_ID \
  --agent-alias-id MULTI_AGENT_ALIAS \
  --target-platform strands \
  --output-dir ./financial-advisory-system
```

**Multi-agent orchestration:**

```python
# Multi-agent coordinator
class FinancialAdvisorySystem:
    def __init__(self):
        self.parent_agent = FinancialAdvisorAgent()
        self.child_agents = {
            "tax": TaxExpertAgent(),
            "investment": InvestmentAnalystAgent(),
            "budget": BudgetPlannerAgent()
        }
    
    def process_request(self, query, context):
        # Parent agent analyzes query
        analysis = self.parent_agent.analyze_query(query)
        
        # Route to appropriate child agent(s)
        if analysis["requires_multi_expert"]:
            responses = {}
            for expert in analysis["required_experts"]:
                agent = self.child_agents[expert]
                responses[expert] = agent.process(
                    query,
                    shared_context=analysis["context"]
                )
            
            # Parent synthesizes responses
            return self.parent_agent.synthesize(responses)
        else:
            # Single expert needed
            expert = analysis["primary_expert"]
            return self.child_agents[expert].process(query, context)
```

## Conclusion

This comprehensive guide provides everything needed to successfully convert Bedrock Agents to AgentCore using the Strands framework. Key takeaways:

1. **Automated Process**: The import-agent utility handles most conversion complexity
2. **Feature Parity**: All Bedrock Agent features are supported in the conversion
3. **Enhanced Capabilities**: AgentCore primitives add production-ready features
4. **Customization**: Generated code can be modified for specific needs
5. **Production Ready**: Built-in deployment and monitoring capabilities

### Next Steps

1. Start with a test agent to familiarize yourself with the process
2. Review the generated code thoroughly before production deployment
3. Implement comprehensive testing for your specific use cases
4. Monitor performance and iterate on optimizations
5. Leverage AgentCore primitives to enhance agent capabilities

### Additional Resources

- [AgentCore Documentation](https://docs.agentcore.aws)
- [Strands Framework Guide](https://strands.aws)
- [Bedrock Agents Migration FAQ](https://aws.amazon.com/bedrock/agents/migration)
- [AgentCore Community Forum](https://community.agentcore.aws)

### Support

For issues or questions:
- GitHub Issues: [agentcore/issues](https://github.com/aws/agentcore/issues)
- AWS Support: Create a support case
- Community Slack: [agentcore.slack.com](https://agentcore.slack.com)