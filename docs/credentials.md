# Edge credentials and key rotation

Create the API key and client ID, store them in an environment and rotate the key before its 72 days end.

The Edge Add-ons API accepts one kind of credential: an API key plus a client ID, sent as `Authorization: ApiKey <key>` and `X-ClientID: <client id>` on every request. Microsoft offers no OIDC, Entra ID, workload identity federation or trusted publisher route, and its earlier OAuth client secret flow is shut down: a request in that form gets `410 Gone`. So unlike the Chrome action, this action needs two stored secrets.

## Creating them

These are the steps of Microsoft's [Enable the Update REST API at Partner Center](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/using-addons-api?tabs=v1-1#enable-the-update-rest-api-at-partner-center):

1. Sign in to Partner Center with the account that published the extension.
2. Under the Microsoft Edge program, select Publish API.
3. If the page shows the message "enable the new experience", click Enable next to it.
4. Click Create API credentials. The page then shows the client ID, the API key and the key's expiry date.

## Storing them

Store both values as secrets of a GitHub environment that only the Edge job uses:

```bash
gh secret set EDGE_API_KEY --env edge-add-ons --repo OWNER/REPO
gh secret set EDGE_CLIENT_ID --env edge-add-ons --repo OWNER/REPO
```

- Give `edge-add-ons` a required reviewer and a deployment rule that only allows your release tags, such as `v*`. Keep the build job and the Chrome job out of it, so they never see these secrets. Use environment secrets rather than repository secrets: anyone with write access can read repository secrets from any branch.
- Store two secrets, not one JSON secret. GitHub redacts values taken out of a structured secret poorly, and the runner prints a step's inputs before the action can mask anything. The action refuses a value that looks like JSON.
- Pass the client ID from a secret too. It cannot publish on its own, but the runner lists a step's `with:` values at the top of the step log and redacts only values that come from secrets. The action masks both values as its first act, which covers everything it prints itself.
- **The credentials are most likely account-wide.** They are created on the account's Publish API page, not on a product, so they most likely let whoever holds them publish updates to every extension of that Partner Center account. This is an inference from where the page sits; Microsoft does not document the scope. Treat them as a publishing credential for the whole account.

## Rotating the API key

API keys expire 72 days after they are created, according to the [Microsoft Edge blog post of 30 September 2024](https://blogs.windows.com/msedgedev/2024/09/30/enhanced-security-for-extensions-with-new-publish-api/) that announced API keys. No API creates or refreshes a key, so after 72 days without rotation every run fails at its first request. An expired key is refused with HTTP 401 or 403, and the action's hint for both names the expiry. The blog promises reminder emails before expiry, but a developer reports receiving none ([microsoft/MicrosoftEdge-Extensions#272](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/272)), so set your own reminder instead of waiting for one.

The Publish API page lists several keys at once, each with its own expiry date, so the new key can be created before the old one expires:

1. In Partner Center, open Microsoft Edge, Publish API, and create a new API key. Note its expiry date.
2. Replace the secret: run `gh secret set EDGE_API_KEY --env edge-add-ons --repo OWNER/REPO` and paste the new key.
3. Keep the old key until a run has used the new one: the next release, or a run with `publish: false`, which uploads the ZIP into the draft and submits nothing. A dry run sends no request, so it cannot check a key: a run that uploads is the check. If that run fails with 401 or 403, the old key is still listed and can go back into the secret while you look into it.
4. Delete the old key on the Publish API page.
5. Set a reminder for about 60 days after the new key's creation date.

Microsoft does not document whether two keys authenticate at the same time; the overlap rests on the page listing both with separate expiry dates. After a leak, the same steps revoke the leaked key: create a new key, update the secret, and delete the leaked key at once instead of waiting in step 3.
