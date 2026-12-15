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

## Find licences that expire this year

**Problem:** You want to plan renewals for the whole year in one list.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Licenses" AND "Expiration date" >= startOfYear() AND "Expiration date" < endOfYear()
```

**How it works:** The two functions move to the next year on their own, so a saved query stays correct.

**Adapt it:** Use `startOfMonth()` and `endOfMonth()` for a monthly list, or `now()` and `now(90d)` for the next 90 days.

**Limits:** Licences that already expired this year are included. Replace `startOfYear()` with `now()` to leave them out.

**Tested:** 2026-12-15, Jira Cloud.

## Find licences without an expiry date

**Problem:** A licence without a date is never renewed on time, because no reminder can find it.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Licenses" AND "Expiration date" IS EMPTY
```

**How it works:** `IS EMPTY` returns records where nobody entered a date.

**Adapt it:** Perpetual licences have no expiry date. If you store the licence type, add `AND "License Type" != "Perpetual"`.

**Limits:** The query cannot tell a forgotten date from a licence that never expires.

**Tested:** 2026-12-15, Jira Cloud. The query ran without an error, but our demo data had no matching object.

## Find licences that nothing uses

**Problem:** You pay for software, but no device or person is linked to it.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Licenses" AND object NOT HAVING inboundReferences()
```

**How it works:** Devices point to licences. `NOT HAVING inboundReferences()` keeps the licences that no object points to.

**Adapt it:** If your licences point to people instead, check that attribute: `"Assigned to" IS EMPTY`.

**Limits:** No link in Assets does not prove that nobody uses the software. Ask the owner before you cancel.

**Tested:** 2026-12-15, Jira Cloud.

## Find expired licences that are linked to devices in use

**Problem:** An expired licence on a device that people work with is a compliance risk.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Licenses" AND "Expiration date" < now() AND object HAVING inboundReferences("Asset Status" = "In Use")
```

**How it works:** The condition inside `inboundReferences()` applies to the device that points to the licence.

**Adapt it:** Add an object type inside the brackets to check laptops only: `inboundReferences(objectType = "Laptops" AND "Asset Status" = "In Use")`.

**Limits:** It works only if devices reference licences.

**Tested:** 2026-12-15, Jira Cloud. The query ran without an error, but our demo data had no matching object.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
