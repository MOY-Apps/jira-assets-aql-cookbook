# Jira Assets AQL cookbook

Ready-to-copy AQL queries for Jira Assets in Jira Cloud, written for Jira and Jira Service Management admins. Each recipe solves one task, such as finding hardware without an owner or licences that expired but are still marked active, and works without installing anything.

Every query was run against a Jira Cloud site on the date shown in the recipe. If we could not run a query, the recipe says "Not tested".

## Recipes

| Task | File |
| --- | --- |
| Find assets without an owner | [ownership](recipes/ownership.md#find-assets-without-an-owner) |
| Find devices past their replacement date that are still in use | [lifecycle](recipes/lifecycle.md#find-devices-past-their-replacement-date-that-are-still-in-use) |
| Find devices due for replacement in the next N days | [lifecycle](recipes/lifecycle.md#find-devices-due-for-replacement-in-the-next-n-days) |
| Find assets not scanned in the last 90 days | [lifecycle](recipes/lifecycle.md#find-assets-not-scanned-in-the-last-90-days) |
| Find licences that expired but are still marked active | [licences](recipes/licences.md#find-licences-that-expired-but-are-still-marked-active) |
| Find assets with missing attributes | [data quality](recipes/data-quality.md#find-assets-with-missing-attributes) |
| Find assets changed in the last 7 days | [data quality](recipes/data-quality.md#find-assets-changed-in-the-last-7-days) |
| Find all assets of one model | [references](recipes/references.md#find-all-assets-of-one-model) |
| Find models that no asset uses | [references](recipes/references.md#find-models-that-no-asset-uses) |
| Find assets with or without Jira work items | [references](recipes/references.md#find-assets-with-or-without-jira-work-items) |

If a query returns an error or nothing at all, check [AQL gotchas](gotchas.md) first.

## Where to run these queries

Open Assets, choose a schema and switch the object search to AQL. The same syntax works in the filter of an Assets object custom field. The official syntax reference is [Using Assets Query Language (AQL) syntax](https://support.atlassian.com/assets/docs/use-assets-query-language-aql/).

## Names used in the examples

The queries run as printed on our demo schema. Replace these names with yours:

| In the recipes | What it is |
| --- | --- |
| `Demo` | Object schema |
| `Hardware Assets` | Parent object type with the child types `Laptops` and `Phones` |
| `Hardware Models` | Object type for device models |
| `Licenses` | Object type for software licences |
| `Owner` | User attribute |
| `Model Name` | Reference from a device to `Hardware Models` |
| `Asset Status`, `Status` | Status attributes |
| `Refresh Date`, `Expiration date` | Date attributes |
| `Scanned` | Date and time attribute |

## Contribute

Open an issue if a query fails on your site or if you need a recipe for a task that is missing. Please remove company names, people and instance addresses from examples.

## Licence

Texts: [CC BY 4.0](LICENSE). Queries: [MIT](LICENSE-CODE), so you can use them in your own site, commercial use included.

MOY Apps maintains this repository. We build apps for Jira, Jira Service Management and Confluence: [website](https://moy-apps.com/?utm_source=github&utm_medium=referral&utm_campaign=jira-assets-aql-cookbook), [Marketplace](https://marketplace.atlassian.com/vendors/1224764), [app catalogue](https://github.com/MOY-Apps/moy-apps-catalog). Jira and Confluence are trademarks of Atlassian. This is not an official Atlassian project.
