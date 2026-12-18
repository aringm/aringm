# How Rasathane saves a briefing

[Av. Mehmet Arın Gülüm](profile.en.md) · [Türkçe](rasathane.md) · [Source code](https://github.com/aringm/rasathane-core)

Publishers sometimes revise a story after publication. If you reopen last week’s briefing, which text will you see? Rasathane keeps the compilation as it was when you saved it. Follow the stored link to compare the excerpt with the publisher’s current text.

## Try it

1. Select a source in **Akış**. In **Bülten seçenekleri**, choose the past week and set the limit to five items.
2. Review the matching items in the preview. **Bülten oluştur** selects sentences from text already loaded into the app. This step requires no language model.
3. Reopen the saved briefing with **Bülteni oku**. Compare an excerpt with the current version at the source link.

## Inside the application

```text
Electron interface
  └─ Restricted preload API → Electron main process
       └─ Local service
            ├─ SQLite and full-text search
            ├─ Source retrieval and optional web search
            └─ Job queue → Local analysis engine when needed
```

## Network connections

| Action | Data flow |
| --- | --- |
| Sign in | The desktop app verifies a Muhakeme account. Local features require no paid subscription. |
| Refresh sources | The app contacts the publisher and stores source records and content hashes on the device. |
| Create a briefing | The app saves the compilation, links and scope information in a local database. |
| Search the web in Araştır | If you enable web search, the current query goes to the selected provider. The app does not upload the entire archive or conversation history for the search. |

**Licensing.** AGPL-3.0-or-later covers the local core. The server code for managed services, trademark rights and third-party model licences are separate.

## Sources

[Briefing and research guide](https://github.com/aringm/rasathane-core/blob/main/docs/urun/BULTEN-ARASTIRMA.md) · [Architecture](https://github.com/aringm/rasathane-core/blob/main/docs/urun/MIMARI.md) · [Licence notices](https://github.com/aringm/rasathane-core/blob/main/NOTICE.md)
