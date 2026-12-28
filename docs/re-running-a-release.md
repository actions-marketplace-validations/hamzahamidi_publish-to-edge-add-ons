# Re-running a release on Edge

What a re-run does after each place an earlier run can stop, and what InProgressSubmission means.

- Keep the Edge publish in its own job and use "Re-run failed jobs". An Edge job that succeeded is then not repeated when another job is re-run.
- Re-running a failed Edge job is safe. Every run uploads the ZIP into the draft again and asks to publish. It never cancels or replaces a submission already in review, because the API cannot.
- Raise the version in `manifest.json` for every release.

What a re-run of the same release does, with the same ZIP, after each place an earlier run can stop:

| Where the earlier run stopped | What the re-run does |
| --- | --- |
| A local check, or before any request | A full run |
| The upload request was refused with 400, 401, 403, 404 or 410 | The same failure until the cause is fixed |
| The upload request was throttled (429) | A full run once the throttling ends |
| The upload request lost its answer (network error, timeout, 408, 5xx, no operation ID), or processing outlasted 60 checks | Uploads again, normally ending `submitted` |
| The upload operation failed | The same failure until the package is fixed, or `submitted` if the cause was on Microsoft's side |
| After the upload succeeded, before the publish request, or after a `publish: false` run | Uploads again and publishes: `submitted` |
| The publish request lost its answer, or its checks outlasted 60 checks or answered 401, 403 or 404 | Uploads again and publishes: `InProgressSubmission` (or `skipped`, if Microsoft answers `NoModulesUpdated`) if the earlier submission went through, `submitted` if it did not |
| The publish succeeded and the version is in review | `InProgressSubmission`, or `skipped` if Microsoft answers `NoModulesUpdated` |
| The publish succeeded and the version is live | Depends on Microsoft's version rule, which is not documented: a refused upload, `skipped`, or a new review of the same version |
| The publish failed with `InProgressSubmission` because an older version was in review | `submitted` once that review ends |
| The publish failed with `SubmissionValidationError`, `ModuleStateUnPublishable`, `CreateNotAllowed` or `UnpublishInProgress` | The same failure until the cause is fixed in Partner Center or in the package |

**`InProgressSubmission` fails the run.** Two different cases get the same answer from Microsoft: a re-run of release 1.4.0 while its own submission is in review, and release 1.4.1 while an older 1.4.0 is still in review. No endpoint says which version the submission in progress holds. Reporting success would turn the step green without any check, and in the second case 1.4.1 would then wait in the draft with nobody told to publish it. So the run fails, and its message says: if an earlier run of this release submitted this version, nothing is wrong; otherwise re-run the job when the review ends, or select Publish in Partner Center, which stops the current review and starts a new one with the draft. The failure cancels nothing.

If you prefer that case green, use the `error-code` output, which is set even when the step fails:

```yaml
      - id: edge
        continue-on-error: true
        uses: hamzahamidi/publish-to-edge-add-ons@v1
        with:
          api-key: ${{ secrets.EDGE_API_KEY }}
          client-id: ${{ secrets.EDGE_CLIENT_ID }}
          product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
          zip: extension.zip
      - if: steps.edge.outcome == 'failure' && steps.edge.outputs.error-code != 'InProgressSubmission'
        run: exit 1
```

The price: a new version held back by an older review then also ends green, and it waits in the draft until someone publishes it. If Microsoft refuses the upload itself during a review, the new version is not even in the draft, and the job still ends green.

**`NoModulesUpdated` ends `skipped` with a warning.** The action always uploads before it publishes, so this answer arrives only after this run's upload succeeded. Microsoft then says nothing changed since the last submission, which means that submission already holds this package. It cannot say whether that submission passed certification, so the warning points to Partner Center. This reading assumes Microsoft compares content: if it compares only the version, a rebuild with changes under the same version is reported `skipped` too, which is one more reason to raise the version for every release.
