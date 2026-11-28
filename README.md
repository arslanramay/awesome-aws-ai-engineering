# Awesome AWS AI Engineering

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)

Open-source repositories for building, deploying and running AI agents and LLM apps on AWS: Amazon Bedrock, Bedrock AgentCore, Strands Agents, SageMaker, AWS MCP servers, CDK, Terraform and serverless.

AWS has a lot of official samples, and they're spread over several GitHub organisations. This list pulls the useful ones into one place and says when each is the right pick. Every entry is a public repository. Licences come from GitHub, and "see repository" means GitHub couldn't classify the licence file, so read it before you adopt the project. Also check each repo's last update before you depend on it; AWS sample repos change names and get replaced often.

## Contents

- [Which AWS tool do I need?](#which-aws-tool-do-i-need)
- [AI agents on AWS: AgentCore and Strands](#ai-agents-on-aws-agentcore-and-strands)
- [Bedrock and model access](#bedrock-and-model-access)
- [SageMaker and ML infrastructure](#sagemaker-and-ml-infrastructure)
- [Infrastructure as code](#infrastructure-as-code)
- [Serverless and backend runtime](#serverless-and-backend-runtime)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Related lists](#related-lists)
- [Related repositories](#related-repositories)

## Which AWS tool do I need?

| You want to | Look at |
|---|---|
| Run an agent in production on AWS | [AgentCore samples](https://github.com/awslabs/agentcore-samples), then the [AgentCore CLI](https://github.com/aws/agentcore-cli) to deploy it. |
| Write an agent in Python without writing the loop yourself | [Strands Agents](https://github.com/strands-agents/harness-sdk) and its [samples](https://github.com/strands-agents/samples). |
| Let an agent call AWS services | [AWS MCP servers](https://github.com/awslabs/mcp). |
| Call a foundation model from your own backend | [boto3](https://github.com/boto/boto3) or the [JavaScript SDK v3](https://github.com/aws/aws-sdk-js-v3), plus the [Bedrock samples](https://github.com/aws-samples/amazon-bedrock-samples). |
| Train or host your own model | [SageMaker Python SDK](https://github.com/aws/sagemaker-python-sdk) and the [SageMaker examples](https://github.com/aws/amazon-sagemaker-examples). |
| Describe all of it as code | [AWS CDK](https://github.com/aws/aws-cdk) or [Terraform and OpenTofu](#infrastructure-as-code). |

## AI agents on AWS: AgentCore and Strands

- [AgentCore samples](https://github.com/awslabs/agentcore-samples) — The official examples for Amazon Bedrock AgentCore, AWS's managed runtime for agents. Start here for hosting, memory, gateway and identity patterns. Apache-2.0.
- [AgentCore Python SDK](https://github.com/aws/bedrock-agentcore-sdk-python) — Wraps an agent written with any framework so it can run on AgentCore. Apache-2.0.
- [AgentCore CLI](https://github.com/aws/agentcore-cli) — The terminal tool for creating and deploying AgentCore agents. It replaces the older starter toolkit, which is marked deprecated. Apache-2.0.
- [Strands Agents](https://github.com/strands-agents/harness-sdk) — An open-source SDK for building production agents, from AWS. It isn't tied to one model provider. Apache-2.0.
- [Strands samples](https://github.com/strands-agents/samples) — Worked agent examples for the SDK above. Apache-2.0.
- [Agent Squad](https://github.com/2FastLabs/agent-squad) — Routes a conversation between several specialised agents. Apache-2.0.
- [Bedrock Agents samples](https://github.com/awslabs/amazon-bedrock-agent-samples) — Notebooks and scripts for the managed Bedrock Agents service. Check the last update before relying on it. Apache-2.0.
- [AWS MCP servers](https://github.com/awslabs/mcp) — A collection of MCP servers that give an agent access to AWS documentation and services. Apache-2.0.

## Bedrock and model access

- [Amazon Bedrock samples](https://github.com/aws-samples/amazon-bedrock-samples) — Example notebooks for the Bedrock APIs: inference, knowledge bases, guardrails and more. MIT-0.
- [Amazon Bedrock workshop](https://github.com/aws-samples/amazon-bedrock-workshop) — A guided workshop if you'd rather learn in order than browse samples. MIT-0.
- [Bedrock Chat](https://github.com/aws-samples/bedrock-chat) — A deployable chatbot on Bedrock. Good for seeing how a full AWS-native chat app fits together. MIT-0.
- [boto3](https://github.com/boto/boto3) — The AWS SDK for Python. It's what your FastAPI service uses to call Bedrock. Apache-2.0.
- [AWS SDK for JavaScript v3](https://github.com/aws/aws-sdk-js-v3) — The same job in Node.js and TypeScript, with modular packages. Apache-2.0.
- [LangChain AWS](https://github.com/langchain-ai/langchain-aws) — Bedrock and SageMaker integrations for LangChain and LangGraph. MIT.
- [LiteLLM](https://github.com/BerriAI/litellm) — One OpenAI-style API in front of Bedrock and many other providers, with an optional gateway. Licence: see repository.

## SageMaker and ML infrastructure

- [SageMaker Python SDK](https://github.com/aws/sagemaker-python-sdk) — Train and deploy your own models on SageMaker from Python. Apache-2.0.
- [SageMaker examples](https://github.com/aws/amazon-sagemaker-examples) — Notebooks for building, training and deploying models. Apache-2.0.
- [AWS SDK for pandas](https://github.com/aws/aws-sdk-pandas) — Reads and writes data between pandas and Athena, Glue, Redshift and S3. Useful for the data side of an ML pipeline. Apache-2.0.
- [AWS Neuron SDK](https://github.com/aws-neuron/aws-neuron-sdk) — Software for running models on AWS's own Inferentia and Trainium chips. Licence: see repository.

## Infrastructure as code

- [AWS CDK](https://github.com/aws/aws-cdk) — Define AWS infrastructure in TypeScript or Python instead of YAML. Apache-2.0.
- [Generative AI CDK constructs](https://github.com/awslabs/generative-ai-cdk-constructs) — Ready-made CDK building blocks for common generative AI setups. Apache-2.0.
- [AWS Solutions Constructs](https://github.com/awslabs/aws-solutions-constructs) — Vetted multi-service CDK patterns, such as queue to Lambda to table. Apache-2.0.
- [Terraform](https://github.com/hashicorp/terraform) — The most widely used infrastructure tool, if your team already writes HCL. HashiCorp moved it to a source-available licence, so check the terms. Licence: see repository.
- [OpenTofu](https://github.com/opentofu/opentofu) — The open-source fork of Terraform, if you want an open licence. MPL-2.0.
- [EKS Blueprints for Terraform](https://github.com/aws-ia/terraform-aws-eks-blueprints) — Opinionated EKS clusters, handy when you serve models on Kubernetes. Apache-2.0.
- [terraform-aws-lambda](https://github.com/terraform-aws-modules/terraform-aws-lambda) — A well-used Terraform module for packaging and deploying Lambda functions. Apache-2.0.

## Serverless and backend runtime

- [Powertools for AWS Lambda (Python)](https://github.com/aws-powertools/powertools-lambda-python) — Logging, tracing, metrics and idempotency helpers for Lambda. MIT-0.
- [Powertools for AWS Lambda (TypeScript)](https://github.com/aws-powertools/powertools-lambda-typescript) — The same toolkit for Node.js. MIT-0.
- [Lambda Web Adapter](https://github.com/aws/aws-lambda-web-adapter) — Run an ordinary web app, such as FastAPI or Express, on Lambda without rewriting it. Apache-2.0.
- [Serverless patterns](https://github.com/aws-samples/serverless-patterns) — A big collection of small, working serverless architectures to copy from. Licence: see repository.

## FAQ

### What is Amazon Bedrock AgentCore?

AWS's managed runtime for agents. The official [AgentCore samples](https://github.com/awslabs/agentcore-samples) cover hosting, memory, gateway and identity patterns, and the [AgentCore CLI](https://github.com/aws/agentcore-cli) creates and deploys agents.

### Do I need Strands Agents or AgentCore, or both?

[Strands Agents](https://github.com/strands-agents/harness-sdk) is an open-source SDK for writing the agent, and it isn't tied to one model provider. AgentCore is where an agent runs; the [AgentCore Python SDK](https://github.com/aws/bedrock-agentcore-sdk-python) wraps an agent written with any framework so it can run there. Many projects use both.

### How do I let an AI agent call AWS services?

Through the [AWS MCP servers](https://github.com/awslabs/mcp), a collection of MCP servers that give an agent access to AWS documentation and services.

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it's short. One project per pull request, a public repository, and one honest sentence about when to pick it.

## Related lists

- [Awesome](https://github.com/sindresorhus/awesome) — the index of awesome lists this one follows.

## Related repositories

- [AI Engineering Toolkit](https://github.com/arslanramay/ai-engineering-toolkit) — the wider list of tools for agents, MCP, RAG, local models and evaluation.
- [Awesome GCP AI Engineering](https://github.com/arslanramay/awesome-gcp-ai-engineering) — the same kind of list for Google Cloud: ADK, A2A, Gemini, Vertex AI and Cloud Run.
- [Awesome TypeScript AI Agents](https://github.com/arslanramay/awesome-typescript-ai-agents) — the same kind of list for agents built in TypeScript and Node.js.
- [Claude Code Engineering Playbook](https://github.com/arslanramay/claude-code-engineering-playbook) — global CLAUDE.md rules, hooks and skills for Claude Code, each with the reason behind it.
- [Production AI Backend](https://github.com/arslanramay/production-ai-backend) — a tested FastAPI reference service for putting an LLM behind an API: API keys, rate limits, idempotency, retries, streaming and evals.
- [AI Agent Frameworks Compared](https://github.com/arslanramay/ai-agent-frameworks-compared) — one research-assistant agent built eight ways, with measured results and a decision guide.
- [RAG Pipeline Cookbook](https://github.com/arslanramay/rag-pipeline-cookbook) — a RAG pipeline built from scratch in plain Python, from chunking to retrieval evals.
- [MCP Server Cookbook](https://github.com/arslanramay/mcp-server-cookbook) — runnable lessons for building, securing, testing and deploying MCP servers in Python and TypeScript.
- [LLM Evals and Guardrails Guide](https://github.com/arslanramay/llm-evals-and-guardrails-guide) — tested Python code for evals on LLM apps, RAG and agents, and guardrails against prompt injection.
