---
name: migrate-streamlit-to-flows
description: "MUST be used when converting a Streamlit app (CDF Streamlit / stlite, Python, Cognite Python SDK) into a Flows custom app (React + @cognite/app-sdk). Audits the Streamlit source, writes a migration plan, scaffolds the Flows app, ports UI, state and data access, moves non-portable Python to a Cognite Function, and hands off to the auth, review and submit skills. Use whenever a user says 'migrate Streamlit', 'convert Streamlit to Flows', 'Streamlit to custom app', 'port my Streamlit app', or pastes a Streamlit app (main.py, pages/, requirements) and wants a Flows app."
allowed-tools: Read, Glob, Grep, Edit, Write, Bash
metadata:
  argument-hint: "<path to Streamlit app or exported files>"
---

# Migrate a Streamlit App to Flows

Converts a Streamlit app that runs in CDF (stlite / Pyodide) into a Flows custom app: a React app that runs in an iframe in Fusion and gets credentials from `connectToHostApp()`.

This is a **port, not a transpile**. Streamlit reruns the script top to bottom on every interaction; React renders from state. Do not translate line by line. Work out what the app does for its user, then rebuild that in Flows idioms.

Streamlit apps in CDF are deprecated (deprecated 2026-11-17, retire 2027-09-07, per https://docs.cognite.com/cdf/streamlit). Hosting a Streamlit app as-is inside a Flows app is not an option: it would bypass certification. Everything the app does must become reviewable React/TypeScript.

## Rules

- Never run, import or embed the Streamlit source in the Flows app (no stlite, no Pyodide, no iframe of the old app).
- Ask before dropping any feature. Say what you could not port and why.
- Do not invent Aura component names, SDK methods or data model properties. Look them up (see Step 5 and 6).
- No secrets in the frontend. `st.secrets` values must not be copied into the React app.
- Prefer data modeling (`sdk.instances`) over classic asset, time series, event and file endpoints, because the classic endpoints are deprecated. Check the data model the app should use before copying the Python SDK calls one to one.

---

## Step 1 — Get the source

The user may give a repo, a folder, or only the app in the CDF Streamlit UI. Get all of: the entrypoint (default `main.py` or `streamlit_app.py`), `pages/`, local modules, and the `requirements` list.

If the app only exists in CDF, ask the user to download it from the Streamlit app list, or to paste the files. Do not guess at missing files.

## Step 2 — Audit

Read every `.py` file. Report a concise inventory before changing anything:

```
Streamlit audit:
Entrypoint / pages: main.py + 3 pages
Requirements: cognite-sdk>=8,<9, pandas, plotly, ssl
CDF calls: client.assets.list, client.time_series.data.retrieve_dataframe, client.data_modeling.instances.query
External HTTP: httpx -> https://api.example.com (1 call site)
Widgets: selectbox x2, date_input, dataframe, plotly_chart, file_uploader
State: st.session_state (4 keys), st.cache_data (2 functions)
Non-portable Python: numpy FFT in analysis.py, scikit-learn in forecast.py
Secrets: st.secrets["api_key"] in main.py
```

Search with Grep for: `st\.`, `session_state`, `cache_data|cache_resource`, `CogniteClient`, `client\.`, `httpx|requests|urllib`, `st\.secrets`, `st\.file_uploader`, `st\.experimental|st\.query_params`, and every import in `requirements`.

## Step 3 — Write the migration plan

Write `MIGRATION.md` in the new app root (or show it in chat if the app does not exist yet). Keep it short: one section per Streamlit page, each with the user goal, the data it needs, and the planned React equivalent. Add an "Open decisions" list for anything in the tables below marked **ask**.

Stop and get the user's confirmation on the plan before scaffolding. Include a one-line persona and user story per page. `flows-app-brief` needs them later anyway.

## Step 4 — Scaffold the Flows app

Follow [start-flows-app](../start-flows-app/SKILL.md): `npx @cognite/cli@latest apps create`, serve `https://localhost`, and connect Industrial MCP so you can inspect the real data models.

Then run [setup-flows-auth](../setup-flows-auth/SKILL.md) only if the scaffold does not already use `connectToHostApp()`.

Copy the Streamlit app's display name and description into `app.json`. Use the app's own deployment target, not one from this skill.

## Step 5 — Port the UI

| Streamlit | Flows | Notes |
|---|---|---|
| `st.title`, `st.header`, `st.markdown` | Semantic HTML and Aura typography | Follow [design](../design/SKILL.md). |
| `st.sidebar` | Left filter panel or page-level controls | **ask** if the sidebar holds primary navigation. |
| `pages/` | Routes (React Router) | One route per page file. Page order from filenames is not a spec. |
| `st.selectbox`, `st.multiselect`, `st.radio`, `st.checkbox`, `st.slider`, `st.date_input`, `st.text_input` | Aura form primitives | Look up the primitive in the `design` skill or the Aura docs. Do not invent names. |
| `st.button` | Button with an `onClick` handler | The click triggers one action. It does not rerun the page. |
| `st.dataframe`, `st.table` | Aura table | **ask** if the dataframe is large. Paginate or virtualize. |
| `st.metric` | Stat card | |
| `st.plotly_chart`, `st.line_chart`, `st.bar_chart`, `st.pyplot` | A React chart library | **ask** which library, once per app. Prefer one already in the scaffold's `package.json`. |
| `st.map`, `st.pydeck_chart` | **ask** | Needs a map library and its tile host in `manifest.json`. |
| `st.spinner`, `st.progress` | Query `isLoading` state | Use TanStack Query states and show loading, empty and error states for every query. |
| `st.error`, `st.warning`, `st.success` | Inline alerts or toasts | |
| `st.file_uploader` | File input, then upload with the SDK | Check which CDF file or data modeling API the data should land in. |
| `st.download_button` | Blob download in the browser | |
| `st.chat_message`, `st.chat_input` | **ask** | Use the Atlas sidebar. See [integrate-fusion-agent](../integrate-fusion-agent/SKILL.md). Do not build a chat UI. |
| `st.set_page_config`, `st.logo` | `app.json` and the Fusion shell | Wire the header with [use-topbar](../use-topbar/SKILL.md) if the app needs breadcrumbs or tabs. |

## Step 6 — Port state

| Streamlit | Flows |
|---|---|
| `st.session_state` | `useState`, `useReducer` or a small store. Keep derived values derived instead of stored. |
| `st.query_params` | URL state. See [handle-startup-state](../handle-startup-state/SKILL.md) for deep links and `syncInternalState`. |
| `st.cache_data` | TanStack Query with a `queryKey` built from every input. |
| `st.cache_resource` | A module-level instance or a provider. Do not cache the SDK client across users. |
| Widget `key=` and rerun-on-change | Controlled inputs. Put values that drive a query into its `queryKey`. |
| `st.rerun`, `st.stop` | Conditional rendering and query `enabled` flags. |

## Step 7 — Port data access

The user's access is governed by the user running the app in both worlds, so permissions carry over. The call style does not.

| Python (Streamlit) | Flows (TypeScript) |
|---|---|
| `CogniteClient()` | The SDK from `connectToHostApp()`. Never build credentials yourself. |
| `client.data_modeling.instances.list/query/search` | `sdk.instances.list/query/search`. See [dm-graph-traversal](../dm-graph-traversal/SKILL.md) and [dm-limits-and-best-practices](../dm-limits-and-best-practices/SKILL.md). |
| `client.assets`, `client.time_series`, `client.events`, `client.files` (classic) | **ask**. These endpoints are deprecated. Port to the matching Cognite core data model view (`CogniteAsset`, `CogniteTimeSeries`, `CogniteActivity`, `CogniteFile`) if the project has the data in DMS. Check with Industrial MCP. |
| `retrieve_dataframe`, `.to_pandas()` | Fetch rows and shape them in TypeScript. Do not add a dataframe library. |
| `client.time_series.data.*` | The JS SDK datapoints API. Check the current method names in the installed `@cognite/sdk` types, because the datapoints namespace is changing. |
| Pandas groupby, merge, pivot | Plain TypeScript (`Map`, `reduce`). Do it server-side with an aggregate query when the data is large. |
| `httpx` / `requests` to an external host | `fetch`, plus an entry in `manifest.json` `network` (see [migrate-app-to-flows](../migrate-app-to-flows/SKILL.md) Step 4). Streamlit hit CORS limits, Flows hits the Content Security Policy. If the host has no CORS headers, use a Cognite Function. |
| Calls that used `st.secrets` | A Cognite Function that holds the secret. See [call-cognite-function](../call-cognite-function/SKILL.md). |
| Python-only libraries (numpy, scipy, scikit-learn, anything heavy) | Port to TypeScript if it is a few lines. Otherwise move it to a Cognite Function and call it. **ask** which, and tell the user the function is a separate deliverable. |

Wrap every call in a typed, validated boundary (Zod, as in `call-cognite-function`) and show an error state. Streamlit's red traceback has no equivalent.

## Step 8 — Port tests

For each pure Python function that carried logic (filters, calculations, transforms), write a Vitest test with the same inputs and expected outputs as the Python. This is the only guard that the port kept behavior. If the Python has no tests, take expected values from running it once on sample data and record that in the test.

## Step 9 — Final check

Run the commands from the scaffold's `package.json` (`lint`, `build`, `test`), then:

```bash
grep -rn "streamlit\|stlite\|pyodide\|st\.\(session_state\|secrets\)" src/ package.json 2>/dev/null
```

Report:

```
Migration report:
✓ Pages ported: 3 of 3
✓ Widgets ported: 9 of 10
✗ Not ported: st.pydeck_chart on page 3 (needs map library decision)
✓ Data access: DMS (CogniteAsset), 1 classic call left (events) flagged
✓ Python moved to a Cognite Function: forecast.py (to be written by the user)
✓ Tests: 4 ported
✓ manifest.json: 1 external host allowed
```

Then give the next steps:

```
Next steps:
1. Run the app in Fusion and compare each page with the Streamlit original, side by side, with the same user
2. /flows-app-brief
3. /flows-code-review and /flows-design-review
4. /flows-external-app-submit
```

## Known gaps

State these to the user instead of hiding them:

- There is no automated visual parity check. A human compares each page.
- The skill has not been run against a large real customer app yet. The first runs should be treated as trials, and findings fed back into this file.
- Multi-user write patterns, background threads and anything using `st.experimental_*` need manual design.
