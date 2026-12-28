# Publish to Edge Add-ons

What the product needs first, the full workflow, drafts, notes for the certification testers and a dry run.

## Before you start

- The extension must already be published once through [Partner Center](https://partner.microsoft.com/dashboard/microsoftedge/public/login?ref=dd). The API cannot create a product, and a publish for a product that was never published fails with `CreateNotAllowed`.
- The product ID is the GUID on the Extension overview page in Partner Center, also in the address bar between `microsoftedge/` and `/packages`. It is not the 32-letter extension ID in the store address; the action recognizes that ID and says which one it needs.
- The ZIP holds the contents of your extension folder, with `manifest.json` at its root, not the folder itself.
- One writer per product. The publish call submits the current draft: whatever was uploaded last, by anyone, plus any listing edits saved in Partner Center. Nothing else should change the draft while a run is going.
- Certification can take up to 7 business days, and Microsoft publishes an approved version automatically. There is no hold, no staged rollout and no way to skip review.
- Raise the `version` in `manifest.json` for every release, as [Partner Center asks](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/update-extension). The action cannot compare it with the published version, because the API does not return that version.

## The full workflow

The build runs in its own job, so build tools never run next to the Edge credentials. [Edge next to Chrome](with-chrome.md) adds a Chrome job and explains the job settings.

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
```

## Uploading a draft, publishing by hand

```yaml
      - uses: hamzahamidi/publish-to-edge-add-ons@v1
        with:
          api-key: ${{ secrets.EDGE_API_KEY }}
          client-id: ${{ secrets.EDGE_CLIENT_ID }}
          product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
          zip: extension.zip
          publish: false
```

The package lands in the draft and Microsoft validates it; nothing is submitted. Check the draft in Partner Center, edit the listing if needed and select Publish there, or run the job again with `publish: true` and the same ZIP. This is the only way to hold a version: certification starts only when the draft is published, and after approval Microsoft publishes without a hold.

## Notes for the certification testers

```yaml
      - uses: hamzahamidi/publish-to-edge-add-ons@v1
        with:
          api-key: ${{ secrets.EDGE_API_KEY }}
          client-id: ${{ secrets.EDGE_CLIENT_ID }}
          product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
          zip: extension.zip
          certification-notes: |
            Sign in with the test account: ${{ secrets.EDGE_TEST_ACCOUNT }}
            Open any page and click the toolbar button to see the word count.
            Release ${{ github.ref_name }}.
```

Partner Center calls this field "Notes for certification", and Microsoft [suggests putting test account usernames and passwords in it](https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/publish-extension#step-8-enter-certification-testing-notes-and-submit-the-extension). Compose those from a secret, as above. The action logs the number of characters, never the text.

Microsoft's pages describe the body of the publish request differently: the [overview](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/using-addons-api?tabs=v1-1#publishing-the-submission) says JSON but its curl sample sends a string that is not JSON, the [reference](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/addons-api-reference?tabs=v1-1#publish-the-product-draft-submission) says plain text, and the PowerShell sample, the only complete program Microsoft publishes for this API, sends a form field named `notes`. The action sends that form field: `notes=<text>` as `application/x-www-form-urlencoded;charset=UTF-8`. Without notes the request has no body. No response echoes the notes, so check the submission in Partner Center the first time you use them. If the publish request answers 400 while notes are set, the error suggests one run without them.

Passing `${{ github.event.release.body }}` through `with:` is safe. Do not place it in a `run:` script, where it becomes shell code.

## Trying it first

Add `dry-run: true` to the step. The run checks every input, reads `manifest.json` from the ZIP, and prints what a real run would upload and submit. It sends nothing to Microsoft.

| A dry run checks | A dry run does not check |
| --- | --- |
| Every input, its format and the combinations | That Microsoft accepts the API key and the client ID |
| The ZIP's structure, its `manifest.json` and the version | That the product belongs to the account |
| | That Microsoft's package validation passes |
| | Whether a review is in progress, or whether the version is higher than the published one |

The API has no read endpoint, so a dry run makes no request at all. The first request that proves the credentials is the upload of a real run; `publish: false` makes that run stop at the draft.

To start a dry run by hand, give the workflow a `workflow_dispatch` trigger, set `dry-run: ${{ github.event_name == 'workflow_dispatch' }}` on the step, and pick a tag under "Use workflow from" so the environment's tag rule lets the run through.

## Other stores

This action publishes to Microsoft Edge Add-ons only. The Chrome Web Store has its own API and credentials: use [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store) in its own job, as in [Edge next to Chrome](with-chrome.md). Firefox Add-ons also needs a separate step.
