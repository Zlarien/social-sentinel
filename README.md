# Social Sentinel

A Python pipeline that collects social posts, keeps their opening lines in a local bank and drafts a new post, for content creators.

```console
$ python -m social_sentinel.main
...
[INFO] social_sentinel.storage.hook_bank: Added 10 new hooks out of 20 processed.
...
📈 Hook Bank Stats:
   Total Hooks: 10
   Unique Niches: 1
   Avg Niche Score: 10.0/10
...
📝 Generated Post (ready to publish):
🚀 The AI landscape is shifting faster than ever.
...
```

🇫🇷 Un pipeline Python qui collecte des posts, garde leurs accroches dans une base locale et rédige un brouillon de post ; par défaut il tourne sur des données inventées.

## Try it

Run from the folder above the clone: the code imports itself as `social_sentinel`, so keep that folder name.

```bash
git clone https://github.com/Zlarien/social-sentinel.git social_sentinel
pip install -r social_sentinel/requirements.txt
OPENAI_API_KEY=none python -m social_sentinel.main                  # Linux, macOS
```

```powershell
$env:OPENAI_API_KEY="none"; python -m social_sentinel.main          # Windows
```

The placeholder is needed: without any value the program stops at start. With `none`, no call goes to OpenAI and a keyword-based analysis is used.

## How it works

```mermaid
flowchart LR
  A[Mock data or Apify] --> B[Analysis: GPT-4o or keywords]
  B --> D[Duplicate filter]
  D --> C[(Hook bank: SQLite + JSON)]
  B --> E[Post draft]
  C --> F[Streamlit dashboard]
```

Read first: [main.py](main.py), [core/analyzer.py](core/analyzer.py), [storage/hook_bank.py](storage/hook_bank.py).
The dashboard is in [ui/dashboard.py](ui/dashboard.py).

## Tests

No automated tests.

## Limits

- The default data is invented: sample posts, their authors (`Demo Author 1` to `10`) and their engagement numbers.
- Without an OpenAI key the draft comes from a fixed template, including its figures, which are not measured.
- Real collection needs an Apify key and `USE_MOCK_DATA=false`; this path was not checked.
