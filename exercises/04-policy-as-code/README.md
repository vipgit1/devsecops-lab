# Exercise 4: Policy as code

**Goal:** keep every accepted risk in a reviewed file, and let the pipeline reject exceptions that are incomplete, too long-lived, or expired.

**Time:** about 30 minutes. Do it in your `lab-test` fork or a copy of it.

## Why this matters

A `.snyk` file can hide a finding forever. Policy as code makes each exception carry an owner, a reason and an expiry date, and makes a check fail when one of those is missing or out of date. Because the policy is a file in the repo, every change is a reviewed pull request.

## What you get

The `starter/` folder has:

- `policy/exceptions.json`: the source of truth. Each entry has `id`, `reason`, `owner` and `expires`.
- `policy/check_exceptions.py`: the checker. It uses only the Python standard library.
- `.snyk`: the file Snyk reads. Every id in the policy must also be here.

## Steps

1. Copy `starter/` into the root of your `lab-test` repo. Keep the folder structure.
2. Run the checker with the good policy:
   ```
   python3 policy/check_exceptions.py
   ```
   You should see `Policy passed: 1 exception(s) checked.`
3. Break the policy on purpose. Change `expires` to a date in the past, then run the checker again. Note the exact message.
4. Restore the date. Now remove the `owner` field and run it again. Note the message.
5. Restore it. Add a second exception with `"id": "SNYK-JS-NOPE"` and a 15-character reason. Run it. You should see two violations: short reason, and not in `.snyk`. Then fix both.
6. Commit the policy, open a pull request, and read the changed files.

## Check your work

- [ ] The checker passes on the good policy.
- [ ] You triggered and fixed at least three different violations.
- [ ] Every id in `policy/exceptions.json` is also in `.snyk`.
- [ ] Your pull request changes `policy/exceptions.json` and `.snyk` together.

## Questions

1. Why should `reason` and `owner` be required, even though Snyk does not need them?
2. Why is a 90-day limit better than a long expiry date? What would you do when an exception expires?
3. The checker checks that each id is in `.snyk`, but not that the vulnerability is really fixed. What would you need to check that?
4. If someone edits `.snyk` directly, the checker may still pass. What control stops that, and where would you set it?

## Notes for the instructor

- The checker runs locally or in a pipeline step. Wiring it into the `security` workflow is a template change we have not made yet. Until then, it is a manual check.
- The two files must match by hand. Generating `.snyk` from `exceptions.json` would remove that step, and is a sensible next improvement.
- The reason rule (20 characters) is a minimum, not a quality check. A reviewer still judges the reason.
- The ruleset with **Require review from Code Owners** (see CODEOWNERS for `.snyk` in the main project) is what stops a single person from editing the policy alone.
