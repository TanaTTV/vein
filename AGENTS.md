# Working on vein

- Language: Blood 0.0.28. Run `blood guide` for the language and `blood guide std` for the library.
- Before you finish: `blood check`, `blood test`, `blood lint`.
- Tests must never contact a real site. Use the `Fake` engine in `fetch_tests.blood`.

| File | Job |
|---|---|
| `text.blood` | Links, timestamps, caption parsing. Pure code |
| `gate.blood` | Pacing and block rules. Pure code |
| `store.blood` | Files under `VEIN_HOME` |
| `engine.blood` | The only place that starts yt-dlp for a request |
| `fetch.blood` | Search, read and save. Every request goes through `ask` |
| `main.blood` | Commands and output |

Rules to keep:

- Every request goes through `ask`, so pacing and block checks always apply.
- No proxies, cookies or bot-check workarounds. When a site refuses, stop and wait.
- Put user input after `--` in yt-dlp arguments, and check it first.
- JSON fields and error codes are a promise to agents. Add fields freely; to change or remove one, raise the version in `schema`.
