# Licences

## Find licences that expired but are still marked active

**Problem:** The expiry date has passed, but the record still says "Active", so reports count it as valid.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Licenses" AND "Expiration date" < now() AND Status = "Active"
```

**How it works:** The query compares the date with today and the status with "Active". Every result is either a licence nobody renewed or a record nobody updated after renewal.

**Adapt it:** Replace `Licenses`, `Expiration date` and the status name. The same query works for contracts, certificates and domains.

**Limits:** AQL only reads data. To change the status automatically, use a scheduled Jira Automation rule.

**Tested:** 2026-12-15, Jira Cloud.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
