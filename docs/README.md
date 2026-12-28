# Edge Add-ons action documentation

Guides for [publish-to-edge-add-ons](../README.md), a GitHub Action that publishes updates through the Microsoft Edge Add-ons API.

- [Publish to Edge Add-ons](publish.md): what the product needs first, the full workflow, drafts, notes for the certification testers and a dry run.
- [Edge credentials and key rotation](credentials.md): create the API key and client ID, store them in an environment and rotate the key before its 72 days end.
- [Edge next to Chrome](with-chrome.md): the build and publish workflow for both stores, and how the inputs of the two actions map.
- [Re-running a release on Edge](re-running-a-release.md): what a re-run does after each place an earlier run can stop, and what InProgressSubmission means.
- [Moving from wdzeng/edge-addon](migrate-from-wdzeng.md): the same set of inputs, three of them with other names.
- [How the Edge action works](how-it-works.md): what each run sends, how it reads the answers from Microsoft, and its limits.
- [Trust and security of the Edge action](trust-and-security.md): every request the action makes, what it never does, the code it runs and how it is checked.
- [How the Edge action compares](comparison.md): credentials, waiting and certification notes in three tools that publish to Edge.
- [Edge Add-ons publishing FAQ](faq.md): short answers about new extensions, stored secrets, expired keys and re-runs.

Inputs and outputs are listed in the [README](../README.md#inputs). The same pages are on the [documentation site](https://hamidihamza.com/extension-publishing/edge/).
