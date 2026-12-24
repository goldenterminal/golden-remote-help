[![Golden Remote Help. Fix PCs remotely with your AI](assets/cover.png)](https://help.goldenterminal.dev/en/)

# Golden Remote Help

**Early Access · Windows x64 customer app**

Diagnose a Windows PC, agree on a fix with its owner and verify the result from your AI chat. Golden Remote Help connects your assistant to the customer's computer for a session the customer controls.

**[Open the technician dashboard](https://help.goldenterminal.dev/en/account/)** · **[Get help on my PC](https://help.goldenterminal.dev/en/client/)** · [Visit the website](https://help.goldenterminal.dev/en/)

## A first repair

A customer says their laptop takes too long to start. Once they approve the connection, ask your assistant in plain English.

> List the apps that run when I sign in to Windows. Which ones are likely to slow startup? Explain what each one does and wait before changing anything.

Review the findings together. If the customer wants to keep a launcher but stop it from opening at sign-in, disable just that startup entry. After a restart, reconnect with fresh consent and check that the app still opens manually.

The technician chooses the work. The AI proposes commands and interprets results. Golden Remote Help runs authorized commands on the PC and returns the results to the technician and their AI.

| I'm the technician | I'm getting help |
| --- | --- |
| Connect your AI through the dashboard. Enter the customer's four-digit code in your connected chat and wait for approval. | Run the Windows app from the official site. Share the code only with the technician you contacted. Check their name before you approve. |
| [Set up your first session](docs/technicians.md) | [Check who has access and disconnect](docs/customers.md) |

> [!IMPORTANT]
> Commands can read files and change settings. You can review each command or allow all commands for up to 30 minutes. You can end the session in the app at any time.

## What the customer takes away

A repair report explains what the technician found, what changed and what still needs attention. Open a preview below to read the full **illustrative PDF**.

| Independent technician | Repair shop | IT support |
| --- | --- | --- |
| [![Sample Windows startup report](assets/tech.webp)][tech] | [![Sample laptop intake report](assets/shop.webp)][shop] | [![Sample network incident report](assets/enterprise.webp)][enterprise] |
| [Slow Windows startup][tech] | [Laptop memory upgrade][shop] | [Intermittent Ethernet outages][enterprise] |
| Compare sign-in times before and after the repair. | Explain the upgrade recommendation before ordering parts. | Hand off evidence to the network team and flag the unresolved cause. |

[tech]: https://help.goldenterminal.dev/assets/landing/Golden-Remote-Help-EN.pdf
[shop]: https://help.goldenterminal.dev/assets/landing/Golden-Remote-Help-Shop-EN.pdf
[enterprise]: https://help.goldenterminal.dev/assets/landing/Golden-Remote-Help-Enterprise-EN.pdf

**Field test** · [See how one Windows repair continued across three sessions](docs/examples.md#one-repair-three-sessions), including a restart, storage cleanup and a final device check.

## Who uses it

- [Independent technicians](https://help.goldenterminal.dev/en/#view=en-master) can troubleshoot a customer's PC remotely.
- [Repair shops](https://help.goldenterminal.dev/en/#view=en-service) can document a machine's condition at intake and check it again on the bench.
- [IT teams and internet providers](https://help.goldenterminal.dev/en/#view=en-enterprise) can gather evidence before escalating a support request.
- [Training partners](https://help.goldenterminal.dev/en/#view=en-partners) can teach students to diagnose a problem, explain a change and verify the outcome.

## Before you start

**What do I need?** A technician needs a Golden account and an AI client that supports remote MCP with OAuth. Customers need the Windows app for the session. They can run it without installation or a Golden account.

**What does it cost?** Golden Remote Help is free during Early Access. Your AI provider's terms apply. Customers and technicians agree on any repair fee separately.

**Is it open source?** Golden Remote Help is proprietary. This repository contains product documentation and illustrations. Get the Windows app from the [official customer page](https://help.goldenterminal.dev/en/client/).

## Contact

For app or account help, email [support@goldenterminal.dev](mailto:support@goldenterminal.dev). For training and partnerships, contact [partners@goldenterminal.dev](mailto:partners@goldenterminal.dev). Leave session codes and customer files out of your message.

[Repair prompts and field test](docs/examples.md) · [Troubleshooting guides](https://help.goldenterminal.dev/en/blog/) · [Security and reporting](SECURITY.md) · [Golden Terminal](https://github.com/goldenterminal)
