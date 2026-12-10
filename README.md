# Mindspace

A local-first Android AI chat app built with **Java** and **Material** (no Compose).
It chats with a configurable LLM, streams replies, supports web search via SearXNG,
image attachments, and a switchable theme. No accounts, no cloud service of its own
— the network is used only to talk to the LLM/search endpoints you configure.

## Features

- **AI chat** — streaming replies from a configurable endpoint (`Api.java`)
- **Web search tool** — optional SearXNG backend; answers can cite sources
- **Image attachments** — send photos with messages (`Attachments.java`)
- **Chats list** — RecyclerView-based chat history (`ChatsActivity.java`, `ChatStore.java`)
- **Theme switching** — forest / midnight / nordic schemes, persisted via `ThemeUtils`
- **Markdown-ish rendering** — list/code blocks via Markwon (`io.noties.markwon`)

## Requirements

| | Value |
|--|-------|
| **minSdk** | 26 |
| **targetSdk / compileSdk** | 34 |
| **Java** | JDK 17 |
| **Build** | Gradle (Kotlin DSL), AGP 8.x, Material 1.12 |

## Build

Builds run in **GitHub Actions** (`.github/workflows/build.yml`). On push, CI builds
and uploads the debug APK as a `debug-apk` artifact. There is no local Gradle run
on this machine — Java is unavailable and `sudo` is not accessible.

## Project layout

```
app/
├── build.gradle.kts
└── src/main/
    ├── AndroidManifest.xml
    ├── java/com/mindspace/app/
    │   ├── MainActivity.java      # entry point, theme, composer
    │   ├── ChatsActivity.java     # chat screen
    │   ├── Api.java               # LLM client (SSE streaming, tools)
    │   ├── ChatStore.java         # chat persistence
    │   ├── Message.java / MessageAdapter.java / Models.java
    │   ├── Attachments.java       # image attachments
    │   ├── ThemeUtils.java        # theme save/load
    │   └── ...
    └── res/
```

Docs: `TESTING_GUIDE_FINAL.md`, `VERIFICATION_SUMMARY.md`.

## License

Unlicensed / personal project. See the repository for source.
