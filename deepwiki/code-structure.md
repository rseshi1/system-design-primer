# Code Structure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/system-design-primer`](https://github.com/rseshi1/system-design-primer)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:18 UTC

## Directory layout

```text
system-design-primer/
  .gitattributes
  .github/
    PULL_REQUEST_TEMPLATE.md
  .gitignore
  CONTRIBUTING.md
  LICENSE.txt
  README-ja.md
  README-zh-Hans.md
  README-zh-TW.md
  README.md
  TRANSLATIONS.md
  epub-metadata.yaml
  generate-epub.sh
  images/
    0vBc0hN.png
    4edXG0T.png
    4j99mhe.png
    54GYsSx.png
    5KeocQs.jpg
    C9ioGtn.png
    IOyLj4i.jpg
    JdAsdvG.jpg
    MzExP06.png
    ONjORqk.png
    OfVllex.png
    Q6z24La.png
    TcUo2fw.png
    U3qV33e.png
    V5q57vU.png
    Xkm5CXz.png
    b4YtAEN.png
    bWxPtQA.png
    bgLMI2u.png
    cdCv5g7.png
    fNcl65g.png
    h81n9iK.png
    h9TAuGI.jpg
    iF4Mkb5.png
    jj3A5N8.png
    jrUBAF7.png
    krAHLGg.png
    kxtjqgE.png
    n16iOGk.png
    n41Azff.png
    rgSrvjG.png
    wU8x5Id.png
    wXGqG5f.png
    yB5SYwm.png
    yzDrJtA.jpg
    zdCAkB3.png
  resources/
    flash_cards/
      OO Design.apkg
      System Design Exercises.apkg
      System Design.apkg
    study_guide.graffle
    study_guide.png
  solutions/
    object_oriented_design/
      call_center/
        __init__.py
        call_center.ipynb
        call_center.py
      deck_of_cards/
        __init__.py
        deck_of_cards.ipynb
        deck_of_cards.py
      hash_table/
        __init__.py
        hash_map.ipynb
        hash_map.py
      lru_cache/
        __init__.py
        lru_cache.ipynb
        lru_cache.py
      online_chat/
        __init__.py
        online_chat.ipynb
        online_chat.py
      parking_lot/
        __init__.py
        parking_lot.ipynb
        parking_lot.py
    system_design/
      mint/
        README-zh-Hans.md
        README.md
        __init__.py
        mint.graffle
        mint.png
        mint_basic.graffle
        mint_basic.png
        mint_mapreduce.py
        mint_snippets.py
      pastebin/
        README-zh-Hans.md
        README.md
        __init__.py
        pastebin.graffle
        pastebin.png
        pastebin.py
        pastebin_basic.graffle
        pastebin_basic.png
      query_cache/
        README-zh-Hans.md
        README.md
        __init__.py
        query_cache.graffle
        query_cache.png
        query_cache_basic.graffle
        query_cache_basic.png
        query_cache_snippets.py
      sales_rank/
        README-zh-Hans.md
        README.md
        __init__.py
        sales_rank.graffle
        sales_rank.png
        sales_rank_basic.graffle
        sales_rank_basic.png
  … (41 more entries)
```

## File type distribution

| Extension | Files | Lines |
| --- | --- | --- |
| .png | 54 | 0 |
| .py | 26 | 1062 |
| .md | 23 | 13162 |
| .graffle | 17 | 0 |
| .ipynb | 6 | 1038 |
| .jpg | 5 | 0 |
| .apkg | 3 | 0 |
| (none) | 2 | 0 |
| .sh | 1 | 54 |
| .yaml | 1 | 3 |
| .txt | 1 | 9 |

## Entry points

_No conventional entry point (main/app/index/server) detected. This may be a library, a notebook collection, or a documentation repo._

## Largest files

| File | Size |
| --- | --- |
| `images/Xkm5CXz.png` | 2 MB |
| `images/zdCAkB3.png` | 1 MB |
| `images/b4YtAEN.png` | 543 KB |
| `images/TcUo2fw.png` | 482 KB |
| `solutions/system_design/twitter/twitter.png` | 335 KB |
| `images/jrUBAF7.png` | 334 KB |
| `solutions/system_design/scaling_aws/scaling_aws_7.png` | 316 KB |
| `images/jj3A5N8.png` | 315 KB |
| `solutions/system_design/mint/mint.png` | 290 KB |
| `images/V5q57vU.png` | 290 KB |
| `solutions/system_design/scaling_aws/scaling_aws.png` | 280 KB |
| `images/U3qV33e.png` | 249 KB |
| `images/C9ioGtn.png` | 243 KB |
| `solutions/system_design/sales_rank/sales_rank.png` | 213 KB |
| `images/MzExP06.png` | 212 KB |

## Core modules

- `generate-epub.sh`
- `solutions/object_oriented_design/call_center/__init__.py`
- `solutions/object_oriented_design/call_center/call_center.ipynb`
- `solutions/object_oriented_design/call_center/call_center.py`
- `solutions/object_oriented_design/deck_of_cards/__init__.py`
- `solutions/object_oriented_design/deck_of_cards/deck_of_cards.ipynb`
- `solutions/object_oriented_design/deck_of_cards/deck_of_cards.py`
- `solutions/object_oriented_design/hash_table/__init__.py`
- `solutions/object_oriented_design/hash_table/hash_map.ipynb`
- `solutions/object_oriented_design/hash_table/hash_map.py`
- `solutions/object_oriented_design/lru_cache/__init__.py`
- `solutions/object_oriented_design/lru_cache/lru_cache.ipynb`
- `solutions/object_oriented_design/lru_cache/lru_cache.py`
- `solutions/object_oriented_design/online_chat/__init__.py`
- `solutions/object_oriented_design/online_chat/online_chat.ipynb`
- `solutions/object_oriented_design/online_chat/online_chat.py`
- `solutions/object_oriented_design/parking_lot/__init__.py`
- `solutions/object_oriented_design/parking_lot/parking_lot.ipynb`
- `solutions/object_oriented_design/parking_lot/parking_lot.py`
- `solutions/system_design/mint/__init__.py`
- `solutions/system_design/mint/mint_mapreduce.py`
- `solutions/system_design/mint/mint_snippets.py`
- `solutions/system_design/pastebin/__init__.py`
- `solutions/system_design/pastebin/pastebin.py`
- `solutions/system_design/query_cache/__init__.py`
- `solutions/system_design/query_cache/query_cache_snippets.py`
- `solutions/system_design/sales_rank/__init__.py`
- `solutions/system_design/sales_rank/sales_rank_mapreduce.py`
- `solutions/system_design/social_graph/__init__.py`
- `solutions/system_design/social_graph/social_graph_snippets.py`
