# Lifecycle and replacement

## Find devices past their replacement date that are still in use

**Problem:** A device should have been replaced, but someone still works on it.

**Solution:**

```
objectSchema = "Demo" AND objectType IN objectTypeAndChildren("Hardware Assets") AND "Refresh Date" < now() AND "Asset Status" = "In Use"
```

**How it works:** `now()` is the current date and time, so the query stays correct without editing. The status condition removes devices that are already back in stock or disposed of.

**Adapt it:** Replace `Refresh Date` with your warranty, lease or end-of-life date, and `In Use` with your own status name.

**Limits:** Devices with an empty date are not returned. Find them with `"Refresh Date" IS EMPTY`.

**Tested:** 2026-12-15, Jira Cloud.

## Find devices due for replacement in the next N days

**Problem:** You need a purchasing list before the devices reach their replacement date.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Laptops" AND "Refresh Date" > now() AND "Refresh Date" < now(730d)
```

**How it works:** `now(730d)` means 730 days from now. Together the two conditions form a window that moves forward every day.

**Adapt it:** Change `730d` to `30d`, `90d` or any other period. Atlassian documents `m` for minutes, `h` for hours, `d` for days and `w` for weeks. Use the same pattern for warranties and contracts.

**Limits:** Write `now(730d)` or `"now(730d)"`. The form `now("730d")` returns a syntax error.

**Tested:** 2026-12-15, Jira Cloud.

## Find assets not scanned in the last 90 days

**Problem:** The inventory says the device exists, but nobody has confirmed it for months.

**Solution:**

```
objectSchema = "Demo" AND objectType IN objectTypeAndChildren("Hardware Assets") AND (Scanned IS EMPTY OR Scanned < now(-90d))
```

**How it works:** `now(-90d)` is the moment 90 days ago. The `IS EMPTY` part adds assets that were never scanned, which a date comparison alone would leave out.

**Adapt it:** Replace `Scanned` with the attribute your audit or discovery tool updates.

**Limits:** The result is only as good as the process that fills the attribute. `Updated` is not a substitute, because any edit to the object changes it.

**Tested:** 2026-12-15, Jira Cloud.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
