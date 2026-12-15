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

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
