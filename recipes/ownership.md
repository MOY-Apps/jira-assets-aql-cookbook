# Ownership

## Find assets without an owner

**Problem:** Devices are in the inventory, but nobody is recorded as responsible for them.

**Solution:**

```
objectSchema = "Demo" AND objectType IN objectTypeAndChildren("Hardware Assets") AND Owner IS EMPTY
```

**How it works:** `objectTypeAndChildren()` covers the parent type and every child type, so one query checks laptops and phones together. `IS EMPTY` matches objects where the attribute has no value.

**Adapt it:** Replace `Demo`, `Hardware Assets` and `Owner`. If the attribute name contains a space, put it in double quotes: `"Assigned to" IS EMPTY`.

**Limits:** The query finds empty owners only. It does not find assets whose owner has left the company.

**Tested:** 2026-12-15, Jira Cloud.

## Find devices in use without an owner

**Problem:** A device is marked as in use, but nobody is recorded as using it.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Laptops" AND Owner IS EMPTY AND "Asset Status" = "In Use"
```

**How it works:** A device in stock may have no owner. A device in use should have one, so every result is a record to correct.

**Adapt it:** Add other statuses that require an owner with `"Asset Status" IN ("In Use", "In Repair")`.

**Limits:** The query trusts the status. A device that is really in a drawer but marked as in use shows up here too.

**Tested:** 2026-12-15, Jira Cloud. The query ran without an error, but our demo data had no matching object.

## Find devices that still have an owner but are no longer in use

**Problem:** A device was returned or retired, and the owner was never removed.

**Solution:**

```
objectSchema = "Demo" AND Owner IS NOT EMPTY AND "Asset Status" IS NOT EMPTY AND "Asset Status" != "In Use"
```

**How it works:** The first condition requires an owner. The other two keep devices whose status is filled in and is something other than in use.

**Adapt it:** Replace `!= "In Use"` with a list of the statuses that must not have an owner: `IN ("In Stock", "Retired")`.

**Limits:** Without `IS NOT EMPTY`, devices with no status would also be returned.

**Tested:** 2026-12-15, Jira Cloud.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
