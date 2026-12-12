 IPT 2 Week 3 Lab — Mini User Directory
Name: Mawiit jayson
Section: BSIT 3-B

Part 3 Test Results
| Test | Status shown | Result |
|---|---|---|
| Wrong URL (/userz) | 404 | Friendly error message shown ✔ |
| No internet | 0 | Friendly error message shown ✔ |
| posts.php?userId=999 | 200, empty list | "This user has no posts." ✔ |
| posts.php (no userId) | — | "No user selected" + link back ✔ |

Screenshots
- users.php with Company column and links — `screenshots/users.png`
- posts.php?userId=1 — `screenshots/posts1.png`
- posts.php?userId=999 — `screenshots/posts999.png`
- newpost.php after successful POST (201) — `screenshots/newpost.png`
- Friendly error message — `screenshots/error.png`