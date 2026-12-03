# Reading Moodle with the logged-in session

Run in the page context of an already authenticated Moodle tab (the session cookie and `M.cfg.sesskey` do the auth;
no credentials are stored anywhere):

```js
const call = async (m, a) => {
  const r = await fetch(M.cfg.wwwroot + '/lib/ajax/service.php?sesskey=' + M.cfg.sesskey + '&info=' + m, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify([{ index: 0, methodname: m, args: a }])
  });
  return (await r.json())[0];
};

// Pending assignments in a 180-day window
const now = Math.floor(Date.now() / 1000);
await call('core_calendar_get_action_events_by_timesort', {
  timesortfrom: now - 60 * 86400,
  timesortto:   now + 120 * 86400,
  limitnum: 50,
  limittononsuspendedevents: true
});

// Enrolled courses (to detect new ones each semester)
await call('core_course_get_enrolled_courses_by_timeline_classification', { classification: 'inprogress' });
```

Course pages: `fetch('/course/view.php?id=<ID>')` and look for new sections and dates.
Grades: `/grade/report/overview/index.php`, `/grade/report/user/index.php?id=<ID>`.
