# Flow builder

Since 5.3.0. `whatsapp.flow_builder` builds Flow JSON from typed Python objects and checks it locally before you send it to Meta. It has no extra dependencies. To manage the resulting Flow see [Flows management](Flows-management); to answer data-exchange requests see [Flow endpoints](Flow-endpoints).

Output keys follow Meta's Flow JSON exactly: snake_case attributes become hyphenated keys (`on_click_action` → `on-click-action`, `data_source` → `data-source`) and `None` values are omitted. Every component also takes an `extra` dict (keyword-only) that is merged into its output, for attributes the builder does not model.

## Flow and Screen

```python
Flow(screens=[...], version=DEFAULT_VERSION, data_api_version=None, routing_model=None)
Screen(id, title=None, children=[...], terminal=False, success=None,
       data=None, refresh_on_back=None, sensitive=None, extra={})
```

- `DEFAULT_VERSION` is the Flow JSON version used when you do not pass `version`; it is `"7.3"`. Meta accepted a Flow built with this default in the live test, and you can pass `version=` to target another supported version.
- `Screen` output always uses a `SingleColumnLayout` holding `children`.
- `data` is a dict of screen data declarations; build entries with `data_field(type_, example, **schema)`, which adds the mandatory `__example__`.
- `routing_model` maps a screen id to the list of screen ids it may navigate to (only needed for Flows with a data endpoint).

## API

| Method | Result |
| --- | --- |
| `flow.to_dict()` | The Flow JSON as a `dict` |
| `flow.to_json(indent=None)` | JSON text (`ensure_ascii=False`) |
| `flow.validate()` | List of issue strings; empty means nothing detected |
| `flow.assert_valid()` | Returns the flow, or raises `ValueError` listing the issues |

## Building blocks

- **References** (`ref`): `ref.data("name")` → `${data.name}`, `ref.form("field")` → `${form.field}`, `ref.screen("ID", "field", storage="form")` → `${screen.ID.form.field}` (`storage` is `"form"` or `"data"`, otherwise `ValueError`; Flow JSON 4.0+).
- **Actions**: `Navigate(next_screen, payload=None)`, `Complete(payload=None)`, `DataExchange(payload=None)`, `UpdateData(payload)` (Flow JSON 6.0+), `OpenUrl(url)` (6.0+, url only).
- **Option**: `Option(id, title, description=None, metadata=None, enabled=None, image=None, alt_text=None, color=None, on_select_action=None, on_unselect_action=None)`, an item of a `data_source`.
- **Text**: `TextHeading(text)`, `TextSubheading(text)`, `TextBody(text, font_weight=None, strikethrough=None, markdown=None)`, `TextCaption(text, markdown=None)`, `RichText(text)` (5.1+). All accept `visible`.
- **Inputs**: `TextInput(label, name, input_type, pattern, required, min_chars, max_chars, helper_text, init_value, error_message, visible, enabled)`, `TextArea(label, name, ...)`, `Dropdown(label, name, data_source, ...)`, `RadioButtonsGroup(label, name, data_source, ...)`, `CheckboxGroup(label, name, data_source, min_selected_items, max_selected_items, ...)`, `DatePicker(label, name, min_date, max_date, unavailable_dates, ...)`, `CalendarPicker(name, label, mode, ...)`, `OptIn(label, name, on_click_action, ...)`. `data_source` is a list of `Option` (or dicts) or a full dynamic reference such as `ref.data("options")`.
- **Other**: `EmbeddedLink(text, on_click_action)`, `Image(src, width, height, scale_type, aspect_ratio, alt_text)`, `Footer(label, on_click_action, left_caption, center_caption, right_caption, enabled)`.
- **Containers and logic**: `Form(name, children, init_values, error_messages)`, `If(condition, then, else_=None)` and `Switch(value, cases)` (Flow JSON 4.0+).
- **`Raw(component_type, props)`**: escape hatch for components the builder does not model (for example `NavigationList`, `ChipsSelector`, `ImageCarousel`): it emits `{"type": component_type, **props}`.

## What `validate()` checks locally

Only rules the Meta docs state:

- Flow: `version` looks like `7.3` (digits.digits); at least one screen; no duplicate screen ids; `SUCCESS` is reserved; at least one `terminal=True` screen; `routing_model` only references existing screens.
- Screen: at most 50 components; `success` only on terminal screens; terminal screens have a `Footer`; every `data` entry has `__example__`.
- References: `${data.x}` must be declared in the screen's `data`; `${form.x}` must match a component `name` on the screen; `${screen.ID...}` must name an existing screen.
- Components: required attributes present; `Navigate` targets exist; a `Navigate` on the `Footer` of a terminal screen is flagged; allowed actions for `OptIn`, `EmbeddedLink` (`data_exchange`, `navigate`, `open_url`), `DatePicker` (`data_exchange`) and `CheckboxGroup` (`data_exchange`, `update_data`); `Footer` `center_caption` cannot be combined with left/right captions; `TextInput` `pattern` needs `helper_text`; `data_source` strings must be a dynamic reference, options need `id` and `title`, no duplicate option ids, at least one option.

## What is NOT checked locally

- Screen-id character set, one-footer-per-screen and unique-name rules are not enforced.
- The parameter tables for `CalendarPicker` and parts of the option components were incomplete in the docs used, so some of their attributes follow the docs' examples rather than a full specification.
- Anything else Meta validates server-side. Meta's own validation stays the final word: use `strict=True` on `create_flow` / `update_flow_json` (see [Flows management](Flows-management#strict-true-and-flowvalidationerror)).

## Example

From `examples/flow_builder.py`:

```python
from whatsapp.flow_builder import (
    Complete,
    Dropdown,
    Flow,
    Footer,
    Form,
    Navigate,
    Option,
    Screen,
    TextHeading,
    TextInput,
    ref,
)

flow = Flow(screens=[
    Screen("DETAILS", title="Your details", children=[
        TextHeading("Tell us about you"),
        Form("details_form", [
            TextInput("Name", "name", required=True),
            Dropdown("Topic", "topic", [Option("sales", "Sales"), Option("support", "Support")],
                     required=True),
            Footer("Continue", Navigate("THANKS", {"name": ref.form("name"),
                                                   "topic": ref.form("topic")})),
        ]),
    ]),
    Screen("THANKS", title="Thank you", terminal=True, success=True,
           data={"name": {"type": "string", "__example__": "Ada"},
                 "topic": {"type": "string", "__example__": "sales"}},
           children=[
               TextHeading("Thanks, " + ref.data("name")),
               Footer("Done", Complete({"name": ref.data("name"), "topic": ref.data("topic")})),
           ]),
])

flow.assert_valid()
print(flow.to_json(indent=2))
```

## Using the output with the client

```python
created = wa.create_flow(name="Contact form", categories=["LEAD_GENERATION"],
                         flow_json=flow.to_dict(), strict=True)
wa.update_flow_json("YOUR_FLOW_ID", flow.to_dict(), strict=True)
```

`flow_json` accepts a `dict`, so `flow.to_dict()` is passed directly. A two-screen Flow built this way (text input, dropdown, navigate, complete) was accepted by Meta with no validation errors; see [What's new in 5.3.0](Whats-new-in-5.3.0).
