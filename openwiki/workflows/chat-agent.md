---
type: Workflow
title: Gemini chat agent and tool calling
description: How the Chat page, ChatAgent, system prompt and eight function-calling tools turn natural-language questions into OSPI data lookups, with the tool-loop sequence, session context injection, failure behavior and recipes for adding or changing tools.
tags: [gemini, function-calling, chat, llm]
openwiki:
  roles: [workflow, integration]
  change_kinds: [llm-tools, public-api, prompt]
  source_paths: [src/chat/agent.py, src/chat/tools.py, src/chat/prompts.py, src/chat/__init__.py, pages/3_chat.py, config/settings.py]
  symbols: [ChatAgent, ChatAgent.chat, ChatAgent.get_response, TOOL_SCHEMAS, AVAILABLE_TOOLS, GEMINI_TOOLS, execute_tool, _convert_to_gemini_declaration, SYSTEM_PROMPT, TOOL_DESCRIPTIONS, _build_page_context]
  test_paths: [tests/test_tools.py]
  invariants:
    - Tool names in TOOL_SCHEMAS must match the branches in execute_tool.
    - Only the first function call per model turn is executed.
    - Spending tools take district codes only.
  validation_commands: ["pytest tests/test_tools.py -q"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:14:53.212Z
sources:
  - id: openwiki-source-9c5fc04f7e107f028c450dc9
    resource: repo://config/settings.py
  - id: openwiki-source-6640e067252304b63d1016b7
    resource: repo://pages/3_chat.py
  - id: openwiki-source-382ddcd407d3a48dec9aec22
    resource: repo://src/chat/__init__.py
  - id: openwiki-source-4a0d984fddb3179a226812cf
    resource: repo://src/chat/agent.py
  - id: openwiki-source-08bfe1720e575ccaefec929d
    resource: repo://src/chat/prompts.py
  - id: openwiki-source-90d95d5c334bf37ccc2f78ee
    resource: repo://src/chat/tools.py
  - id: openwiki-source-329d3340727cbc5339354e77
    resource: repo://tests/test_tools.py
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:14:53.212Z" }
---

# Gemini chat agent and tool calling

The Chat page lets users ask questions in plain language. A `ChatAgent` (Google `google-genai` SDK) gives Gemini eight function declarations built from `TOOL_SCHEMAS`. Gemini decides which data to fetch, `execute_tool` runs the matching lookup through the `get_client()` client that the other pages also use, and the formatted markdown goes back to the model, which writes the final answer.

## Sequence

```mermaid
sequenceDiagram
  participant U as User
  participant P as pages/3_chat.py
  participant A as ChatAgent.chat
  participant G as Gemini
  participant T as execute_tool
  participant C as OSPIClient or combined
  U->>P: prompt
  P->>P: _build_page_context()
  P->>A: chat(prompt, history, context)
  A->>G: chats.create(history), send_message(prompt)
  loop while response has function_calls
    G-->>A: first function_call only
    A-->>P: yield Fetching data marker
    A->>T: execute_tool(name, args)
    T->>C: client method or get_all_district_data
    C-->>T: models or DataFrame
    T-->>A: markdown string
    A->>G: send_message(function response)
  end
  G-->>A: text
  A-->>P: yield response.text when non-empty
```

*One user turn. The loop repeats for each model response that carries a function call. The page appends every yielded chunk to a placeholder with a cursor.*

## Components

- **`pages/3_chat.py`**: checks `Settings.has_google_key` first. When the key is missing it shows an error and an info link to the AI Studio key page, then returns before any agent is built. Otherwise it keeps `messages` and one `ChatAgent` in `st.session_state`, so the agent is created once per browser session. Each turn it rebuilds history from `messages` without the current prompt. "Clear Chat History" empties `messages` and reruns; the cached agent is kept.
- **`_build_page_context()`**: returns `[SESSION CONTEXT] ... [END CONTEXT]` built from two sources. The first is the entity names in `st.session_state.selected_entities` (written by the [Comparison page](streamlit-pages.md)). The second is the Explorer's `type`, `id` and `year` query params, which the Explorer writes. It returns an empty string when neither source is set.
- **`ChatAgent`** (`src/chat/agent.py`): the constructor creates the `genai` client and reads the model name, max output tokens and temperature from [`Settings`](../domain/dataset-vocabulary.md#settings-and-secrets). `chat()` is the only streaming entry point. `get_response()` joins the same generator into one string, but the page does not call it.
- **`SYSTEM_PROMPT`** (`src/chat/prompts.py`): lists seven capabilities (school and district search, assessment, demographics, graduation, staffing, per-pupil spending, and cross-district correlation). It states that spending data is district-level only, gives the spending years as 2014-15 through 2024-25, and sets rules to search first, flag suppressed rows with `*`, name the school year, and avoid predictions. A "cannot" list follows. The prompt's data-year line also lists 2021-22 through 2024-25 as current, which varies by metric.
- **`TOOL_DESCRIPTIONS`** (same file): a dict of short descriptions that nothing imports or reads. The model sees only the descriptions in `TOOL_SCHEMAS`, so editing this dict changes nothing at runtime.
- **Tools** (`src/chat/tools.py`): `TOOL_SCHEMAS` is the single source of truth. `_convert_to_gemini_declaration` maps each entry's `input_schema` to `parameters_json_schema`, and `GEMINI_TOOLS` wraps all declarations in one `types.Tool` at import time. `AVAILABLE_TOOLS` is an alias of `TOOL_SCHEMAS`, and `src/chat/__init__.py` re-exports it with `ChatAgent`. `execute_tool(tool_name, tool_input)` is an if/elif chain that returns markdown strings.

### Tool table

| Tool | Client call | Key behavior |
|---|---|---|
| `search_schools`, `search_districts` | `client.search_*(query, limit=10)` | lists codes the model then passes on |
| `get_assessment_data` | `client.get_assessment_data` | defaults 2023-24, All Students, All Grades; `subject` enum `ELA`/`Math`/`Science` (Science covers WCAS) and omitted means all subjects; normalizes grade via `grade_code`; flags suppressed rows |
| `get_demographics` | `get_demographics` | default 2024-25; Race/Ethnicity rows plus three program groups (Students with Disabilities, English Language Learners, Low-Income) |
| `get_graduation_data` | `get_graduation_data` | default 2023-24; only `All Students` rows |
| `get_staffing_data` | `get_staffing_data` | default 2023-24; uses the first result row only |
| `get_spending_data` | `get_spending_data(district_code, "YY-YY")`, optional `get_spending_trend`, `get_spending_by_category` | district only; default `24-25`; output prints the year as `20{year}` |
| `analyze_correlation` | `combined.get_all_district_data` | numpy corrcoef, polyfit R², strength wording, top 5 by y metric, optional highlight; needs at least 3 districts with both metrics |

`execute_tool` obtains the client with `get_client()` on every call, including for unknown names. `analyze_correlation` imports `src.data.combined` and `numpy` lazily inside its branch. Its `x_metric` and `y_metric` enums each list the same 19 metric keys. The data layer (`src/data/`, excluded from this wiki) is not inspected here, so the requirement that these keys match its metric registry is an unverified maintenance rule.

## Tool loop and session context

On each user turn, `ChatAgent.chat` does the following:

1. If `context` is non-empty, it builds a new `GenerateContentConfig` whose system instruction is `SYSTEM_PROMPT`, a blank line, and the context. Otherwise it uses the config built in the constructor. The context is never stored in the agent, so it applies to one turn only.
2. It maps history entries to `Content` objects. The role `user` stays `user`, and any other role becomes `model`. It then creates a fresh `chats.create(...)` session with that history. The agent keeps no conversation state between turns, so the page's `messages` list is the only memory.
3. It sends the prompt and then loops while the response has function calls. Only `response.function_calls[0]` is used. Each iteration yields the `*Fetching data...*` marker, runs `execute_tool`, and sends the result back as `Part.from_function_response` with `{"result": <markdown>}`. Other function calls in the same response are neither executed nor answered.
4. When a response has no function calls, the loop yields `response.text` if it is non-empty and stops. The loop has no iteration cap, so the model can keep requesting tools until it stops.

The marker text is yielded into the page's streamed text, so `full_response` and the stored assistant message include it.

## Failure behavior

- **No key**: the page checks only that `GOOGLE_API_KEY` is set (`has_google_key`). It shows a fixed message and returns before any agent is built. It never displays or records key values.
- **Errors during a turn**: the page catches any exception raised while iterating `agent.chat(...)` and replaces the streamed text with `Sorry, I encountered an error: <exception text>`. That text is saved as the assistant message, so it appears in later turns' history.
- **Errors outside the catch**: `ChatAgent()` construction and `_build_page_context()` run outside that `try`. An exception there surfaces through Streamlit's own error display, not the chat message.
- **Tool errors**: `execute_tool` has no `try`. A missing required argument (for example a `KeyError` on `organization_id`) or a client exception propagates out of `chat`, and the page's catch shows it. An unknown tool name is different: `execute_tool` returns `Unknown tool: <name>` as text, and the model receives that as the tool result.
- **Empty results**: tools return "No ... found" text, which is a normal result the model then reports. Suppressed rows are marked `(suppressed*)` with the privacy note, following the [suppression rules](../concepts/data-suppression-and-missing-values.md).

## Extension recipes

**Add a tool**: (1) append a schema to `TOOL_SCHEMAS`; (2) add an `elif tool_name == ...` branch in `execute_tool` that returns a string; (3) mention it in the `SYSTEM_PROMPT` capabilities list (optionally also `TOOL_DESCRIPTIONS`, which has no runtime effect); (4) update `tests/test_tools.py`: `test_expected_tool_count` hardcodes 8, `test_tool_names` lists the names, and add a mocked-client result test that patches `src.chat.tools.get_client`. `GEMINI_TOOLS` and `AVAILABLE_TOOLS` are derived from `TOOL_SCHEMAS` at import, so no other registration is needed. No bundled or generated copy of the tool list exists.

**Add or rename a correlation metric**: update both `x_metric` and `y_metric` enums in the schema together, and keep them aligned with the data layer's metric keys (see [Streamlit pages](streamlit-pages.md#change-navigation) for the page side).

**Change model or temperature**: edit `Settings` only. The current defaults are `gemini-3-flash-preview`, 4096 max output tokens and temperature 0.3. `ChatAgent.__init__` reads them when the agent is created, so an existing browser session keeps its agent until it is rebuilt.

**Change vocabulary** (grades, groups): keep schema descriptions in sync with [Dataset vocabulary](../domain/dataset-vocabulary.md). The `grade_level` enum holds the literal codes, and `grade_code` converts display labels back to codes before querying.

**Non-goals**: provider switching (the Anthropic and OpenAI keys in `Settings` are reserved and unused by the chat), and school-level spending.

## Validation

`pytest tests/test_tools.py -q` covers schema shape and tool count (`TestToolSchemas`: `test_expected_tool_count` asserts 8, and `test_tool_names`), Gemini conversion with the enum preserved (`TestGeminiToolConversion`), and each tool's formatting with a mocked client (`TestExecuteTool`: no-results, results, suppressed and trend cases, plus `test_unknown_tool`). The `analyze_correlation` branch has no formatting test. No test exercises `ChatAgent.chat` or the Chat page. Exercising Gemini needs a real `GOOGLE_API_KEY`, so loop changes in `agent.py` need a manual check.
