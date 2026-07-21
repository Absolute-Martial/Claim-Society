# Claim Society CLI

Command line client for Claim Society.

`claim-society-cli` provides CLI commands for SOC analysts and automation agents to authenticate with a Claim Society server, inspect cases and alerts, add comments, upload files, run playbooks, and query investigation integrations.

## Install

```powershell
pipx install claim-society-cli
```

## Quick start

```powershell
claim-society-cli auth login --api-url https://your-server.com --api-key your_api_key
claim-society-cli case list
```

For automation, prefer stable JSON output:

```powershell
claim-society-cli case list --output json
```
