# LinkedIn approval gate (n8n workflow)

An n8n workflow that posts to your personal LinkedIn feed, but only when a request passes a set of checks. It is the last step of an AI-assisted posting setup: a person (or an agent acting for them) approves the exact text, and this workflow refuses anything that is not explicitly approved.

Part of my [Hybrid Factory](https://github.com/AliHaider461/hybrid-factory), a multi-agent build system: Hermes controls and gates the work, Claude Code builds it. This workflow is the last gate before anything reaches LinkedIn. More of my work: [github.com/AliHaider461](https://github.com/AliHaider461).

Status: the gate, the dry-run branch and the routing are tested. Real LinkedIn posting, the image upload path and the `Linkedin-Version: 202611` header have not been verified against LinkedIn yet. Treat the first real post as the test.

## What it does

```
POST /webhook/factory-linkedin-post   (header x-api-key required)
        |
  Check approval and limits
        |-- not allowed --> Refuse (HTTP 400, says why)
        |-- dryRun       --> Answer dry run (posts nothing)
        |-- 2 to 4 images --> upload images, then create the post (LinkedIn REST API)
        '-- 0 or 1 image  --> LinkedIn node
```

Checks, in order. A request is refused unless all pass:

- `approved` is exactly `true`
- `text` is 1 to 3000 characters
- not both `imageBase64` and `images`
- single image: name ends in `.png`, `.jpg` or `.jpeg`, under about 6 MB
- `images`: 2 to 4 items, each named `.png`/`.jpg`/`.jpeg` and under about 6 MB
- at most one real post every 20 hours (a dry run is not limited)

## Request

```json
{
  "approved": true,
  "dryRun": true,
  "text": "Your post text",
  "images": [{ "name": "one.png", "base64": "<base64>", "alt": "short description" }]
}
```

Use `imageName` and `imageBase64` for exactly one image, or leave images out for a text post. `dryRun: true` returns what would be posted and posts nothing:

```json
{ "posted": false, "dryRun": true, "length": 12, "imageCount": 0, "multi": false, "imageKB": 0, "wouldPost": "..." }
```

## Setup

1. In n8n: Workflows, Import from file, choose `workflow.json`. The file has no credentials in it.
2. Create a LinkedIn developer app, attach a LinkedIn Page to it, and add the products **Share on LinkedIn** and **Sign In with LinkedIn using OpenID Connect**.
3. Create an n8n credential **LinkedIn OAuth2 API** (Client ID and Secret from the app, add n8n's OAuth redirect URL to the app, leave Organization Support and Legacy off) and connect your account.
4. Select that credential on the `Post to LinkedIn` node (and pick your profile in its Person field) and on the four HTTP nodes: `Get my LinkedIn id`, `Register image upload`, `Upload image`, `Create multi-image post`.
5. Create a **Header Auth** credential with name `x-api-key` and a long random value (for example `openssl rand -hex 32`). Select it on the `Approved post request` webhook node.
6. Publish the workflow. Send a request with `"dryRun": true` first.

## Notes and limits

- LinkedIn access tokens last about 60 days and this credential type does not refresh them. Reconnect when posts start failing.
- The 20-hour limit is kept in the workflow's static data, so it resets if you re-import the workflow.
- Posts are public and go to your personal profile, not a Page.
- Never put the webhook URL or the secret in a repo, a screenshot or a chat. Keep them in a secrets file.
- This repository is not affiliated with LinkedIn or n8n.
