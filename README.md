# Jira Assets AQL cookbook

38 ready-to-copy AQL and JQL queries for Jira Assets in Jira Cloud. Each recipe solves one task, such as showing people only their own laptop, finding licences that expire soon or listing tickets by device model. You need no app and no script.

Written for Jira and Jira Service Management admins, IT asset managers and service desk teams. We ran the queries on a Jira Cloud site, and each recipe says what was tested and what was not.

## Recipes

### My assets and the reporter

- [Show the current user only their own assets](recipes/my-assets.md#show-the-current-user-only-their-own-assets)
- [Show assets when the owner is an employee object](recipes/my-assets.md#show-assets-when-the-owner-is-an-employee-object)
- [Show the reporter's assets to an agent](recipes/my-assets.md#show-the-reporters-assets-to-an-agent)
- [Find assets that belong to members of a group](recipes/my-assets.md#find-assets-that-belong-to-members-of-a-group)
- [Find the assets of one person before they leave](recipes/my-assets.md#find-the-assets-of-one-person-before-they-leave)

### Assets fields and JQL

- [Filter one Assets field by another field](recipes/fields-and-jql.md#filter-one-assets-field-by-another-field)
- [Show only assets that people may order or use](recipes/fields-and-jql.md#show-only-assets-that-people-may-order-or-use)
- [Find work items by an attribute of the linked asset](recipes/fields-and-jql.md#find-work-items-by-an-attribute-of-the-linked-asset)
- [Find tickets for devices that are out of warranty](recipes/fields-and-jql.md#find-tickets-for-devices-that-are-out-of-warranty)
- [Find work items whose device has since been retired](recipes/fields-and-jql.md#find-work-items-whose-device-has-since-been-retired)

### Owners

- [Find assets without an owner](recipes/ownership.md#find-assets-without-an-owner)
- [Find devices in use without an owner](recipes/ownership.md#find-devices-in-use-without-an-owner)
- [Find devices that still have an owner but are no longer in use](recipes/ownership.md#find-devices-that-still-have-an-owner-but-are-no-longer-in-use)

### Dates and replacement

- [Find devices past their replacement date that are still in use](recipes/lifecycle.md#find-devices-past-their-replacement-date-that-are-still-in-use)
- [Find devices due for replacement in the next N days](recipes/lifecycle.md#find-devices-due-for-replacement-in-the-next-n-days)
- [Find assets not scanned in the last 90 days](recipes/lifecycle.md#find-assets-not-scanned-in-the-last-90-days)
- [Find devices to replace by the end of next year](recipes/lifecycle.md#find-devices-to-replace-by-the-end-of-next-year)
- [Find devices without a replacement date](recipes/lifecycle.md#find-devices-without-a-replacement-date)
- [Find assets that were confirmed this month](recipes/lifecycle.md#find-assets-that-were-confirmed-this-month)
- [Find assets added this year](recipes/lifecycle.md#find-assets-added-this-year)

### Licences

- [Find licences that expired but are still marked active](recipes/licences.md#find-licences-that-expired-but-are-still-marked-active)
- [Find licences that expire this year](recipes/licences.md#find-licences-that-expire-this-year)
- [Find licences without an expiry date](recipes/licences.md#find-licences-without-an-expiry-date)
- [Find licences that nothing uses](recipes/licences.md#find-licences-that-nothing-uses)
- [Find expired licences that are linked to devices in use](recipes/licences.md#find-expired-licences-that-are-linked-to-devices-in-use)

### Data quality

- [Find assets with missing attributes](recipes/data-quality.md#find-assets-with-missing-attributes)
- [Find assets changed in the last 7 days](recipes/data-quality.md#find-assets-changed-in-the-last-7-days)
- [Find asset tags that do not follow your format](recipes/data-quality.md#find-asset-tags-that-do-not-follow-your-format)
- [Check a list of tags from a spreadsheet or delivery note](recipes/data-quality.md#check-a-list-of-tags-from-a-spreadsheet-or-delivery-note)
- [Find records that nobody has touched for months](recipes/data-quality.md#find-records-that-nobody-has-touched-for-months)
- [Find records without a model](recipes/data-quality.md#find-records-without-a-model)

### References and work items

- [Find all assets of one model](recipes/references.md#find-all-assets-of-one-model)
- [Find models that no asset uses](recipes/references.md#find-models-that-no-asset-uses)
- [Find assets with or without Jira work items](recipes/references.md#find-assets-with-or-without-jira-work-items)
- [Find all assets that point to any object of one type](recipes/references.md#find-all-assets-that-point-to-any-object-of-one-type)
- [Find objects with no links at all](recipes/references.md#find-objects-with-no-links-at-all)
- [Open several objects by key](recipes/references.md#open-several-objects-by-key)
- [Find devices with urgent tickets or incidents](recipes/references.md#find-devices-with-urgent-tickets-or-incidents)

If a query returns an error or nothing at all, check [AQL gotchas](gotchas.md) first.

## Where to run these queries

- **Object search:** open Assets, choose a schema and switch the search to AQL.
- **Assets object field:** the filter of the field uses the same syntax, so a request form can show only the right objects.
- **Jira search:** AQL goes inside `aqlFunction()` in JQL. See [Assets fields and JQL](recipes/fields-and-jql.md).
- **Dashboards:** [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) turns a query into a chart, counter or table.

The official reference is [Using Assets Query Language (AQL) syntax](https://support.atlassian.com/assets/docs/use-assets-query-language-aql/).

## Names used in the examples

Replace these names with yours:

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
| `Affected device` | Assets object field on a work item |

## Contribute

Open an issue if a query fails on your site or if you need a recipe for a task that is missing. Please remove company names, people and instance addresses from examples.

## Reuse

[CC BY 4.0](LICENSE). You may copy, translate and republish these recipes, also commercially, if you name **MOY Apps** and link to [moy-apps.com](https://moy-apps.com/). Running a query in your own Jira needs no credit.

MOY Apps maintains this repository. We build apps for Jira, Jira Service Management and Confluence: [website](https://moy-apps.com/?utm_source=github&utm_medium=referral&utm_campaign=jira-assets-aql-cookbook), [Marketplace](https://marketplace.atlassian.com/vendors/1224764), [app catalogue](https://github.com/MOY-Apps/moy-apps-catalog). Jira and Confluence are trademarks of Atlassian. This is not an official Atlassian project.
