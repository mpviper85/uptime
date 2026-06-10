# uptime

Checks https://myofascialpain.com every 15 minutes: the page must respond
2xx/3xx AND contain the site's content marker ("myofascial") — a bare status
check is blind to hosting resets that serve a 200 placeholder page.

If the check fails, the workflow fails and GitHub emails the repo owner.
Silence = healthy.

This lives in its own PUBLIC repo because public repos get free unlimited
GitHub Actions minutes (a 15-min cron in a private repo would cost ~2,880
billed minutes/month).

Notes:
- If GitHub disables the schedule after 60 days of repo inactivity, re-enable
  it from the Actions tab.
- To pause alerts during planned maintenance: Actions tab → uptime → "..." →
  Disable workflow. Re-enable afterwards.
