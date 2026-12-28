# Files

- [Gemini chat agent and tool calling](chat-agent.md) - How the Chat page, ChatAgent, system prompt and eight function-calling tools turn natural-language questions into OSPI data lookups, with the tool-loop sequence, session context injection, failure behavior and recipes for adding or changing tools.
- [New school-year refresh](new-school-year-refresh.md) - Cross-system procedure for adding a new OSPI school year to WA School Compare - the dataset IDs, year literals, grade and group aliases, benchmark map, prompts, tests and docs that must change together, the silent-failure risks, and what cannot be verified from readable source.
- [Streamlit pages and chart helpers](streamlit-pages.md) - Behavior of the home, Comparison, Explorer and Correlations Streamlit pages and the shared Plotly chart functions in src/viz/charts.py, including session state keys, URL query param contracts, lazy loading, district-only spending and known stale text.
