# How to provide LLM access during workshops

Historically computational infrastructure for workshops has largely focused on facilitating access to hardware resources such as CPUs, RAM, GPUs, and storage. However, the rapid uptake of LLMs is adding a new dimension to workshop planning: access to LLMs! LLM access is generally independent of computational infrastructure choice. You can use LLMs in JupyterLab, Codespaces, or on premise servers.

This document outlines best practices for providing LLM access during workshops, ensuring that participants can effectively utilize these models in their learning and projects.


## Option 1. BYO (Bring Your Own)

Access to "frontier" LLMs are probably as cheap as they are ever going to be. A Claude pro subscription is $20/month, which is a reasonable cost for many participants. If your workshop is focused on LLMs, you can ask participants to bring their own accounts.

One clear disadvantage of this approach is that it can create a barrier to entry for participants who may not be able to afford a subscription. Another disadvantage is that some groups may want to *compare* different LLMs, and this approach does not facilitate that.

## Option 2. Provide access to a Cloud-based LLM service

[AWS Bedrock](https://docs.aws.amazon.com/bedrock/) and [Azure Foundry](https://ai.azure.com/home) are two examples of cloud-based LLM services that can be used to provide access to LLMs during workshops. These services allow you to create accounts for participants and manage access to the models.

If you have *owner* permissions to an AWS or Azure account it is very easy to create an API key that can be used to access a huge number of LLMs via API. However, it requires a lot of configuration to impose usage monitoring and limits and there is no straightforward way to track per-user usage.


## Option 3. Provide access via a proxy server

*This is our preferred approach currently!*

A proxy server sits between participants and an LLM service such as AWS Bedrock (*or your own hosted LLM*). The proxy server can manage access to the LLM service, enforce usage limits, and provide a single point of contact for participants. This approach allows you to provide access to multiple LLMs without requiring participants to create their own accounts and use personal credit cards!

A proxy server takes some effort to set up, but the University of Washington Scientific Software Engineering Center (SSEC) has a great open source setup [LLMoxie](https://github.com/uw-ssec/llmoxie) that uses [LiteLLM](https://www.litellm.ai).

### Proxy server setup

If you have admin access to a LiteLLM server the typical steps are as follows which you can do in the WebUI or via the LiteLLM API with a "proxy admin" token:

1. **Create "credential provider"** with a long-lived API key for the LLM service you want to provide access to (e.g. AWS Bedrock). This will be used by the proxy server to authenticate requests to the LLM service.
2. **Create a "team" for a given workshop** (you can specify total budgets here and restrict which models via the credential provider are accessible to the team).
    * Note that when adding models to the team you can give them custom names. For example, for our workshops we have `cloudbank-claude-haiku-4-5` instead of `anthropic.claude-haiku-4.5` to make it clear that this is a model that is being provided by the workshop organizers and not directly by Anthropic.
3. **Add one "virtual key" per participant** to the team (you can specifiy individual budgets and key expiry dates here if desired).
4. Share the LiteLLM server URL and a unique virtual key with each participant. The virtual key will be used to authenticate requests to the proxy server, which will then forward the requests to the LLM service using the long-lived API key.

#### Sharing Per-user API Keys

Typically workshops use a messaging platform such as Slack, Discord, or Zulip for group communication. One strategy is simply to share participant keys in a direct message to each participant. More sophisticated automated approaches are possible, for example UW SSEC has an 'sandbox' service that automatically provisions GitHub Codespaces with a unique virtual key for each participant at startup: https://github.com/uw-ssec/llmoxie-rse-sandbox.

### Proxy server usage

#### OpenAI Code

AWS Bedrock provides access to a variety of LLMs using an OpenAI-compatible API. Therefore, you use client software libraries that support the OpenAI API to access these models. You can set two environment variables that correspond to your proxy server URL and the virtual key you created for the participant:

```bash
export LITELLM_BASE_URL=https://<your-proxy-server-url>
export LITELLM_AUTH_TOKEN=sk-aaaaabbbbbcccccddddd
```

Then you can use the [openai Python library](https://github.com/openai/openai-python)to access LLMs via a proxy server:

```python
import openai
import os

client = openai.OpenAI(
    api_key=os.environ.get("LITELLM_AUTH_TOKEN"),
    base_url=os.environ.get("LITELLM_BASE_URL")
)

models = client.models.list()
for model in models.data:
    print(model.id)
```

Working programmatically with the OpenAI API is a great way to run batch inference or compare results for a given prompt across multiple models. For example:

```python
# Example with text only
response = client.chat.completions.create(
    model='cloudbank-claude-haiku-4-5',
    messages=[
        {
            "role": "user",
            "content": "write me a haiku about my spunky grey cat PJ"
        }
    ]
)

print(response.choices[0].message.content)
```



#### Claude Code

AWS Bedrock provides access to some proprietary LLMs (e.g. Anthropic laude). You can configure Claude code to use the proxy server instead of Anthropic's own servers via a configuration file or environment variables. This then works on any machine where you have `claude` installed!

A convenient approach for this is to create a pre-project configuration file in the `.claude` directory of your project. For example, you can create a file called

`.claude/settings.json`:
```json
{
  "env": {
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "cloudbank-claude-haiku-4-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "cloudbank-claude-sonnet-4-6",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "cloudbank-claude-opus-4-6",
    "ANTHROPIC_MODEL": "haiku",
    "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "0",
    "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"
  },
  "availableModels": [
    "haiku",
    "sonnet",
    "opus"
  ],
  "enforceAvailableModels": true,
  "theme": "auto"
}
```

In addition to the above settings you also need to set the following environment variables to point to the proxy server:
```bash
export ANTHROPIC_BASE_URL=https://<your-proxy-server-url>
export ANTHROPIC_AUTH_TOKEN_KEY=sk-aaaaabbbbbcccccddddd
```

NOTE: `ANTHROPIC_BASE_URL == LITELLM_BASE_URL` and `ANTHROPIC_AUTH_TOKEN == LITELLM_AUTH_TOKEN` from above. It's just that Claude Code looks for the `ANTHROPIC_*` environment variables instead of the `LITELLM_*` environment variables.

Then invoking `claude` code in a terminal from the project directory will automatically use the proxy server to access the LLMs. This allows participants to use Claude Code without needing to manage their own API keys or subscriptions.

Note that you can also explicitly ignore other claude settings files with `claude --setting-sources project`

Note that in addition to the `claude` CLI, this setup also works with the Claude VSCode extension.

#### IDE Extensions

You can also configure IDE extensions (chat interfaces) to use the proxy server by setting the appropriate environment variables or configuration options. This allows participants to use LLMs directly within their development environment without needing to manage individual API keys.

##### JupyterAI

[JupyterAI](https://github.com/jupyterlab/jupyter-ai) is a JupyterLab extension that provides an interface to LLMs. You can configure it to use the proxy server by setting the following environment variables in your JupyterLab environment. In true Jupyter spirit it supports multiple LLM providers in a single interface (like GitHub CoPilot VSCode extension) rather than just one like the VSCode Claude extension.

The JupyterAI extension is developing rapidly, so config may change, but for now you must use the [Jupyternaut](https://jupyter-ai.readthedocs.io/en/v3/users/jupyternaut/index.html) package to connect to a liteLLM proxy server. You must use the 'openai' provider type and since JupyterAI then looks for the `OPENAI_*` environment variables you must set the following environment variables in your JupyterLab environment:

```bash
export OPENAI_API_BASE=https://<your-proxy-server-url>
export OPENAI_API_KEY=sk-aaaaabbbbbcccccddddd
```

To use a specific model in the Jupyternaut settings use the `provider/alias` syntax: `openai/cloudbank-claude-haiku-4-5` for example.
