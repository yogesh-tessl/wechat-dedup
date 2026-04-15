---
name: wechat-dedup
description: "Scans WeChat folders for duplicate PDF and Word documents using two-phase content fingerprinting (file size grouping + MD5 hash), quarantines duplicates for safe user review before deletion. Use when the user wants to find and clean up duplicate files in WeChat folders, deduplicate PDF or Word documents from WeChat, or free up storage occupied by WeChat duplicate downloads."
---

# WeChat Document Deduplicator

Scan WeChat file directories for duplicate documents (PDF, Word) using a two-phase content fingerprinting strategy inspired by [fclones](https://github.com/pkolaczk/fclones), then quarantine duplicates for safe user review.

## Workflow

1. **Scan** — Recursively walk WeChat document folders for `.pdf`, `.doc`, `.docx` files
2. **Fingerprint** — Group files by size first (fast O(n) pass), then compute MD5 hashes only for size-matched candidates (reduces disk I/O)
3. **Group** — Cluster files with identical fingerprints into duplicate groups
4. **Select keeper** — In each group, keep the file with the earliest creation time (`st_birthtime` on macOS)
5. **Preview & confirm** — Present the duplicate groups to the user with file names, sizes, and creation dates. **Wait for explicit user confirmation before proceeding**
6. **Quarantine** — Move confirmed duplicates to `~/微信重复文件_待删除/` (handles filename collisions with auto-incrementing suffixes)
7. **Report** — Generate a markdown report at `~/微信重复文件_待删除/去重报告.md` showing groups, space saved, and original file paths for recovery

## Usage

```bash
python3 dedup.py
```

Default WeChat scan paths on macOS:
- `~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files`
- `~/Library/Containers/com.tencent.xinWeChat/Data/Library/Application Support`

## Core Implementation

<!-- file: dedup.py -->

```python
def find_duplicates(documents: list) -> dict:
    """Two-phase duplicate detection (fclones strategy)."""
    # Phase 1: Group by file size — O(n), no disk I/O
    size_groups = defaultdict(list)
    for doc in documents:
        size_groups[doc.stat().st_size].append(doc)

    # Phase 2: Hash only size-matched candidates
    hash_groups = defaultdict(list)
    for size, files in size_groups.items():
        if len(files) < 2:
            continue
        for filepath in files:
            file_hash = get_file_hash(filepath)
            if file_hash:
                hash_groups[file_hash].append(filepath)

    return {h: files for h, files in hash_groups.items() if len(files) >= 2}
```

## Safety

- **No direct deletion** — Files are moved to a quarantine folder, never deleted
- **User confirmation required** — Duplicate list is shown and approval requested before any file moves
- **Original paths preserved** — The generated report records every file's original location for easy recovery
- **Collision-safe moves** — Filename conflicts in the quarantine folder are resolved with incrementing suffixes

## Error Handling

- Missing WeChat paths are silently skipped (the user may not have all paths configured)
- Unreadable files (permission errors, locked files) are skipped without crashing
- If the quarantine directory cannot be created, the script exits before moving any files
