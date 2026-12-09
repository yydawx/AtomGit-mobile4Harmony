# Pull Request Review and Merge

The pull request detail page separates three independent concepts:

- **Approver acceptance** (`assignees[].accept`) is the app's approval write. Only an
  assigned approver can accept the current head.
- **Reviewer status** (`approval_reviewers[].accept_status`) is displayed read-only. The
  public OpenAPI v5 does not expose a reviewer approval write; the web UI uses an internal
  endpoint.
- **Merge** is decided only by the authenticated viewer's server merge gate.

Accepting approval never merges the pull request. Reviewer status and approver acceptance
are parallel gates; neither is inferred from repository ownership or membership.

## Detail Payload

`GET /api/v5/repos/{owner}/{repo}/pulls/{number}` returns the fields used by the page:

- `state`, `merged`, `merged_at`, `draft`, `mergeable`.
- `can_merge_check`.
- `head.ref`, `head.sha`, `base.ref`, `base.sha`.
- `approval_reviewers[]` with `accept_status`.
- `assignees[]` with `accept`, `accept_status`, `assignee`, and `code_owner` when present.
- `mergeable_state` for the authenticated viewer:
  - `state`: overall merge gate.
  - `merged_by_user_passed`: whether the current user passes the merge permission gate.
  - `conflict_passed`, `branch_missing_passed`, `work_in_progress_passed`,
    `resolve_discussion_passed`, `ci_state_passed`, `merge_by_self_passed`,
    `non_ff_passed`, and the three approval requirement gates.
  - `reason`: server explanations.
  - `merge_request_switch.merge_method`: repository merge method when reported.

A merged pull request can return `merged: null` with `state: "merged"` and a non-empty
`merged_at`. The client therefore treats any of the three as merged.

## Public API Evidence

Live testing on a dedicated test repository showed:

- `POST /repos/{owner}/{repo}/pulls/{number}/review` with `{"force": false}` updates
  `assignees[].accept` for the current user.
- It does **not** change `approval_reviewers[].accept_status`.
- A repository owner who was only a pending `approval_reviewer` received
  `403 "You don't have the authority to approval this merge request"` until the owner was
  added to `assignees`.
- The AtomGit CLI's `pr review --approve` calls the same public `/review` endpoint. The CLI
  has no reviewer-specific approval command.

The web UI's reviewer action uses an internal
`PUT /api/v1/projects/{repoId}/merge_requests/{iid}/approval_reviewers` endpoint. It is not
part of the public v5 contract and the app does not depend on it.

## Accept Approval Rules

Accepting approval requires all of the following:

- The current user's login is known.
- The pull request is open and not merged.
- The current user is not the author.
- The current user appears in `assignees`.
- That approver's `accept` is false or pending.
- The reviewed head SHA equals the current head SHA.
- No approval request is in flight or awaiting status confirmation.

The adapter rereads the pull request after `POST /review` and returns success only when the
current user's `assignees[].accept` is true for the same head. A 200 from `/review` alone is
not success.

The page labels the action **Approve**. It is the approver acceptance, not a reviewer
approval or a merge. The single Approve button is enabled only for an assigned approver
whose `accept` is false; otherwise it is shown disabled and gray.

## Reviewer Status

`approval_reviewers[].accept_status` is displayed in the participants list. The app does
not offer a reviewer approval action because the public API has no write endpoint for it.
Reviewer status still matters because a repository can require reviewer approvals, and the
server merge gate reports that in `approval_reviewers_required_passed`.

## Merge Rules

Merge requires all of the following:

- The pull request is open and not merged.
- It is not a draft.
- `mergeable` is true.
- `can_merge_check` is explicitly true.
- `mergeable_state` is present.
- `mergeable_state.state` is true.
- `mergeable_state.merged_by_user_passed` is true.

Missing `can_merge_check`, missing `mergeable_state`, or a missing
`merged_by_user_passed` blocks Merge. The page never treats an omitted server gate as
passed; the disabled-Merge hint shows the server reason when one is reported.

The merge method is read from the server when reported. When it is not reported, the client
omits `merge_method` and lets the repository default apply. The client always sends
`force_merge: false` and `squash: false`.

## Write Outcomes

Before a write, the adapter rereads the pull request and verifies the expected head SHA.
Merge PUT requests disable transport retries so an uncertain first attempt cannot be
reclassified by a later rejection. Starting an approval or merge invalidates older detail
reads, and ordinary detail refreshes are blocked while a write is in flight.
The write result is classified:

- Definite 4xx rejection: retryable error state.
- Head changed: review the latest head.
- Network, timeout, 5xx, cancellation, or failed readback: **Unknown** result.

Unknown and unconfirmed outcomes lock Approve and Merge. The bottom action bar
replaces the action with **检查状态** (Check status). Checking status rereads the pull request:

- Approve: same head and `assignees.accept` true → confirmed; changed head → needs
  review; still pending on the same head → idle and retryable.
- Merge: merged → confirmed; changed head → idle after review; still open → idle.

The success callback fires once after server confirmation and refreshes the Todo worklist.
The client does not call `GET /pulls/{number}/merge` as a fallback; a 404 there cannot prove
that a merge did not happen.

## Close Rules

Closing uses `PATCH /repos/{owner}/{repo}/pulls/{number}` with `{"state": "closed"}`.
Live probes on the dedicated test repository (2026-12-08, PRs #68/#69) showed:

- The author can close their own pull request, including a fork author who has no push
  permission on the base repository.
- A repository member with push permission (the server's `merged_by_user_passed` gate)
  can close any open pull request.
- Anyone else receives `409 "You do not have permission to close this mr or sub mr"`.
- Reopening (`{"state": "open"}`) follows the same author-or-push rule.
- Merged and closed pull requests cannot be closed again.

There is no dedicated close-permission field and no separate permission endpoint the
client can use:

- The pull request detail payload has no `can_close`-style field.
- `mergeable_state.merged_by_user_passed` is the only per-viewer server signal for push
  permission; its `reason` reads "project members list, but do not have PUSH permission"
  when denied. On closed pull requests the server reports it as passed for every viewer,
  so it is only meaningful while the pull request is open.
- `GET /repos/{owner}/{repo}/collaborators` exposes `access_level`/`permission`, but only
  repository admins may call it (403 for other viewers).

The app therefore enables close only while the pull request is open and the viewer is
either the author or has `merged_by_user_passed = true`; a missing report fails closed.
The button stays visible and gray with the blocking reason when not allowed.

Close writes are not retried. The adapter rereads the pull request and resolves only when
the state is `closed`; a definite 4xx is a retryable rejection, while a lost response or
an unconfirmed readback locks the action behind **检查状态** (Check status).

HarmonyOS note: `http.RequestMethod.PATCH` is available from API 26, while the app targets
API 24. The transport passes the `"PATCH"` method string to the native stack, which
accepted it in device verification; the write is still confirmed by the server readback.

## Page Structure

The mobile page has a fixed summary, tab chips, and an action bar:

- Summary: one main state chip (草稿/已合并/已关闭/开启中), the title, the author and
  branch line, and three status columns: `你的 APPROVAL`, `MERGE`, and `关闭`.
- Tabs: Overview, Files, Commits, and Comments. Entering from a review-requested Todo
  opens Files; entering from an approval-requested Todo opens Overview.
- Overview: description with the head/base block, then participants (author, Reviewers,
  Approvers, and testers when reported). The former merge-gate checklist card is removed;
  a single disabled-Merge hint under the action buttons carries the blocking reason.
- Commits: paged from `GET /repos/{owner}/{repo}/pulls/{number}/commits` until a short
  page or the 100-commit client cap, whichever comes first. Each row shows the short SHA,
  the first message line, the author, and the commit time; tapping a row opens that commit
  on the web. The list warns when it reaches the cap, and a commits failure does not block
  the other tabs.
- Bottom bar: one Approve button and one Merge button, both always visible and gray when
  disabled; a one-line merge-blocked hint; and a red `关闭 Pull Request` action under them.
  Close is enabled only for the author or a viewer with push permission and opens a
  confirmation sheet that uses the error color. Merged and closed pull requests show a
  centered terminal-state line instead of action buttons.
- Approve, Merge, and Close confirmation sheets show the current head and branch context
  and stay disabled while the request is in flight.

Reviewer-only users see the same single Approve button in a disabled gray state. The app
shows reviewer status read-only and does not offer a web-review shortcut.

## Tests

Contract and store tests cover:

- Mapping refs, assignees, merge method, comment count, and all three merged forms.
- Fail-closed behavior for missing `mergeable_state`, `can_merge_check`, and
  `merged_by_user_passed`.
- Author, non-approver, and unknown-login approval rejection before POST.
- Assignee acceptance readback after `/review`.
- Definite write rejection and unknown write outcomes.
- Unknown/unconfirmed locking and 检查状态 (Check status) reconciliation.
- Expected-head mismatch before and after writes.
- Merge readback confirmation and server merge method propagation.
- Close eligibility for the author, a push-permitted viewer, a non-author without push,
  and terminal states.
- Close `PATCH` payload, non-retried transport, confirmed readback, definite rejection,
  and unknown-outcome locking with 检查状态 reconciliation.
- Commit mapping (SHA, message, author, date, HTML URL) and commits failure isolation
  from the detail, comments, and files sections; commit pagination up to the client cap.
- Cross-action locking: Close is unavailable while Approve/Merge is in flight, and an
  unknown outcome of any write freezes the other actions until 检查状态 confirms.
- State normalization (`opened` → `open`) and AtomGit merge methods (`ff`,
  `rebase_merge`) on the detail adapter.

A real destructive merge is not part of the automated device test. Final acceptance uses a
dedicated repository where the test account has merge permission.
