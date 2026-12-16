# Fabric Lakehouse Table Optimization (DP-700 practice)

Small hands-on project: what OPTIMIZE does on a Delta table in Microsoft Fabric.

## What I did
1. Created a table with 8 tiny files (8 appends).
2. Ran OPTIMIZE. Nothing changed (still 8 files).
3. Found the reason: Fabric Fast Optimize skips groups of files that are too small or too few.
4. Turned it off for the session, ran OPTIMIZE again: 8 files became 1.

## Screenshots
- 01 Before: 8 WRITE commits, 1 file each
- 02 OPTIMIZE ran but file count stayed at 8
- 03 After: OPTIMIZE row in history, numFiles = 1

## What I learned
- OPTIMIZE merges small files. VACUUM deletes old unreferenced files.
- OPTIMIZE adds a new version, history is kept.
- Fast Optimize can skip tiny tables.

Tools: Fabric Lakehouse, PySpark notebook, Delta Lake.
