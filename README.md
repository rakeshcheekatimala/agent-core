# agent-core

bedrock-agentcore provides the runtime server. aws-opentelemetry-distro is needed because AgentCore starts your code with opentelemetry-instrument — without it the runtime won't start at all, and you also get traces and logs in CloudWatch for free. [project].dependencies is the only place the CLI reads dependencies from; a requirements.txt or uv.lock is ignored on a direct code deplo