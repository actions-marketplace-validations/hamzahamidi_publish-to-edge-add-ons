# Edge next to Chrome

The full build and publish workflow for both stores, and how the inputs of the two actions map.

[publish-to-firefox-add-ons](https://github.com/hamzahamidi/publish-to-firefox-add-ons) is the matching action for Firefox. For credential isolation, run the three store actions in separate jobs; [Publish to Extension Stores](https://github.com/marketplace/actions/publish-to-extension-stores) is the one-job alternative.

A maintainer who already runs [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store) adds one job next to it, fed by the same build artifact:

```yaml
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      # ... build your extension into dist/ ...
      - run: cd dist && zip -qr ../extension.zip .
      - uses: actions/upload-artifact@v7
        with:
          name: extension
          path: extension.zip

  edge:
    needs: build
    runs-on: ubuntu-latest
    environment: edge-add-ons
    permissions: {}
    timeout-minutes: 40
    concurrency:
      group: edge-add-ons
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - uses: hamzahamidi/publish-to-edge-add-ons@v1
        with:
          api-key: ${{ secrets.EDGE_API_KEY }}
          client-id: ${{ secrets.EDGE_CLIENT_ID }}
          product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
          zip: extension.zip

  chrome:
    needs: build
    runs-on: ubuntu-latest
    environment: chrome-web-store
    permissions:
      id-token: write
    concurrency:
      group: chrome-web-store
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.CWS_WIF_PROVIDER }}
          service_account: ${{ vars.CWS_SERVICE_ACCOUNT }}
          token_format: access_token
          access_token_scopes: https://www.googleapis.com/auth/chromewebstore
          access_token_lifetime: 1800s
          create_credentials_file: false
          export_environment_variables: false
      - uses: hamzahamidi/publish-to-chrome-web-store@v1
        with:
          access-token: ${{ steps.auth.outputs.access_token }}
          publisher-id: your-publisher-id
          item-id: abcdefghijklmnopabcdefghijklmnop
          zip: extension.zip
```

The two store jobs share nothing but the ZIP. Each has its own environment holding only its own credentials, and either can fail without affecting the other. The build runs in its own job, so build tools never run next to a store credential.

- `permissions: {}` is enough for the Edge job: the action talks only to Microsoft, with the two secrets, and needs no GitHub token and no `id-token`.
- The concurrency group keeps two releases from writing to the same draft at once. That matters more than for Chrome, because the publish call submits whatever the draft holds and the action cannot read the draft to notice a competing upload.
- `timeout-minutes: 40` covers the longest run while Microsoft answers promptly: 10 minutes for the upload request, about 10 minutes of upload checks, 2 minutes for the publish request and about 10 minutes of publish checks. A job stopped by its timeout leaves a state the next run handles (see [Re-running a release](re-running-a-release.md)).

Coming from the Chrome action's inputs:

| Chrome action | This action | Why |
| --- | --- | --- |
| `access-token`, or `client-id` + `client-secret` + `refresh-token` | `api-key` + `client-id` | Edge accepts only `Authorization: ApiKey` plus `X-ClientID`. `client-id` here is the Partner Center client ID, not an OAuth client ID |
| `publisher-id` | none | The credentials belong to the Partner Center account |
| `item-id` | `product-id` | A GUID from Partner Center, not the store's 32-letter ID |
| `zip`, `publish` | `zip`, `publish` | Same meaning |
| `dry-run` | `dry-run` | Same name. It checks less: the inputs and the ZIP, with no request |
| `crx`, `deploy-percentage`, `rollout-only`, `skip-review`, `block-on-warnings`, `publish-type` | none | The Edge API takes a ZIP only and has no staged rollout, no skip-review path and no hold |
| none | `certification-notes` | Partner Center's "Notes for certification" |
| outputs `result`, `state`, `version` | `result`, `version`, `error-code` | No `state`, because there is nothing to read back. `error-code` carries Microsoft's `errorCode` so a later step can act on it |
