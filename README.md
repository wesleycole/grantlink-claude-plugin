# GrantLink

Use GrantLink in Claude to compare a nonprofit grant's budget with spending synced from QuickBooks Online, check upcoming reports, and draft an update for a funder. Each of the three skills reads records from the GrantLink organization you choose.

## Connect your organization

1. Add the GrantLink plugin in Claude. Select **Connect** for GrantLink when prompted.
2. Sign in to GrantLink, choose the organization you want to use, and review the access request. Each connection uses one organization.
3. Ask “Which GrantLink organization am I connected to?” Check the answer before asking about a grant.

Financial reviews require a GrantLink plan with financial access and a connected QuickBooks Online company. If figures look out of date, check **Settings > QuickBooks > Sync** in GrantLink. See the [setup guide](https://grantlink.app/docs/quick-start-guide).

## Try these requests

Replace “Community Health” with the name of a grant in your organization.

- “Compare the Community Health budget with actual spending. Which budget lines are over budget, and when did QuickBooks last sync?” The financial review shows recorded exceptions and links back to the grant.
- “Which grant reports are due in the next 30 days?” The deadline review uses recorded dates and statuses in your organization's time zone.
- “Draft an update for the Community Health funder. Flag anything we still need to confirm.” The draft separates recorded figures from questions for your team. Review it before sharing. The plugin cannot send or submit reports.

## Data and permissions

The plugin contains three read-only skills and a connection to `https://grantlink.app/mcp`. It runs no local scripts or background jobs. Claude sends tool inputs such as search terms, grant IDs, and date filters to GrantLink. GrantLink returns authorized records, which can include names, funder details, reporting notes, financial figures, and transaction descriptions. A financial review card can request updated figures and transaction details from the same server and open links to GrantLink.

GrantLink uses Clerk for sign-in. GrantLink records usage in PostHog, including user and organization identifiers, tool names, and whether calls succeeded. GrantLink removes tool parameters and results from these analytics events.

The server also lists two tools to preview and apply changes to how GrantLink matches expenses to QuickBooks records. Both tools are currently disabled on the live server. None of the three skills uses them. They do not change QuickBooks or move money.

See GrantLink's [privacy policy](https://grantlink.app/privacy) for data use and retention, [terms](https://grantlink.app/terms), and [support](https://grantlink.app/contact).
