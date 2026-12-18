# sfs-clock

The Self Study platform's scheduler clock. A scheduled GitHub Actions workflow
that asks the operator console to look at its schedule (`POST
/github-ops/api/clock/`). Public on purpose: Actions minutes are only billed for
private repositories, so this clock is free. It holds no code and no data; the
console URL and a narrow tick token are repository secrets.

Written by `selfstudyops/provision_pool.py`. Do not edit by hand.
