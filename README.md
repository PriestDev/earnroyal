# EarnRoyal

A PHP project that brings public plan pages, a member dashboard and an administration area into one site. The dashboard groups a member's plan history, scheduled entries, referrals and support conversations.

## Follow a plan through the project

| View | Entry point | What to look for |
| --- | --- | --- |
| Visitor | [Public plans](plan.php) | How the site presents the available options |
| Member | [Dashboard plans](dashboard/plan.php) | The plan view for a signed-in account |
| History | [Activity log](dashboard/invest-logs.php) and [statistics](dashboard/invest-statistics.php) | How past activity is presented |
| Administrator | [Plan management](admin/plan.php) and [editor](admin/plan_edit.php) | Where plan details are maintained |

The [support area](dashboard/tickets.php) and [referral page](dashboard/referrals.php) are separate from the plan views. Shared public page elements live under [assets/](assets/).

## Local development

The application uses PHP with MySQLi and a MySQL database. The checkout contains database connection code but no SQL schema or migrations. A matching schema is required to run the database-backed pages.

For a local review, use an isolated database with synthetic records and local-only credentials. Start with a sample plan and compare how its name and details appear in the public and member views. Keep real account data and payment services out of the test environment.
