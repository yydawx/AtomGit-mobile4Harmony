# E2E Verification Log

Run date: 2026-12-04. Scope: Todo workbench, pull request copy, and the localized UI on
the `feature/todo-foundation` working tree.

## Environment

- macOS (arm64) workstation.
- DevEco Studio bundled toolchain:
  `DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk`.
- `Pura 90` emulator, HarmonyOS 6.1.1 (API 24), connected as `127.0.0.1:5555`.
- Unsigned debug test HAP installed with the bundled `hdc`; the emulator accepts it.

## Commands

Local unit and contract tests:

```bash
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw \
--mode module -p module=entry@default -p product=default test --no-daemon
```

Device test HAP:

```bash
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw \
--mode module -p module=entry@ohosTest -p product=default assembleHap --no-daemon

# Bundle: -b com.atomgit.mobile, module: -m entry_test
/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc \
  shell aa test -b com.atomgit.mobile -m entry_test \
  -s unittest OpenHarmonyTestRunner -s timeout 90000 -w 120
```

## Results

| Round | Suite | Tests | Failure | Error | Duration |
| --- | --- | --- | --- | --- | --- |
| Unit 1 | local unit and contract | 268 | 2 cases | 0 | not recorded |
| Unit 2 (after fixes) | local unit and contract | 268 | 0 | 0 | ~4 s |
| E2E 1 | baseline device suite | 2 | 0 | 0 | 30.4 s |
| E2E 2 | baseline device suite | 2 | 0 | 0 | not recorded |
| E2E 3 | baseline device suite | 2 | 0 | 0 | not recorded |
| E2E 4 | extended device suite | 2 | 0 | 0 | not recorded |
| E2E 5 | extended device suite | 2 | 0 | 0 | 36.8 s |
| E2E 6 | extended device suite | 2 | 0 | 0 | 36.9 s |

The hvigor wrapper prints `BUILD SUCCESSFUL` even when a Hypium case fails; read
`entry/.test/default/intermediates/test/coverage_data/test_result.txt` for the actual
`Tests run / Failure / Error` summary.

## Device E2E coverage

The combined UI flow now verifies:

1. Production Login page accepts a token through the production `SessionStore`.
2. Activity page opens and renders personal and project activity.
3. Todo entry page opens both worklists.
4. Issues worklist shows assigned and owned-project rows.
5. Repository-discovery retry recovers an incomplete page and clears the warning.
6. Owned-project continuation past a page that only contains excluded self-authored rows.
7. Empty-list partial-failure retry recovers rows without leaving the retry banner.
8. Filter sheet opens from the worklist menu; `你的项目` projects to the owned row and hides
   the assigned row; `交给你` projects back; `全部` restores both rows.
9. Pull Requests worklist shows assigned and owned-project rows.
10. Filtering Pull Requests to `待我评审` shows the filtered empty state and hides rows;
    restoring `全部` brings the rows back.

## Live functional E2E: real approve and merge (2026-12-04)

Unlike the fake harness above, this run drives the production HAP against real AtomGit
data and verifies the server state after each write.

- Identities: `Rourou2285` (approver; keychain `atomgit-mobile-e2e-pat`) and
  `2401_83776498` (author; keychain `atomgit-mobile-e2e-pat-2`). Tokens are read from the
  keychain at runtime and are never printed or stored in the repository.
- Repo: `Rourou2285/atomgit-mobile4harmony-test`. The policy was switched for the run to
  `approval_required_reviewers_enable=false`, `approval_required_reviewers=0`,
  `approval_required_approvers=1` (the previous reviewers=1/approvers=0 policy was backed
  up first). Reviewer approval is web-only in the public API, so the approver gate is the
  only mobile-unlockable path to Merge.
- Pull requests were created through the API: a branch and contents commit as
  `2401_83776498`, then a PR into `main` with `Rourou2285` as assignee (`accept=false`).
- Driver: `scripts/e2e/live_pr_e2e.py` (hdc + uitest) logs in with the approver PAT,
  filters Pull Requests to To approve, opens the row, taps Approve, confirms the sheet,
  waits for `assignees[].accept=true`, then taps Merge, confirms, and waits for
  `state=merged` plus the merged UI copy.

| Round | PR | Approve readback | Merge readback | UI state |
| --- | --- | --- | --- | --- |
| 1 | #9 | `accept=true` | `state=merged` | merged copy shown |
| 2 | #10 | `accept=true` | `state=merged` | merged copy shown |
| 3 | #11 | `accept=true` | `state=merged` | merged copy shown |

The server can report `merged: null` together with `state: "merged"`; the driver accepts
either. The Policy was left at approvers=1/reviewers=0 after the run; restore
reviewers=1/approvers=0 with `PUT /repos/{owner}/{repo}/pull_request_settings` when the
live suite is no longer needed.

## Live approval and merge gate matrix (2026-12-04)

`scripts/e2e/live_pr_matrix.py` extends the live driver into a scenario matrix. Each
scenario sets the test-repo policy, prepares a pull request through the API, restarts the
production app, signs in with the required identity, and asserts both the UI state and the
server state. All scenarios passed:

| Scenario | Setup | Verified |
| --- | --- | --- |
| merge method `merge` | 0 approvers/reviewers, base-repo PR | Merge available without Approve; merged |
| merge method `ff` | same | merged |
| merge method `rebase_merge` | same | merged |
| stale branch with `ff` | fork branch behind base | Approve accepted; `non_ff_passed=false`; no Merge |
| reviewer gate | 1 reviewer required, 0 approvers | Approve accepted; `approval_reviewers_required_passed=false`; no Merge |
| two approvers | 2 approvers required, one accepted | `approval_approvers_required_passed=false`; no Merge |
| non-assignee | approver required, viewer not assignee | Approve disabled; no sheet; server unchanged |
| author | viewer is the PR author | Approve disabled; no sheet |
| head changed after review | new commit before Approve | server keeps `accept=false`; head-mismatch message shown |
| closed PR | PR closed while the page is open | preflight rejects the approval; closed-state message shown |
| draft PR | draft created through the API | Approve accepted; `work_in_progress_passed=false`; no Merge |
| tester gate | 1 tester required, pending | `approval_testers_required_passed=false`; no Merge |
| self merge disabled | `disable_merge_by_self=true`, own PR | `merge_by_self_passed=false`; no Merge |

The policy at the end of the run is approvers=1, reviewers=0, testers=0,
`merge_method=merge`, self-merge allowed. Pull requests created by the matrix were closed;
the 2026-12-02 reviewer-era pull requests (#6-#8) were left untouched.

Reviewer approval (`approval_reviewers.accept_status`) is web-only in the public API, so the
reviewer gate can only be exercised as a blocked path from the mobile client.

## Not covered on device

- Pull request detail page, tabs, approve/merge buttons, and confirmation sheets are not
  mounted in the device harness. Their logic is covered by repository, action-model, and
  store unit tests; layout and safe-area behavior still need manual check.
- Pull-to-refresh gestures.
- Account switching and logout.
- Real AtomGit writes; destructive merges are not automated on the device.

## Defects found and fixed during verification

The first local test run failed on three stale English expectations left over from the UI
copy migration, all in `entry/src/test/PullRequestDetailStore.test.ets`:

- `approveBlockedReason()` author reason now `你是该 Pull Request 的作者。`.
- `approveBlockedReason()` non-approver reason now `你不是被指派的 Approver。`.
- The not-reported merge gate reason is now Chinese and asserted with `未报告`.

No production behavior changed; only the expectations were updated to the new copy.

## Follow-ups

- Mount the pull request detail surface in the device harness with fake repositories to
  automate tab rendering, review-required banner, Approve enablement, and the confirmation
  sheets without performing real writes.
- Add a pull-to-refresh gesture case and an account-switch case.
- Re-run this log after any UI copy or harness change.

## 2026-12-08: Pull request close and detail redesign

Scope: close action, close-permission gating, and the redesigned detail page on the
`feature/todo-foundation` working tree.

### Live API verification (test repository)

| Actor | Relation to PR | Request | Result |
| --- | --- | --- | --- |
| Rourou2285 | author + repo owner | `PATCH /pulls/68 {"state":"closed"}` | 200, `state=closed` |
| Rourou2285 | non-author, owner (push) | `PATCH /pulls/69 {"state":"closed"}` | 200, closed |
| 2401_83776498 | author, fork only, no push | `PATCH /pulls/69 {"state":"closed"}` | 200, closed |
| 2401_83776498 | non-author, no push | `PATCH /pulls/68 {"state":"closed"}` | 409 "You do not have permission to close this mr or sub mr" |

- Reopen (`{"state":"open"}`) succeeded for the author and for the owner.
- `GET /pulls/{n}` has no close-permission field; `mergeable_state.merged_by_user_passed`
  reports push permission per viewer ("project members list, but do not have PUSH
  permission" when denied) and reads `true` for every viewer on closed pull requests.
- `GET /repos/{owner}/{repo}/collaborators` shows `access_level`/`permission`, but other
  viewers get 403. Reviewer/tester assignment also requires project-member privileges
  (400 "matching operation privileges").
- `PUT`/`POST`/`DELETE` alternatives and method-override headers do not route; only the
  documented PATCH closes a pull request.

### Device UI verification (Pura 90, API 24)

- `16-pr-close-author.jpeg`: author view of an open PR. Header shows `你的 APPROVAL /
  MERGE / 关闭` as `Author / Blocked / 可关闭`; the merge-gate checklist card is absent;
  bottom bar shows Approve, Merge, the merge-blocked hint, and an enabled red close action.
- `17-pr-close-sheet.jpeg`: close confirmation sheet, title `关闭 Pull Request #68？`.
- `18-pr-closed.jpeg`: after confirmation the chip shows `已关闭`, the role columns show
  `MERGE = Closed`, `关闭 = 已关闭`, and the bottom shows `该 Pull Request 已关闭。`; the
  server readback reported `state=closed`.
- Layout dump assertions: `pr_bottom_close` enabled for the author; no `Merge 门禁` /
  `Review 与 Merge 状态` nodes remain.

### Findings

- API 24 has no `http.RequestMethod.PATCH` (added in API 26); passing the `"PATCH"` method
  string to the native stack worked on the emulator and the server accepted the write.
- The three-column summary must read store state directly in the page builder; passing
  computed strings through a `@Builder` parameter left the close column stale after the
  write (fixed by inlining the columns).

### Not covered

- The denied close state (non-author without push) could not be mounted in the live app:
  the second identity cannot be assigned as reviewer/tester or approver on the test
  repository. It is covered by store unit tests
  (`blocks_close_for_non_authors_without_push_permission`).

### Addendum: commits tab

- `GET /pulls/{n}/commits?page=1&per_page=100` returns `sha`, `html_url`,
  `commit.message`, and `commit.author.{login,name,date}`; verified live on PR #56.
- The detail page now has four tabs: 概览 / 文件 / 提交 / 评论. `20-pr-commits.jpeg` shows
  `提交 1` with the short-SHA chip `e93c5e28`, the message, the author, and the commit time.
- Layout dumps assert `pr_tab_2` = `提交 1` and `pr_commit_0` present without
  `pr_commits_error`.
- Short scroll content was vertically centered by the device Scroll component; adding
  `.align(Alignment.TopStart)` to the detail scroll fixed the empty gap above the card.

### Review fixes (same day, later)

- Unit tests: **290/290** after the review fixes:
  - Todo filter switches now refresh the active sources; page entry refreshes the worklist.
  - Close is locked while Approve/Merge is in flight, and any unknown write outcome
    freezes the other actions until 检查状态.
  - Detail state normalization (`opened` → `open`), server-authored conflict copy hidden,
    boolean reviewer statuses tolerated, commits paged to the client cap, `ff` /
    `rebase_merge` merge methods recognized, and stale `refreshAll` completions can no
    longer clear the newer refresh flag.
- Device smoke (Pura 90): login → Todo → Pull Requests → 待我审批 loaded fresh rows; a
  merge-ready PR showed `你的 APPROVAL = Accepted`, `MERGE = Ready`, `关闭 = 可关闭` with
  Merge and Close enabled and Approve correctly disabled.
