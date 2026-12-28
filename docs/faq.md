# Edge Add-ons publishing FAQ

Short answers about new extensions, stored secrets, expired keys and re-runs.

## Can it publish a new extension?

No. Publish the first version in Partner Center. After that, this action can publish every update.

## Does it need a stored secret?

Yes, two: the API key and the client ID. Microsoft offers no other way to call the API, so GitHub's OIDC tokens cannot replace them. [Edge credentials and key rotation](credentials.md) covers how to store both. The [Chrome action](https://github.com/hamzahamidi/publish-to-chrome-web-store) can publish without a stored secret, because Google accepts OIDC.

## Why does my release fail after two months?

Most likely the API key expired: keys last 72 days. A 401 or 403 close to the key's expiry date points to the key. Create a new one and replace the secret, as in [Rotating the API key](credentials.md#rotating-the-api-key).

## Why did a re-run fail with `InProgressSubmission`?

A submission for the product is already in review, possibly the one an earlier run of the same release created. The message says how to tell the two cases apart, and [Re-running a release](re-running-a-release.md) shows how to keep that case green.

## Can I hold a version until I choose to publish it?

Only before certification: `publish: false` leaves it in the draft. Once submitted, Microsoft publishes it as soon as it is approved.

## Can I try it without publishing?

Yes. `dry-run: true` checks the inputs and the ZIP and sends nothing. `publish: false` goes one step further and uploads into the draft without submitting.

## Is it made by Microsoft?

No. It is an independent open source project and calls Microsoft's public API.
