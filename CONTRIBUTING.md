# Contributing

Bug reports and ideas are welcome in the [issues](https://github.com/CodyRWhite/IntuneBaselines/issues). Please report security
problems [in private](SECURITY.md) instead.

## Changes

1. Make a branch for one topic, such as `feature/short-name`.
2. Keep each app in its own JSON file and in the [app list](IntuneBasline/Applications/readme.md). The files are
   UTF-16 encoded, so keep them that way.
3. Run the check: `python3 tools/check_repository.py`.
4. Open a pull request into `main`. Say what changes and how you tried it.

It can be merged when the checks pass and all comments are settled.

## What Never Gets Committed

Never commit tenant, app or group IDs of a real tenant, domains, account names or secrets. Take them out of an
export before you add it.
