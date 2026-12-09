# Table rows and image captions lose file permissions

Picture a fictional Indian bank's dispute assistant. A branch officer in Indore asks about a RuPay card chargeback, and the answer quotes a settlement row of Rs 18,500 and a scanned, signed dispute form that only the card operations team in Mumbai should see. The files were protected, but the pieces cut from them were not.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Branch officer sees a merchant settlement amount | Table was split into rows, rows have no tag | Copy the file's tag to every row |
| Customer's signed dispute form text appears in an answer | Scanned image was turned into a caption, caption has no tag | Tag the caption at ingest |
| Access check exists but data still leaks | Check runs after retrieval | Filter inside the search call |
| Documents are safe, tables are not | Tag was added only to text chunks | Tag every piece type |

## How it works

```mermaid
flowchart TD
    A["Read access group of source file"] --> B["Split into chunks, rows, captions"]
    B --> C["Copy the tag onto every piece"]
    C --> D["User asks a question"]
    D --> E["Search with user groups as filter"]
    E --> F["Only allowed pieces reach the model"]
```

Read tag > split > copy tag > search with filter > allowed pieces only.

## Why filter inside the search

- After retrieval, a blocked row has already been fetched and may sit in the model's context.
- A filter inside the query means blocked pieces are never returned.
- It also helps ranking: the top results are all pieces the user may see, not a list with holes.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Source tag | Access group read from the file | One truth for permissions |
| Piece tag | Same tag copied to chunk, row, caption | Pieces keep the permission |
| Query filter | User groups passed to the search | Blocked pieces never come back |
| Empty-user test | A user with no access gets nothing | Proves the filter works |

## Implementation

A tiny store where every piece carries a group, and the filter runs before ranking.

```python
# Toy in-memory store. Same idea works with any vector DB metadata filter.
FILE_GROUPS = {"rupay_chargeback_policy.pdf": "branch",
               "rupay_settlement_nov.xlsx": "card_ops",
               "dispute_form_scan.png": "card_ops"}

pieces = []

def ingest(file, kind, text):
    group = FILE_GROUPS[file]          # read tag from the source file
    pieces.append({"file": file, "kind": kind, "text": text, "group": group})

ingest("rupay_chargeback_policy.pdf", "text", "chargeback window is 120 days")
ingest("rupay_settlement_nov.xlsx", "row", "merchant 42 Indore chargeback settled Rs 18500")
ingest("dispute_form_scan.png", "caption", "signed dispute form for merchant 42 Indore")

def search(query, user_groups):
    allowed = [p for p in pieces if p["group"] in user_groups]  # filter first
    words = query.lower().split()
    scored = [(sum(w in p["text"] for w in words), p) for p in allowed]
    return [p["text"] for s, p in sorted(scored, key=lambda x: -x[0]) if s > 0]

print(search("chargeback merchant 42", {"branch"}))    # policy only
print(search("chargeback merchant 42", {"card_ops"}))  # row and caption
print(search("chargeback merchant 42", set()))         # must be []
```

- Do the tagging in the ingest step, once, for every piece type.
- In a real vector DB, pass the groups as a metadata filter in the query call.
- Keep the last test in your suite. It must always return an empty list.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Tag at ingest | Pieces carry permission wherever they go | Re-ingest when a file's access changes |
| Filter in the query | Blocked data never fetched | Needs a DB that supports metadata filters |
| Tag every row | No gaps for tables | More metadata stored |

## When to use it (and when not to)

- Use it when one search covers text, tables and images.
- Use it when different teams may see different files.
- Skip it for a public knowledge base where everyone sees everything.
- Skip it if each team already has its own separate index.

## Checklist

- [ ] Every source file has an access group
- [ ] Text chunks, table rows and image captions all carry the tag
- [ ] The tag is copied at ingest, not looked up later
- [ ] The search call takes the user's groups as a filter
- [ ] A user with no access gets an empty context
- [ ] Access changes trigger a re-tag

## My takeaway

Permission lives on the file, but search works on pieces, so every piece needs its own tag. Filter inside the query, and test with a user who should see nothing.
