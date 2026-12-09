# Todo Workbench

The Todo tab is a two-level workbench modeled on GitHub Mobile's My Work interaction.
All UI copy follows the repository language policy: Chinese copy, with `Issues` and
`Pull Requests` kept as English product nouns.

## Navigation

```text
Todo
Related to me
Issues           >
Pull Requests    >
```

- The Todo landing page performs no API requests and shows no counts.
- Both entries push full-screen `HdsNavDestination` pages; the bottom tab bar is hidden.
- A list row pushes the existing Issue or Pull Request detail page.
- Back navigation returns to the same list and preserves the selected filter.
- The Todo store remains alive across detail navigation so loaded rows are not discarded.

## Lists

Both lists use a back button, title, active-filter subtitle, filter menu, flat rows,
pull-to-refresh, and continuation loading.

Issue row metadata:

- Repository and Issue number.
- Title.
- Relation label and open/closed state.
- Comment count and relative update time.

Pull Request row metadata:

- Repository and Pull Request number.
- Title.
- Independent relation chips (review, approval, assigned, owned, created).
- Draft/review state and open state.
- Note count and relative update time.

## Filters

Issues:

- All
- Assigned to you
- Created by you
- Owned projects

Pull Requests:

- All
- Assigned to you
- To review (`need_my_review`)
- To approve (`need_my_approve`)
- Created by you
- Owned projects

`All` is the default. Selecting a filter only projects the loaded relation union; items are
not duplicated between filters. A pull request that is both review- and approval-requested
remains one row and shows two independent chips: `待评审` and `待审批`. The review and
approval reasons are never merged into one ambiguous label.

Opening a pull request from the To review filter defaults to the Files tab; opening it from
the To approve filter defaults to Overview. From other sources, a review-only relation
opens Files and everything else opens Overview. The route entry only selects the initial
tab and never grants permissions.

## Sources and Ordering

Issues use:

- `/user/issues?filter=assigned`
- `/user/issues?filter=created`
- Open Issues from each repository owned by the current user.

Pull Requests use:

- `/user/pulls?scope=assigned_to_me`
- `/user/pulls?scope=need_my_review`
- `/user/pulls?scope=need_my_approve`
- `/user/pulls?scope=created_by_me`
- Open Pull Requests from each repository owned by the current user.

An owned repository is one whose `owner.login` equals the current user's login. Items from
owned repositories are excluded when their author is the current user.

Every item is keyed by `kind + RepositoryItemRef.key()`. If the same item appears in
multiple sources, the reasons are merged and the item is rendered once.

Ordering is:

1. Assigned to the current user.
2. Review or approval requested from the current user.
3. Another author's item in an owned project.
4. Created by the current user.

Within one relation priority, items are ordered by update time descending and then by
stable item key.

## Loading and Failure Behavior

- Sources are loaded with a maximum concurrency of two.
- A source page contains ten items by default.
- Source requests continue with independent offset cursors.
- A failed source does not discard rows loaded by another source.
- A full-page error appears only when every active source fails and no rows exist.
- Empty lists retain pull-to-refresh, continuation loading, and partial-failure retry.
- A partial-failure banner preserves loaded rows and exposes retry, including when no rows
  are visible.
- Incomplete repository discovery is shown separately; retry and pull-to-refresh resume
  discovery before reloading worklist sources.
- Pull-to-refresh cancels older page requests and reloads all sources, including sources for
  inactive filters. Interrupted refreshes reload on re-entry without losing the selected filter.
- Issue and Pull Request write confirmations refresh the matching Todo store.
- Counts are never presented as complete totals; the list only says that all currently
  loaded rows are visible.

## API Limitations

- Issue search does not return the author, so owned-project Issue filtering uses
  repository-level lists.
- Repository Pull Request list responses do not contain reviewer or approval lists.
  Review and approval membership comes from the authenticated `/user/pulls` scopes.
- The `/user/pulls` list payload does not include the current user's per-role acceptance
  state. An item can still appear in `need_my_approve` or `need_my_review` after the user
  accepted the approval or completed the review. The detail page shows the accurate
  approver and reviewer state; the worklist does not hide the row without a
  per-item detail read.
- Organization-owned projects are not inferred from membership in the first version.
  Only repositories whose direct owner is the current user are included.
- No local-only Done or Save action is added because AtomGit has no matching persisted
  state for these rows.

See [Todo Workbench API Verification](todo-workbench-api-verification.md) for field-level
evidence.

## Verification

Local tests:

```bash
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw \
--mode module -p module=entry@default -p product=default test
```

Main HAP:

```bash
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw \
--mode module -p module=entry@default -p product=default assembleHap
```

Device test and emulator commands are documented in [End-to-End Testing](e2e-testing.md).
