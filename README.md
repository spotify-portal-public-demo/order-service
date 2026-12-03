## Test fixture: topic ambiguity

Repository topics: `system-payments`, `system-billing` (two matching topics).

Expected: enricher picks the FIRST matching topic in repository order and infers that system at HIGH confidence, noting the ambiguity in the reason ("also matched ..."). This fixture covers the ambiguity branch of the topics strategy.