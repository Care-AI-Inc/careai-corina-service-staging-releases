# Corina Service staging releases

This repository is the publication target for signed Corina staging releases
and contains a reviewable staging mirror of the runtime scripts.

The canonical script source is
`Care-AI-Inc/careai-corina-service-releases`. The protected staging workflow in
`Care-AI-Inc/careai-corina-service` checks out an exact commit from that source,
transforms the approved staging constants, signs the final files, verifies the
complete bundle, and publishes it here under an immutable
`staging-v<version>` tag.

Repository copies are deliberately unsigned. `install.ps1` therefore contains
unresolved release identity placeholders and must not be executed directly from
`main`. Use a signed release asset or
`corina-service-staging-install-script.ps1` with the release's published SHA-256
and trusted signer thumbprint.

`daily-updater.ps1` retains the authenticated one-time legacy migration path so
older staging tasks that download this source file can move to the installed,
signed updater. New tasks execute the signed updater from Program Files and do
not download PowerShell code.

Each staging SYSTEM task run starts a fresh Windows PowerShell process with
`-ExecutionPolicy Bypass`. The inline command verifies the installed updater's
signature, pinned thumbprint, publisher and code-signing EKU before invoking
it in that process. The override expires on exit. Group Policy still applies.
No script writes `CurrentUser` or `LocalMachine` policy.

For a manual launch, verify the staging bootstrap first. In an elevated shell,
use `powershell.exe -NoProfile -ExecutionPolicy Bypass -File` followed by the
bootstrap path and its required release arguments. A signed install or upgrade
refreshes the scheduled task. If local policy blocks the old task, run the
verified bootstrap manually.

## Checking scheduled updates

Install and upgrade verify the saved task after writing it. An already-current
updater checks the signed scripts, SYSTEM account, exact PowerShell command,
100-minute limit, catch-up and single-instance settings, and seven active daily
triggers with no expiry, delay, repetition or time limit of their own. It leaves
a healthy task alone and reports an administrator pause on a routine check.

Before repairing a stale task or creating a missing one, the helper checks
the caller's Windows identity, elevated administrator or SYSTEM role and the
task or parent folder's write permissions. Task Scheduler enforces the final
decision. Only a missing task result permits creation. A denied lookup never
causes a replacement.

If a scheduler operation fails after a service upgrade passes its health
checks, the helper warns and keeps the new service running. It skips legacy
cleanup if the replacement task is unverified. This also applies when the
v1.5.6 or v1.5.7 updater calls the new signed helper. Older versions may log
a warning at INFO level followed by an update success line. Check for
`Automatic updates are unverified` before assuming the task is working.
A fresh install treats access denial as a warning and other task failures
as installation errors. Signature, file integrity and service health checks
remain required.

On an already-current release, failure to verify or repair the task records
a FAIL entry in `update.log` and returns a failure after the midnight restart
if one is due. Unreadable task history alone only produces a warning.
Check the account and operation in the log and review Task Scheduler and
security events. A task that no longer starts cannot repair itself. After IT
resolves the issue, run the verified installer or updater manually.

Once running, the updater restores a missing or changed `ensure-updater-task.ps1`
from the signed release without stopping the service. It can also replace a
`daily-updater.ps1` that is still validly signed but differs from the release. It
cannot recover a `daily-updater.ps1` that is missing or fails signature checks,
because the task preflight refuses to start it. Run an independently verified
updater or installer in that case.

Check `Logs\update.log` under the instance state directory for preflight failures.
A manual run also reports the last task result when available. If Task Scheduler
cannot start PowerShell, check its History and Last Run Result directly.

## Staging boundaries

- Service: `CorinaService-Staging[-<instance>]`
- Task: `CorinaStagingDailyUpdater[-<instance>]`
- Files: `C:\Program Files\CorinaService-Staging[\<instance>]`
- State: `C:\ProgramData\CareAI\CorinaService-Staging\...`
- Registry: `HKLM:\SOFTWARE\CareAI\CorinaService-Staging[\<instance>]`
- Backend: `https://backend.staging.caregp.com.au`
- Release repository: `Care-AI-Inc/careai-corina-service-staging-releases`
- Canonical script source: `Care-AI-Inc/careai-corina-service-releases`

## Tests

Run on Windows with Pester:

```powershell
Invoke-Pester -Script .\tests\Security.Tests.ps1
```
