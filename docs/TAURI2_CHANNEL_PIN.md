# Tauri 2 Channel alignment (NEAR / P1)

utah-framework today uses wry/tao directly. Golden Master upgrade path:

1. Prefer Tauri 2 `tauri::ipc::Channel` for streaming local Ollama tokens.
2. Compile-time capability ACLs (`RuntimeAuthority`).
3. Rotating invoke keys; WebView-bound getrandom response IDs (see SECURITY.md / GHSA-w28w-mhc8-qvjv).

Do not index channel responses with monotonic counters.
