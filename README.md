# Mintlify Starter Kit

Use the starter kit to get your docs deployed and ready to customize.

Click the green **Use this template** button at the top of this repo to copy the Mintlify starter kit. The starter kit contains examples with

- Guide pages
- Navigation
- Customizations
- API reference pages
- Use of popular components

**[Follow the full quickstart guide](https://starter.mintlify.com/quickstart)**

## AI-assisted writing

Set up your AI coding tool to work with Mintlify:

```bash
npx skills add https://mintlify.com/docs
```

This command installs Mintlify's documentation skill for your configured AI tools like Claude Code, Cursor, Windsurf, and others. The skill includes component reference, writing standards, and workflow guidance.

See the [AI tools guides](/ai-tools) for tool-specific setup.

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview your documentation changes locally. To install, use the following command:

```
npm i -g mint
```

Run the following command at the root of your documentation, where your `docs.json` is located:

```
mint dev
```

View your local preview at `http://localhost:3000`.

## Publishing changes

Install our GitHub app from your [dashboard](https://dashboard.mintlify.com/settings/organization/github-app) to propagate changes from your repo to your deployment. Changes are deployed to production automatically after pushing to the default branch.

## Need help?

### Troubleshooting

- If your dev environment isn't running: Run `mint update` to ensure you have the most recent version of the CLI.
- If a page loads as a 404: Make sure you are running in a folder with a valid `docs.json`.

### Resources
- [Mintlify documentation](https://mintlify.com/docs)

## Where content comes from

- **openapi.yaml is a generated copy** of the canonical spec in
  [`collective-x/cx-new`](https://github.com/collective-x/cx-new) at
  `openapi/v1-chat.yaml`. Never edit it here — change it in cx-new (reviewed +
  redocly-linted there), then run `./scripts/sync-openapi.sh` and push.
- The guide pages (`*.mdx`) are authored in this repo.
  The code in `chat-ui.mdx` and the proxy in `authentication.mdx` are copied
  from the spec's "Building a chat UI" section, which cx-new tests. After a sync
  that changes that section, copy the code again.
- Pushing to `main` auto-deploys **docs.collectivex.health** via Mintlify's
  GitHub app. If a push doesn't deploy within a few minutes, push an empty
  commit ("Trigger Mintlify deployment") — the webhook occasionally needs a
  nudge.
