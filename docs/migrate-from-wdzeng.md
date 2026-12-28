# Moving from wdzeng/edge-addon

The same set of inputs, three of them with other names.

[wdzeng/edge-addon](https://github.com/wdzeng/edge-addon) takes the same set of inputs; three of them have other names here:

| wdzeng/edge-addon | This action |
| --- | --- |
| `product-id` | `product-id` |
| `zip-path` | `zip` |
| `api-key` | `api-key` |
| `client-id` | `client-id` |
| `upload-only: true` | `publish: false` |
| `notes-for-certification` | `certification-notes` |

wdzeng/edge-addon sends the notes as the raw request body; this action sends a form field. Neither format is verified to reach the testers.
