# Data quality

## Find assets with missing attributes

**Problem:** Reports are wrong because some records have no model or status.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Laptops" AND ("Model Name" IS EMPTY OR "Asset Status" IS EMPTY)
```

**How it works:** Each `IS EMPTY` checks one attribute, and `OR` returns the object if at least one of them is blank. The brackets keep the `OR` part separate from the schema and type conditions.

**Adapt it:** List the attributes your process requires. Use `AND` instead of `OR` inside the brackets to find records where all of them are blank.

**Limits:** The result does not say which attribute is blank, so show these attributes as columns. AQL has no function for finding duplicate values.

**Tested:** 2026-12-15, Jira Cloud.

## Find assets changed in the last 7 days

**Problem:** You want to review recent edits, for example after an import.

**Solution:**

```
objectSchema = "Demo" AND Updated > now(-7d)
```

**How it works:** Every object has the system attributes `Created` and `Updated`. `now(-7d)` is the moment seven days ago.

**Adapt it:** Use `Created > now(-7d)` for new objects only. Add `objectType = "Laptops"` to narrow the list.

**Limits:** The query shows that an object changed, not what changed or who changed it. Open the history of the object for that.

**Tested:** 2026-12-15, Jira Cloud.

## Find asset tags that do not follow your format

**Problem:** Most tags look like LT-1015, but some were typed by hand and cannot be found by search or scanner.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Laptops" AND "Asset Tag" IS NOT EMPTY AND "Asset Tag" NOT LIKE "LT-"
```

**How it works:** `NOT LIKE` keeps values that do not contain the prefix. `IS NOT EMPTY` leaves out records without a tag, which are a separate problem.

**Adapt it:** Replace `LT-` with your prefix. Use `startswith` to list the correct ones.

**Limits:** AQL has no regular expressions, so it checks the prefix and not the number of digits. To check the full format, use an expression from [jira-regex-patterns](https://github.com/MOY-Apps/jira-regex-patterns).

**Tested:** 2026-12-15, Jira Cloud.

## Check a list of tags from a spreadsheet or delivery note

**Problem:** You have a list of tags and want to know which of them are in Assets.

**Solution:**

```
objectSchema = "Demo" AND "Asset Tag" IN ("LT-1015", "LT-1043", "LT-9999")
```

**How it works:** The query returns every object whose tag is in the list. If three tags go in and two objects come out, one is missing.

**Adapt it:** Build the list in a spreadsheet: put quotes around each value and join them with commas. Serial numbers work the same way.

**Limits:** AQL does not say which value was not found. Compare the result with your list.

**Tested:** 2026-12-15, Jira Cloud.

## Find records that nobody has touched for months

**Problem:** Old records are often wrong records.

**Solution:**

```
objectSchema = "Demo" AND Updated < now(-90d)
```

**How it works:** `Updated` changes with every edit of the object. Records that have not changed for 90 days come back.

**Adapt it:** Use `now(-365d)` for a yearly cleanup. Add `AND "Asset Status" = "In Use"` to review active devices first.

**Limits:** An import that rewrites values can change `Updated` without anyone checking the record.

**Tested:** 2026-12-15, Jira Cloud.

## Find records without a model

**Problem:** Reports by model are incomplete, because some devices have no model.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Laptops" AND "Model Name" IS EMPTY
```

**How it works:** An empty reference is treated like any other empty attribute.

**Adapt it:** Use it for any reference your reports group by: location, department, vendor.

**Limits:** It finds missing models, not wrong ones.

**Tested:** 2026-12-15, Jira Cloud.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
