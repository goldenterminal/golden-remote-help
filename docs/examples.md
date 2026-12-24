[<img src="../assets/mark.png" width="32" alt="Golden Remote Help">](https://help.goldenterminal.dev/en/) · [Overview](../README.md) · [Technicians](technicians.md) · [Customers](customers.md) · [Repair examples](examples.md)

# Repair examples

## One repair, three sessions

On 19 December 2026, the team tested Golden Remote Help on a Windows 10 LTSC PC with its owner's permission. The job spanned three approved sessions, including a restart. The owner approved a new connection after the restart.

| Check | What happened |
| --- | --- |
| Storage | Free space on the system volume rose from about 334 GiB to 513.6 GiB after cleanup. |
| File selection | The cleanup covered 20 obsolete builds and 17 duplicate installers. File hashes helped identify duplicates. Original project files were kept. |
| Devices | The technician checked the same three Intel devices before and after the work. |
| Handoff | A separately prepared PDF was transferred and checked by file hash. The owner confirmed receipt. |

These results describe one PC. The test did not validate the current dashboard's PDF delivery workflow. The [sample reports](../README.md#what-the-customer-takes-away) illustrate other jobs.

## Questions to ask in your AI chat

Use these prompts after the customer approves the session. Review the proposed commands before running them.

### [Does this laptop need more RAM or a faster drive?](https://help.goldenterminal.dev/en/blog/choose-ram-or-ssd-upgrade/)

> Check memory pressure and disk activity while the customer reproduces the slowdown. Which measurement supports an upgrade? Tell me what we still need to check before buying parts.

### [Can we recover an unsaved Word document?](https://help.goldenterminal.dev/en/blog/recover-unsaved-word-document/)

> Find likely recovery locations without opening document contents. Ask before copying anything. Keep the original files intact.

### [Why does Wi-Fi slow down on this PC?](https://help.goldenterminal.dev/en/blog/fix-slow-wifi-on-windows-pc/)

> Check the wireless link and compare it with the customer's symptoms. Separate observations from possible causes. Leave network settings unchanged.

### [Is OBS Studio ready to record?](https://help.goldenterminal.dev/en/blog/install-obs-studio-windows/)

> Check whether OBS Studio is installed. Give the customer a short test they can run to verify picture and sound. Wait for approval before installing software or starting a recording.

## Write the handoff

> Summarize the customer's issue in one sentence. List what we checked, what we changed with permission and what the customer verified. Flag unresolved issues and give one next step. Leave out private paths, credentials and session codes.
