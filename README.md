# Vibe App Scanner Fix Guide

Turn your latest completed Vibe App Scanner (VAS) website report into one clear next step. The Fix Guide shows the top finding, explains what the report observed, and drafts a fix you can review. It flags incomplete coverage separately, so a check that didn't finish isn't mistaken for a pass.

## Use it

1. In Claude, open the plugin and connect **Vibe App Scanner** if you haven't already. Sign in to a VAS account that has MCP access. To read findings, you need an unlocked, completed website report.
2. From the skill picker, select **Review latest report**. In Claude Code, the skill is `/vibe-app-scanner-fix-guide:review-latest-report`.
3. Review the suggested change and verification step before applying anything. The plugin drafts in chat; it does not edit your code, contact the scanned site, or start or request a scan.

## What data it uses

The plugin references the same VAS endpoint as the approved Vibe App Scanner connector. After you authorize it, the skill uses that connector to list your account's recent website scans and read the selected report. Claude receives the report text it needs for the draft, including the finding and suggested fix. The connector omits raw evidence and source files. The skill does not access repository reports, account settings, or billing.

The plugin has no local program, hooks, background tasks, or storage of its own. It has no destinations beyond Claude and the declared VAS connector. VAS account permissions and Claude's settings still apply.

[Connect VAS to Claude](https://gist.github.com/jbperks/686cb5288678c521510c4d51d8ec60a7) · [Get support](https://vibeappscanner.com/contact) · [Privacy](https://vibeappscanner.com/privacy) · [Terms](https://vibeappscanner.com/terms)
