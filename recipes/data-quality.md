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

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
