# ContextSentinel privacy policy

Last updated: 19 December 2026. Applies to ContextSentinel version 1.0.1 and later.

ContextSentinel is a Forge app for Jira and Confluence, published by David Agbolade under
the name ContextSentinel. It runs entirely on Atlassian's Forge platform. The developer
operates no servers for it and receives none of your content.

## Summary

- The app reads a Jira issue and related Confluence pages only when a user asks it to, using
  that user's own permissions.
- It does not copy your issue or page content into storage, and sends nothing outside Atlassian.
- It stores a small review record per finding, with no personal data in it.
- It stores no account IDs, names or email addresses.

## What the app processes

When a user clicks **Verify context**, rescans, reviews a finding, or asks the ContextSentinel
Rovo agent to check an issue, the app reads, in memory, for that one request:

- the Jira issue: summary, description, status, project, labels, last-updated time, issue
  links and web links;
- up to five Confluence pages: title, body, version number and last-modified time.

These reads are made as the requesting user, so the app can only see what that user can
already see. The text is compared by fixed rules inside the Forge function and discarded
when the request ends. Short excerpts are returned to that user's screen. No AI model is
called by the app itself.

## What the app stores

In Forge hosted storage, for the Atlassian site where it is installed, the app stores:

| Data | Purpose |
|------|---------|
| For each reviewed finding: a 16-character fingerprint of the finding, the decision (acknowledged or marked resolved), the time of the decision, the Confluence page ID and the page version number, grouped by Jira issue ID | To show that a finding has been reviewed, and to mark the review as out of date when the page changes |
| One maintenance flag | To record that a one-off clean-up has run |

The app does not store issue or page text, titles, excerpts, user account IDs, names,
email addresses, IP addresses or free-text notes. A review record does not say who made it.

Versions before 1.0.1 stored the reviewer's Atlassian account ID with each review. From
1.0.1 the app no longer does this and removes those IDs from existing records the first
time it runs after the update.

## Rovo

If you use the ContextSentinel agent in Rovo Chat, your message and the result of the check
are processed by Atlassian's Rovo service under your organisation's agreement with
Atlassian. The app gives Rovo the same result it shows in the Jira panel: status, quoted
excerpts, page titles, links and version numbers. The app does not send data to any other
AI service.

## Logs

The app writes a log line only when a request fails. The line contains the name of the
operation and an error category (for example "not_found"). It contains no issue or page
content and no user identifiers. Atlassian's Forge platform keeps its own operational
records of app invocations; those are governed by Atlassian's privacy policy.

## Sharing and transfers

The app makes no network requests to anything except Atlassian's Jira and Confluence APIs
for your own site. It has no analytics, advertising or tracking. The developer cannot read
your site's content or the app's stored records for your site.

## Retention and deletion

- Review records are kept until a user withdraws the review or the app is uninstalled. At
  most 100 are kept per issue; the oldest are removed first.
- A site administrator can remove the app at any time from Jira's app management. Atlassian
  deletes the app's hosted storage for that site after uninstallation, on Atlassian's schedule.
- Because the app stores no personal data, there is nothing about an individual to export,
  correct or erase. If you believe that is wrong, use the contact below.

## Permissions the app requests

Read Jira issues (`read:jira-work`), search Confluence (`search:confluence`), read Confluence
pages (`read:page:confluence`) and use app storage (`storage:app`). It has no permission to
change Jira or Confluence content.

## Changes

Material changes to this policy will be published at this address with a new date.

## Contact

Questions about this policy or the app: dagbolade72@gmail.com
