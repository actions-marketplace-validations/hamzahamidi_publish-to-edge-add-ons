# Publish to Edge Add-ons

Publish updates to an existing Microsoft Edge extension from GitHub Actions.

### [Documentation website](https://hamidihamza.com/extension-publishing/edge/)

[![CI](https://github.com/hamzahamidi/publish-to-edge-add-ons/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-edge-add-ons/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-edge-add-ons?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-edge-add-ons)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-edge-add-ons)](LICENSE)

- **Never cancels a review.** If Microsoft reports a submission in progress, the run fails and leaves it untouched.
- **Explains failures.** Errors show Microsoft's reason when there is one, with a hint for each documented error code.
- **More than uploads.** It also handles drafts, certification notes and dry runs.

Publishing to Chrome or Firefox too? See [which action to use](#related-actions).

## Quick start

1. **Check the extension.** It must already be published once through Partner Center. See the [requirements](https://hamidihamza.com/extension-publishing/edge/publish/#before-you-start).
2. **Create the API key and client ID.** Store them in an `edge-add-ons` environment, as the [credentials guide](https://hamidihamza.com/extension-publishing/edge/credentials/) shows. The key expires after 72 days, so [rotate it](https://hamidihamza.com/extension-publishing/edge/credentials/#rotating-the-api-key) before then.
3. **Add the workflow.** Copy the [full workflow](https://hamidihamza.com/extension-publishing/edge/publish/#the-full-workflow) to `.github/workflows/publish.yml`. Add your build commands, and replace `product-id` with the GUID from your Partner Center overview page.
4. **Release.** Raise `version` in `manifest.json`, commit, and push a tag such as `v1.2.3`. Approve the job if GitHub asks.

To test first, add `dry-run: true` to the last step. A [dry run](https://hamidihamza.com/extension-publishing/edge/publish/#trying-it-first) checks only the inputs and the ZIP. To test the credentials too, use `publish: false`, which uploads a draft without submitting it.

The publish job in that workflow:

```yaml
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

## Inputs

<details>
<summary>Show all 7 inputs</summary>

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-key` | yes | | API key from Partner Center, Microsoft Edge, Publish API. It expires 72 days after it is created. Pass it from a secret |
| `client-id` | yes | | Client ID from the same Publish API page, not an OAuth client ID. Pass it from a secret |
| `product-id` | yes | | Product ID: the GUID on the Extension overview page in Partner Center, not the extension ID in the store address |
| `zip` | yes | | Path to the extension ZIP, with `manifest.json` at its root |
| `publish` | no | `true` | `false` uploads into the draft only |
| `certification-notes` | no | | Notes for the certification testers, sent as a form field named `notes`. See [Notes](docs/publish.md#notes-for-the-certification-testers). Needs `publish: true` |
| `dry-run` | no | `false` | `true` checks the inputs and the ZIP, prints what would happen and sends nothing |

Every input is checked before the first request. The action refuses an API key that starts with `ApiKey ` (it adds the scheme itself), credentials that look like JSON or contain a space, a control character or a character outside printable ASCII, an API key equal to the client ID, a product ID that is not a GUID or is the 32-letter store ID, `certification-notes` with `publish: false`, a `zip` path that is not a regular file (a folder, a device or a named pipe), a CRX passed as `zip`, a ZIP over 2 GiB, a ZIP64 archive, and a ZIP without a valid `manifest.json` version at its root.

</details>

## Outputs

<details>
<summary>Show all 3 outputs</summary>

| Output | Description |
| --- | --- |
| `result` | `submitted` (the submission is in certification; Microsoft publishes it once approved), `uploaded` (`publish` was `false`), `skipped` (Microsoft answered `NoModulesUpdated`) or `dry-run`. Empty when the run fails |
| `version` | The version read from `manifest.json` in the ZIP. Set once the inputs and the ZIP pass the local checks, before the first request, so a run that fails later has it too |
| `error-code` | The `errorCode` of a failed Microsoft operation, such as `InProgressSubmission` or `NoModulesUpdated`. Set also when the step fails. Empty otherwise |

There is no `state` output: the API has nothing to read back, and printing "In review" after `submitted` would claim a read that never happened.

</details>

## Guides

| Guide | What it covers |
| --- | --- |
| <a id="before-you-start"></a><a id="usage"></a><a id="uploading-a-draft-publishing-by-hand"></a><a id="notes-for-the-certification-testers"></a><a id="trying-it-first"></a>[Publish](https://hamidihamza.com/extension-publishing/edge/publish/) | Requirements, the full workflow, drafts and a dry run |
| <a id="credentials"></a><a id="creating-them"></a><a id="storing-them"></a><a id="rotating-the-api-key"></a>[Credentials](https://hamidihamza.com/extension-publishing/edge/credentials/) | Create, store and rotate the API key |
| <a id="next-to-the-chrome-action"></a>[Edge next to Chrome](https://hamidihamza.com/extension-publishing/edge/with-chrome/) | One workflow for both stores |
| <a id="re-running-a-release"></a>[Re-running a release](https://hamidihamza.com/extension-publishing/edge/re-running-a-release/) | What each case means, `InProgressSubmission` included |
| <a id="moving-from-wdzengedge-addon"></a>[Moving from wdzeng/edge-addon](https://hamidihamza.com/extension-publishing/edge/migrate-from-wdzeng/) | Three inputs to rename |
| <a id="what-it-does"></a><a id="limits"></a>[How it works](https://hamidihamza.com/extension-publishing/edge/how-it-works/) | Each step, each answer and the limits |
| <a id="trust-and-security"></a><a id="every-request-the-action-makes"></a><a id="what-it-does-not-do"></a><a id="the-code"></a><a id="how-it-is-checked"></a><a id="your-side"></a>[Trust and security](https://hamidihamza.com/extension-publishing/edge/trust-and-security/) | Every request, the code and how it is checked |
| <a id="how-it-compares"></a><a id="why-this-action"></a>[Comparison](https://hamidihamza.com/extension-publishing/edge/comparison/) | Why this action, next to other tools |
| <a id="faq"></a><a id="can-it-publish-a-new-extension"></a><a id="does-it-need-a-stored-secret"></a><a id="why-does-my-release-fail-after-two-months"></a><a id="why-did-a-re-run-fail-with-inprogresssubmission"></a><a id="can-i-hold-a-version-until-i-choose-to-publish-it"></a><a id="can-i-try-it-without-publishing"></a><a id="is-it-made-by-microsoft"></a>[FAQ](https://hamidihamza.com/extension-publishing/edge/faq/) | Short answers to common questions |

The same pages are in this repository under [docs/](docs/README.md).

<a id="other-stores"></a>

## Related actions

- **One job per store:** use this action with the [Chrome](https://github.com/hamzahamidi/publish-to-chrome-web-store) and [Firefox](https://github.com/hamzahamidi/publish-to-firefox-add-ons) actions. Each job holds only its own store's credentials, and you can retry one store alone.
- **One step for two or three stores:** use [Publish to Extension Stores](https://github.com/hamzahamidi/publish-to-extension-stores). The workflow is shorter, but one job holds every credential.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)

Not affiliated with or endorsed by Microsoft. Microsoft Edge is a trademark of Microsoft Corporation.
