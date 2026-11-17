## What you need

- Windows.
- The **Space Engineers 2 Mod SDK**, installed from Steam. Drydock finds it by asking Steam where its libraries are.
- [Python](https://www.python.org/downloads/) 3.11 or newer.

## 1. Install

```
git clone https://github.com/heft21/drydock-se2.git
cd drydock-se2
pip install -r requirements.txt
```

## 2. Check the install

```
python -m se2_mcp --selftest
```

Seven checks: it finds the SDK, builds the index, reads a real definition, then makes a mod in a temporary folder, writes into it and audits the result. If all seven pass, everything works.

## 3. The first run builds the search index

Drydock reads the SDK's ~50,000 definition files once and builds a search index of them. On the first run this takes **a couple of minutes**; lookups made before then say the index is not ready yet instead of hanging. After that it is instant, and it rebuilds itself when you add or remove a mod.

The index and settings live in `%LOCALAPPDATA%\se2-mcp`, not in the repository.

## Next

- [[MCP clients]], to connect it to your model.
