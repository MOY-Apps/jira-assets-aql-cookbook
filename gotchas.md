# AQL gotchas

Behaviour we saw while testing the recipes on Jira Cloud on 2026-12-15. These queries either fail or, worse, return a wrong result without an error.

## `%` is not a wildcard in LIKE

`Name LIKE "%macbook%"` returned nothing, with no error. `Name LIKE "macbook"` found all three matching objects. `LIKE` already searches inside the value and ignores case.

## A parent object type does not include its children

`objectType = "Hardware Assets"` returned 0 objects, although its child types held seven. Use `objectType IN objectTypeAndChildren("Hardware Assets")`.

## Quotes go around now(), not inside it

| Query part | Result |
| --- | --- |
| `now(730d)` | Works |
| `"now(730d)"` | Works |
| `now("730d")` | Syntax error |

## `!=` also returns objects with an empty value

`"Asset Status" != "In Use"` returned laptops with another status and laptops with no status at all. If you want only laptops that have a status, add `AND "Asset Status" IS NOT EMPTY`.

## A wrong attribute name stops the whole query

An attribute that does not exist gives the error `No matching attribute for AQL clause`. Check the spelling in the object type configuration and put names with spaces in double quotes.

## There is no objectCount()

`objectCount(Owner) > 1` is a syntax error. AQL returns objects and does not count or group them. Read the total above the result list, or use a report.

## `==` is case sensitive, `=` is not

`Name == "macbook pro"` returned nothing for an object called "Macbook Pro". `Name = "macbook pro"` ignores case.

## Placeholders work in one field setting and not in the other

An Assets object field has two filters. **Filter issue scope (AQL)** accepts placeholders such as `${customfield_12345}`. Atlassian states that [placeholders cannot be used in **Filter scope (AQL)**](https://support.atlassian.com/assets/docs/use-placeholders-to-replace-information-depending-on-context/).

## JQL with AQL fails above 10,000 objects

`aqlFunction()` [returns an error](https://support.atlassian.com/assets/docs/assets-jql-functions/) when the AQL matches more than 10,000 objects. Name an object type and add a condition.
