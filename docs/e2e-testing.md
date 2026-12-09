# End-to-End Testing

The project uses the native HarmonyOS test stack:

- Hypium for test cases, assertions, and lifecycle hooks.
- HarmonyOS UiTest (`@kit.TestKit`) for finding components, entering text, tapping,
  scrolling, and pressing Back.
- The `entry/src/ohosTest` target for tests that move from a host machine to a
  HarmonyOS device or emulator.

The workspace-level end-to-end plan is maintained outside this repository.

## Current Coverage

`entry/src/test` contains local unit and contract tests. It covers repository mapping,
paging, cancellation state, ViewModels, login state, token storage helpers, Activity
behavior, and Todo relation merging, filtering, paging, and refresh behavior without
requiring a device.

`entry/src/ohosTest` now contains a device UI test harness:

1. Render the production `LoginPage`.
2. Enter a deterministic test token into `login_token_input`.
3. Submit through the production `SessionStore`.
4. Verify that the production `ActivityPage` opens and renders the personal activity.
5. Switch to project activity and verify that project events render.
6. Open the Todo entry page and verify both Issues and Pull Requests entries.
7. Open the Issues worklist and verify assigned and owned-project rows.
8. Return to the Todo entry page and open the Pull Requests worklist.
9. Verify assigned and owned-project Pull Request rows.
10. Recover from an incomplete repository-discovery page using the visible retry action.
11. Continue an owned-project list whose first page contains only excluded self-authored items.
12. Retry a partially failed list even when no rows are visible.
13. Open the filter sheet from the worklist menu, project Issues to owned projects and to
    assigned, and verify the excluded rows disappear.
14. Filter Pull Requests to review, verify the filtered empty state, and restore `All`.

The harness uses fake Repository and credential-storage implementations. It does not
contain a real PAT and does not depend on mutable public AtomGit data. The latest run log
is maintained in `docs/e2e-verification.md`.

## Build Locally

Local unit and contract tests:

```bash
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw \
--mode module -p module=entry@default -p product=default test
```

Build the device test HAP:

```bash
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw \
--mode module -p module=entry@ohosTest -p product=default assembleHap
```

The resulting unsigned test package is:

```text
entry/build/default/outputs/ohosTest/entry-ohosTest-unsigned.hap
```

## Run on a Device

1. Connect a HarmonyOS device with USB debugging enabled, or start a matching emulator.
2. Configure a debug signing profile in DevEco Studio.
3. Open the project in DevEco Studio.
4. Run the `entry` `ohosTest` target on the selected device.

On this workstation the unsigned test HAP can be installed and run directly:

```bash
/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc \
  install -r entry/build/default/outputs/ohosTest/entry-ohosTest-unsigned.hap
/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc \
  shell aa test -b com.atomgit.mobile -m entry_test \
  -s unittest OpenHarmonyTestRunner -s timeout 90000 -w 120
```

The command-line test runner path is:

```text
/ets/testrunner/OpenHarmonyTestRunner
```

Do not place PATs, signing material, or private test data in the repository.

## Test Boundaries

The UI test host mounts the production Login, Session, Activity, Todo entry, Todo list,
shared row, and filter components with deterministic repositories. It exercises the typed
Todo routes through a test `HdsNavigation` stack. Pull request approve and merge are covered
by repository, action-model, and store tests; a destructive real merge is not automated on
the device. The pull request detail page, its Overview/Files/Comments tabs, bottom action
bar, and confirmation sheets are not yet mounted in the device harness, so P0 mobile layout
and safe-area behavior require manual verification on a device or emulator. The host does
not yet launch the complete production `EntryAbility` and bottom-tab `Index` shell.

## Device Result

The device suite was executed on the local `Pura 90` emulator running HarmonyOS
6.1.1 (API 24):

```text
Tests run: 2, Failure: 0, Error: 0, Pass: 2, Ignore: 0
```

The device suite was rerun on 2026-12-04 with repository-discovery retry, continuation
past an empty owned-project page, empty-list partial-failure recovery, and worklist filter
projection plus filtered empty states. Both tests passed in three consecutive rounds; the
combined UI flow took approximately 37 seconds. All 268 local unit and contract tests also
passed, including 21 new regressions. Use a 90-second Hypium timeout for the combined
UI flow. See `docs/e2e-verification.md` for the run details.

The real application HAP was also installed and started on the same emulator; the login
page rendered successfully. The emulator accepted the unsigned debug HAPs. Physical
devices and release testing still require a locally configured signing profile.

## Manual Pull Request E2E (2026-12-02)

A local PAT was entered through the production Login page on the emulator, then the
production Todo and Pull Request pages were exercised:

- Todo Pull Requests showed separate `待我评审` and `待审批` filters and independent row
  chips.
- A pending-review public pull request (`openeuler/ros#116`) opened on the Files tab with
  `你的 APPROVAL: Not requested` and `MERGE: No permission`. The single Approve button was
  visible but disabled and gray; no web-review shortcut was shown. No public approval was
  submitted.
- Pull requests authored by the signed-in account showed the same disabled gray Approve
  button and the Merge action when the server allowed it.
- Two pull requests in `Rourou2285/atomgit-mobile4harmony-test` were merged from the mobile
  Merge sheet. After each merge the header changed to `已合并`, the bottom bar changed to
  "该 Pull Request 已合并。", and the row disappeared from the open Pull Request
  worklist after the collaboration refresh.
- A second identity created pull request #8 in the test repository with Rourou2285 as the
  assigned approver, `accept=false`, and no reviewer request. The app showed
  `你的 APPROVAL: Pending`, `MERGE: Blocked`, and a single enabled Approve button. After
  confirming the sheet, the server readback reported `assignees.accept=true`; the header
  changed to `你的 APPROVAL: Accepted` and the Approve button became disabled and gray.
- Pull request #7 kept `你的 APPROVAL: Accepted` and `MERGE: Blocked`; the Approve button
  stayed disabled and gray.
- Pull request #6 had `你的 APPROVAL: Accepted` while the reviewer gate remained pending.
  The reviewer status was visible in the participants and merge-gate checklist, and Merge
  stayed blocked. This confirms that reviewer and approver are independent gates.
- The server's `need_my_approve` scope still returns an assignment after `accept=true`;
  the detail page shows the accepted state, while the To approve list may keep the row
  until the pull request is merged or closed.

The live approve/merge flow and the approval/merge gate matrix are now automated against
real AtomGit data: see the live sections of `docs/e2e-verification.md`,
`scripts/e2e/live_pr_e2e.py`, and `scripts/e2e/live_pr_matrix.py`. The drivers read the
approver PAT from the local keychain; no secret is stored in the repository.

The next device-enabled steps are:

1. Add the full `EntryAbility` and bottom-tab path once test-mode app composition is
   available.
2. Cover global 401 invalidation, refresh failure, paging overlap, and process restart.
3. Decide whether to keep or restore the test-repo approver policy used by the live suite.
