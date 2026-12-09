# Reviewer Approval Evidence

Date: 2026-12-04. Question: can a reviewer approval be written through the public
AtomGit OpenAPI, and what does the web UI use instead?

## Role names (verified against the web UI and the API)

| AtomGit UI term | Server field | Public API write | Gate |
| --- | --- | --- | --- |
| 审查人 | `assignees[].accept` | `POST /repos/{owner}/{repo}/pulls/{number}/review` (the app's Approve) | `approval_approvers_required_passed` |
| 评审人 | `approval_reviewers[].accept_status` | none; assignment only | `approval_reviewers_required_passed` |
| 测试人 | `testers[]` | assignment/reset only | `approval_testers_required_passed` |

The earlier claim that 审查人 and 评审人 are the same role was wrong: the PR page shows
"代码审查已通过 / 取消通过审查" for the assignee chain and "代码评审待通过 / 通过" with
"评审人 (1/1)" for the reviewer chain.

## Test setup

- Pull request: `Rourou2285/atomgit-mobile4harmony-test#31`, author `2401_83776498`,
  policy requires 1 reviewer and 0 approvers.
- Reviewer: `Rourou2285` (`accept_status=pending`). Approver: `Rourou2285`
  (`accept=true`, set through the public `/review` call).

## Public API attempts (all failed to write the reviewer chain)

| Attempt | Result | `accept_status` |
| --- | --- | --- |
| `POST /pulls/31/review` as reviewer only | 403 `You don't have the authority to approval this merge request` | pending |
| Add assignee, then `POST /pulls/31/review` | 204, `assignees.accept=true` | pending |
| `PUT /pulls/31/review`, `POST /pulls/31/approval_reviewers`, `PUT /pulls/31/reviewers` | 404 Route Not Found | pending |
| `PUT /api/v5/repos/.../pulls/31/approval_review` | 404 Route Not Found | pending |
| `GET web-api.atomgit.com/.../mergeable_state` with a PAT | 418 CloudWAF page | pending |

The documented v5 Pull Request endpoints (docs.atomgit.com API reference) list `/review`
(审查), assignee add/remove/reset, tester add/remove/reset, and reviewer
add/remove/options — there is no endpoint that approves as a reviewer or writes
`approval_reviewers.accept_status`.

## Web UI approval (performed in the signed-in in-app browser)

The reviewer click issued:

```text
PUT https://web-api.atomgit.com/issuepr/api/v1/projects/Rourou2285%2Fatomgit-mobile4harmony-test/merge_requests/31/approval_review -> 200
```

This is the internal web API (separate host, session-authenticated, WAF-protected), not the
public `api.atomgit.com/api/v5` OpenAPI.

Observed transition:

| Observation | Before | After |
| --- | --- | --- |
| PR page | 代码评审待通过; 合入 disabled; 未通过评审（最低评审通过人数：1 人） | 代码评审已通过; 评审人 (1/1) 已通过; 合入 enabled |
| `approval_reviewers[].accept_status` | pending | approved |
| `approval_reviewers_required_passed` | false | true |
| overall merge gate `state` | false | true |

The pull request was left open and not merged.

## Conclusion

- Reviewer approval is web-only. The public OpenAPI exposes reviewer assignment but not the
  approval write; the mobile app correctly keeps reviewer status read-only.
- If AtomGit later documents a reviewer-approval endpoint, the app can add the action; until
  then the only supported path is the web UI.
