# @xeplr/ui-schema-handler — map

Two controlled React components for `@xeplr/schema-handler` field arrays
(`[{ name, type, label?, required, default, description, order }]`): `DynamicForm` (fill
values) and `SchemaEditor` (edit the schema as a table). Used by `@xeplr/ui-actions`
(`ActionRunner`). It does NOT validate: validation is `applySchema()` in `@xeplr/schema-handler`
(see README → Validating what the form collected). No hooks, no model, no MVC split.

## Where things are
- `src/index.js` — exports `DynamicForm`, `SchemaEditor`. CSS opt-in: `src/styles.css`.
- `src/DynamicForm.jsx` — `DynamicForm({ schema, value, onChange, errors, disabled, labels })`; inner `FieldRow`, `Input` (switch on `type`), `JsonInput` (textarea for object/array), `stringify()`, `humanize()` (label from name).
- `src/SchemaEditor.jsx` — `SchemaEditor({ schema, onChange, addLabel })`; inner `FieldRow`, `DefaultInput` (switch on `type`), `sortByOrder()`, `reindexOrder()`, `safeStringify()`. Type list = `TYPES` imported from `@xeplr/schema-handler`.
- `src/styles.css` — fixed light colours, `xeplr-shf-*` classes, no CSS variables / theme tokens.
- `demo/` — Vite app (not published), links `../../xeplr-schema-handler` by `file:`.

## Flow
- `DynamicForm`: filter fields without `name` → sort by `order` (missing = 999) → `FieldRow` → `Input` → `setField(name, v)` → `onChange({ ...value, [name]: v })` (always the whole object).
- `SchemaEditor`: `rows = sortByOrder(schema)` → any edit (`setAt` / `removeAt` / `move` / `add`) → `reindexOrder()` (10, 20, 30…) → `onChange(nextSchema)`.

## To change X, edit Y
- New field type input in the form → `DynamicForm.jsx` → `Input`
- JSON textarea behaviour → `DynamicForm.jsx` → `JsonInput`
- Label derivation from a name → `DynamicForm.jsx` → `humanize()` (field `label` is ignored; host uses the `labels` prop)
- Default-value control per type in the editor → `SchemaEditor.jsx` → `DefaultInput`
- Columns of the editor table → `SchemaEditor.jsx` → `SchemaEditor` thead + `FieldRow`
- What "Add" appends (`{ name: '', type: 'string' }`) → `SchemaEditor.jsx` → `add`
- Order numbering → `SchemaEditor.jsx` → `reindexOrder()`
- Which types exist → `@xeplr/schema-handler` `TYPES`, not here
- Styling → `src/styles.css` (keep `xeplr-shf-`)

## Rules and traps
- The form never writes defaults into `value`; `string` only displays `default`. `applySchema` fills them.
- Blank default in the editor means `undefined` ("the step must supply it") for every type.
- `SchemaEditor` rows are keyed by index (`key={i}`), so moving a row reuses DOM nodes.
- `DefaultInput` object/array is a controlled input that only commits parseable JSON, so partial typing is reverted on render; only whole-JSON paste sticks.
- `JsonInput` re-stringifies its draft (pretty, 2-space) whenever `value` changes, including right after its own valid parse.
- Unknown `type` falls through to a text input in both components.

## Test
- No test script and no `test/` folder; CI only warns "nothing verified". Check by hand with `cd demo && npm install && npm run dev` (port 5273).
