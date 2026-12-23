# Flows management

Since 5.2.0. Create and manage WhatsApp Flows from Python. The calls exist on both `WhatsApp` and `AsyncWhatsApp` (`await` them on the async client) and require `business_account_id` on the client (the WABA id). To *send* a Flow to a user, see `send_flow` in [Interactive](Interactive#flows).

```python
wa = WhatsApp(
    token="YOUR_ACCESS_TOKEN",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    business_account_id="YOUR_WABA_ID",
)
```

Flow ids are validated (digits only) before they reach a URL; a bad id raises `ValueError`.

## Functions

| Function | Returns |
| --- | --- |
| `create_flow(name, categories=("OTHER",), flow_json=None, publish=False, clone_flow_id=None, endpoint_uri=None, *, strict=False)` | Meta's response `dict` (the new flow, as a DRAFT, has an `id`). `publish=True` requires `flow_json` |
| `update_flow_metadata(flow_id, name=None, categories=None, endpoint_uri=None, application_id=None)` | Response `dict`. At least one field is required |
| `update_flow_json(flow_id, flow_json, *, strict=False)` | Response `dict` of the asset upload (may contain `validation_errors`) |
| `list_flows(limit=None, after=None, before=None)` | `dict` with a `data` list (see `parse_flows`) |
| `get_flow(flow_id, fields=None, health_phone_number_id=None)` | `dict`. Default fields: `id,name,status,categories,validation_errors` |
| `get_flow_preview(flow_id, invalidate=False)` | `dict` with `preview.preview_url`; `invalidate=True` generates a fresh URL |
| `list_flow_assets(flow_id)` | `dict` listing the assets (e.g. `FLOW_JSON`) |
| `download_flow_json(flow_id)` | The Flow JSON parsed as a `dict` |
| `publish_flow(flow_id)` | Response `dict`. Publishing a DRAFT is irreversible |
| `deprecate_flow(flow_id)` | Response `dict`. For a PUBLISHED flow |
| `delete_flow(flow_id)` | Response `dict`. **Drafts only** |
| `migrate_flows(source_waba_id, source_flow_names=None)` | Response `dict`. Migrates flows (1-100 names) from another WABA into this one |

`get_flow(fields=...)` accepts a list or a comma-separated string. Allowed: `id`, `name`, `status`, `categories`, `validation_errors`, `json_version`, `data_api_version`, `endpoint_uri`, `preview`, `whatsapp_business_account`, `application`, `health_status`, plus `preview.invalidate(true|false)`. `health_phone_number_id` requests `health_status` for that phone number. An unknown field raises `ValueError`.

Graph errors are raised as the usual typed exceptions, see [Errors](Errors).

### Categories

`categories` is a list (a single string is also accepted) with at least one of: `SIGN_UP`, `SIGN_IN`, `APPOINTMENT_BOOKING`, `LEAD_GENERATION`, `CONTACT_US`, `CUSTOMER_SUPPORT`, `SURVEY`, `OTHER`. Anything else raises `ValueError`.

### `flow_json`

Accepted types: a `dict`, a JSON `str`, JSON `bytes`, or a path (`str` or `os.PathLike`) to a `.json` file. It must be a JSON **object** and at most **10 MB**; otherwise `ValueError` is raised before any request.

### `strict=True` and `FlowValidationError`

Meta reports problems in the response's `validation_errors` without failing the request. With `strict=True` (on `create_flow` and `update_flow_json`) they raise `whatsapp.errors.FlowValidationError`:

- `.errors`: the list of validation issues (dicts as returned by Meta)
- `.flow_id`: the id of the flow

Without `strict`, inspect `validation_errors` in the response yourself.

### `download_flow_json`

Looks up the `FLOW_JSON` asset and fetches its pre-signed `https` URL **without sending the access token**, then returns the parsed JSON. It raises `ValueError` if the flow has no `FLOW_JSON` asset or the URL is not `https`.

## Models

In `whatsapp.models`:

- `Flow`: `id`, `name`, `status`, `categories`, `validation_errors` (list of `FlowValidationIssue`), `json_version`, `data_api_version`, `endpoint_uri`, `preview_url`, `preview_expires_at`, `can_send_message`, `raw`. `Flow.from_dict(data)` builds one. `can_send_message` is a **string** such as `"AVAILABLE"` (read from `health_status` when requested), or `None`.
- `FlowValidationIssue`: `error`, `error_type`, `message`, `line_start`, `line_end`, `column_start`, `column_end`, `path`.
- `parse_flows(response)`: turns the response of `list_flows` into a `list[Flow]`.

```python
from whatsapp.models import parse_flows

for flow in parse_flows(wa.list_flows()):
    print(flow.id, flow.name, flow.status, flow.categories)
```

See also [Models](Models).

## Example

From `examples/flows_management.py`: create a draft, validate it, get the preview URL and delete the draft.

```python
from whatsapp import WhatsApp
from whatsapp.errors import FlowValidationError

wa = WhatsApp(
    token="YOUR_ACCESS_TOKEN",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    business_account_id="YOUR_WABA_ID",
)

flow_json = {
    "version": "7.2",
    "screens": [
        {
            "id": "WELCOME",
            "title": "Welcome",
            "terminal": True,
            "success": True,
            "data": {},
            "layout": {
                "type": "SingleColumnLayout",
                "children": [
                    {"type": "TextHeading", "text": "Hello"},
                    {
                        "type": "Footer",
                        "label": "Done",
                        "on-click-action": {"name": "complete", "payload": {}},
                    },
                ],
            },
        }
    ],
}

flow_id = wa.create_flow("Example flow", ["OTHER"])["id"]
try:
    wa.update_flow_json(flow_id, flow_json, strict=True)
    preview = wa.get_flow_preview(flow_id)["preview"]
    print("Preview:", preview["preview_url"])
except FlowValidationError as exc:
    for issue in exc.errors:
        print(issue.get("message"))
finally:
    wa.delete_flow(flow_id)  # only drafts can be deleted
```

## Flow JSON builder and endpoints

Since 5.3.0 you can build the Flow JSON from Python objects ([Flow builder](Flow-builder)) and answer encrypted data-exchange requests ([Flow endpoints](Flow-endpoints)).

## Not covered

`publish_flow`, `deprecate_flow` and `migrate_flows` were not run against the live API (they are irreversible); they are covered by mocked tests. See [What's new in 5.2.0](Whats-new-in-5.2.0) and [What's new in 5.3.0](Whats-new-in-5.3.0).
