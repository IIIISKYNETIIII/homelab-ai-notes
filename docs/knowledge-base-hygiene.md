# Keeping an AI-written notes vault usable (Obsidian)

A vault written mostly by agents grows fast. Our numbers and lessons:

- Before a clean-up it held **10,806 notes, 98 % orphaned** (9,103 of them in one folder of research threads). Hiding that folder from the graph (an app setting) and adding about 40 hub notes plus a general index linked from the main index took orphans from 1,462 to 58 of 1,594 visible notes. **Nothing was moved or deleted.**
- A "190 broken links" report was a **measurement error**: they were bash `[[ ... ]]` tests inside notes, not wiki-links. Check what your link counter actually counts.
- Retrieval: keyword search of titles found the target in about 10-12 % of 60 queries; hiding the clutter did not change that, because the lookup script truncated its output at 60 unranked lines. **Semantic search (a small local embedding model) found it 40 % of the time (12/30).** Ranking matters more than tidiness.
- The semantic-search service had been **down** (connection refused) without anyone noticing; it was a one-container fix (llama.cpp server, CPU only, 4 threads, 2 GB). Monitor the services your notes depend on.
- A memory rule that paid off: file a note the day the thing is created (source -> registry node -> screen), otherwise the registry drifts: ours had 71 nodes mostly three weeks old.
- Two-speed memory (fast journal while awake, consolidation at night) is the design we want to test next; the baseline to beat is the 40 % semantic retrieval.
