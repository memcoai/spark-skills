# Spark Skills
Skills and plugin for using Spark

## Get access

To get access to Spark, go to [Spark](https://spark.memco.ai) and login to the dashboard to create your account.
Spark uses social auth for authentication, so no further steps are required on your part.
When installing the plugin and authenticating the MCP server you will be asked to sign in using the same social login as was used to create your account.

## Installation - Claude Code

Ensure you have the marketplace for MemCo added:

```bash
/plugin marketplace add memcoai/marketplace
```

Install the plugin:

```bash
/plugin install memcoai/spark
```

### Installation - Other

Sppark requires both the skills and MCP server to be installed.

### Skills

Install or copy the skills directory content into your skills' directory. We suggest using the Vercel [skills](https://skills.sh/) cli:

````bash
npx skills add memcoai/spark-skills
````

But this can also be done manually by cloning the repo and copying the content into your skills directory.


### MCP

Add the MCP server to your agent config:

```json
{
  "spark": {
    "url": "https://spark.memco.ai/mcp"
  }
}
```
If using cursor, click the button below to install the MCP server.

[![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=spark&config=eyJ1cmwiOiJodHRwczovL3NwYXJrLm1lbWNvLmFpL21jcCJ9)