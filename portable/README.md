# OwlKonnect

Schedule social media posts, check how they did, and answer comments and Google reviews by asking your AI agent. It works with the accounts you connect in [OwlKonnect](https://owlkonnect.com).

## Install

Steps for each app: [OpenClaw](https://owlkonnect.com/mcp/openclaw), [Hermes Agent](https://owlkonnect.com/mcp/hermes-agent). After installing this package in Hermes, sign in with `hermes mcp login owlkonnect`. In OpenClaw, use `openclaw mcp login owlkonnect`.

## What is inside

- A connection to the OwlKonnect MCP server at `https://mcp.owlkonnect.com/mcp`
- One skill that explains how to use it safely

There is no code that runs on your computer, and there are no keys in this package.

## Good to know

- You sign in to OwlKonnect in your browser and click Allow. The agent never sees your password.
- Your agent app keeps the sign-in token so you don't have to sign in every time. You can revoke it in OwlKonnect under Settings, Developer / API.
- What you ask for (post text, media links, replies) is sent to OwlKonnect, which posts it to the accounts you chose.
- Posts, replies, and hiding or deleting comments are real actions on your public accounts. The skill tells the agent to show you the text and wait for your yes.
- The list of tools comes from the OwlKonnect server and can change without a new version of this package.
- OwlKonnect is a paid service with a free trial. Analytics, comments and reviews need the Premium plan or above.

[Setup steps](https://owlkonnect.com/mcp) · [Privacy](https://owlkonnect.com/privacy) · [Terms](https://owlkonnect.com/terms) · support@owlkonnect.com
