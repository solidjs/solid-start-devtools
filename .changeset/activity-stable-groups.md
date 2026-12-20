---
'@solidjs/start-devtools': patch
---

Activity rows no longer jump as they age. The list groups rows by the 10-second span of the clock they ended in, so a heading no longer appears and disappears between two rows as they pass the 5s, 10s and 20s marks. Each heading shows the age of the newest row in its group.
