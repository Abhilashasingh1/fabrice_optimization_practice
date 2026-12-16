Part	Screenshot	One line to write
1. Before	History with 8 WRITE commits, numFiles = 1 each	"I created 8 tiny files by appending 8 times."
2. Surprise	numFiles = 8 after OPTIMIZE, with no OPTIMIZE row in history	"I ran OPTIMIZE, but nothing changed."
3. Why	Fast Optimize explanation	"Fabric Fast Optimize skips groups of files that are too small or too few to be worth compacting."
4. Fix	Output after turning Fast Optimize off, with an OPTIMIZE row and smaller numFiles	"After turning it off for this session, OPTIMIZE compacted 8 files into 1."
What I learned: OPTIMIZE does not always compact. In Fabric, Fast Optimize checks if a group of small files is worth merging. On a tiny table (8 files, 37 KB) it skipped. Real tables with many files and more data compact normally.
