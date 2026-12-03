---
name: moodle-login-expired
description: When the Moodle session expires, open the login page and WAIT for the user; never type a password
metadata:
  type: feedback
---

When the Moodle session is gone, open the login page in the visible browser pane, notify the user, do calendar and e-mail meanwhile,
then **wait until they log in** and only then scan and deliver the briefing. Never type the password or try to log in for them.

**Why:** an earlier version delivered "log in and call me later" and the Moodle went unscanned for days.
**How to apply:** applies to every session, including the scheduled task. Poll the session at spaced intervals, not in a tight loop.
