# Assets fields and JQL

Make one field depend on another, and find work items by something that is stored in Assets.

## Filter one Assets field by another field

**Problem:** The request form has a Location field and a Device field. The Device list should show only devices at the chosen location.

**Solution:**

```
objectType = "Laptops" AND "Location" IN (${customfield_12345${0}})
```

**How it works:** `${customfield_12345}` is replaced by the value of that field on the work item. The `${0}` inside means all values, separated by commas. Enter the query in **Filter issue scope (AQL)** of the Device field.

**Adapt it:** Replace `12345` with the ID of your Location field. Admins see the ID in the address bar when they open the field settings.

**Limits:** Placeholders do not work in the **Filter scope (AQL)** setting of the same field, only in **Filter issue scope**. The field used in the placeholder must be on the same form.

**Tested:** Not tested. The syntax comes from [Atlassian's documentation](https://support.atlassian.com/assets/docs/use-placeholders-to-replace-information-depending-on-context/).

## Show only assets that people may order or use

**Problem:** The picker also offers retired and lost devices.

**Solution:**

```
objectType = "Laptops" AND "Asset Status" IN ("In Use", "In Stock")
```

**How it works:** The status list limits the picker to devices that still matter. Put it in **Filter scope (AQL)** because it is the same for every work item.

**Adapt it:** List the statuses that make sense for the form: stock only for new orders, in use only for incidents.

**Limits:** Work items that point to a device whose status changed later no longer match the filter. The last recipe on this page finds them.

**Tested:** 2026-12-15, Jira Cloud, in the object search.

## Find work items by an attribute of the linked asset

**Problem:** You want all tickets about one model, department or location, and that information is stored in Assets, not on the ticket. This is JQL, not AQL.

**Solution:**

```
"Affected device" IN aqlFunction("objectType = \"Laptops\" AND \"Model Name\" = \"Macbook\"")
```

**How it works:** `aqlFunction()` runs the AQL inside JQL and returns the work items whose Assets field holds one of the found objects. Quotes inside the AQL need a backslash.

**Adapt it:** Replace `Affected device` with the name of your Assets object field. If two fields share the name, use the ID: `cf[12345]`.

**Limits:** The function works only with Assets object fields. Jira returns an error if the AQL matches more than 10,000 objects, so always name an object type.

**Tested:** 2026-12-15, Jira Cloud. Jira accepted the query, but our test field had no matching work items.

## Find tickets for devices that are out of warranty

**Problem:** You want to see how much support time goes into devices that should have been replaced. This is JQL.

**Solution:**

```
"Affected device" IN aqlFunction("objectType = \"Laptops\" AND \"Refresh Date\" < now()") AND created >= -90d
```

**How it works:** The AQL finds the devices, and the rest of the JQL limits the tickets to the last 90 days. Save it as a filter and use it in any dashboard gadget.

**Adapt it:** Change the date attribute and the period.

**Limits:** The device is judged by its date today, not by the date when the ticket was created.

**Tested:** 2026-12-15, Jira Cloud. Jira accepted the query, but our test field had no matching work items.

## Find work items whose device has since been retired

**Problem:** A field filter allows only active devices, so tickets about devices that were retired later do not show up in a normal search. This is JQL.

**Solution:**

```
"Affected device" IN aqlFunctionWithoutFilterScope("objectType = \"Laptops\" AND \"Asset Status\" = \"Retired\"")
```

**How it works:** `aqlFunctionWithoutFilterScope()` works like `aqlFunction()` but ignores the filter scope of the field.

**Adapt it:** Use your own status names, for example Disposed or Lost.

**Limits:** It does not change permissions and searches only the schema selected for the field.

**Tested:** 2026-12-15, Jira Cloud. Jira accepted the query, but our test field had no matching work items.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
