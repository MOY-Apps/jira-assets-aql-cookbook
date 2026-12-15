# References and work items

## Find all assets of one model

**Problem:** A vendor recalls a model and you need every device of that model.

**Solution:**

```
objectSchema = "Demo" AND "Model Name".Name = "Macbook"
```

**How it works:** `Model Name` is a reference to another object. The dot follows the reference and compares an attribute of the referenced object, here its `Name`.

**Adapt it:** Use any attribute of the model after the dot, for example a vendor or a model ID. `"Model Name" = "Macbook"` returned the same objects in our test.

**Limits:** Devices without a model reference are not returned.

**Tested:** 2026-12-15, Jira Cloud.

## Find models that no asset uses

**Problem:** The model list has grown, and you want to remove entries that no device points to.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Hardware Models" AND object NOT HAVING inboundReferences(objectType = "Laptops")
```

**How it works:** `inboundReferences()` looks at objects that point to the model. `NOT HAVING` keeps the models that no laptop points to.

**Adapt it:** Leave the brackets empty, `inboundReferences()`, to find models that nothing points to at all. Do this before you delete anything: in our demo schema the query above returned a phone model that is still used by two phones.

**Limits:** Only references inside Assets count. A model mentioned in a text field is not a reference.

**Tested:** 2026-12-15, Jira Cloud.

## Find assets with or without Jira work items

**Problem:** You want to see which devices cause work and which have never had a ticket.

**Solution:** Laptops with open work items:

```
objectSchema = "Demo" AND objectType = "Laptops" AND object HAVING connectedTickets(statusCategory != Done)
```

Laptops without any work items:

```
objectSchema = "Demo" AND objectType = "Laptops" AND object NOT HAVING connectedTickets()
```

**How it works:** `connectedTickets()` takes a JQL query and returns the objects linked to matching work items through an Assets object field.

**Adapt it:** Put any JQL inside the brackets, for example `connectedTickets(created >= -90d)`.

**Limits:** Atlassian states that `connectedTickets()` does not work in the Assets macro in Confluence. Its documentation also asks for a JQL argument, although the empty form worked on our site.

**Tested:** 2026-12-15, Jira Cloud.

## Find all assets that point to any object of one type

**Problem:** You want every device that has a model, whichever model it is.

**Solution:**

```
objectSchema = "Demo" AND object HAVING outboundReferences(objectType = "Hardware Models")
```

**How it works:** `outboundReferences()` looks at the objects that the asset points to. `inboundReferences()` looks the other way.

**Adapt it:** Put any condition inside the brackets, for example a vendor: `outboundReferences(objectType = "Vendors" AND Name = "Dell")`.

**Limits:** It does not matter which attribute holds the reference. If an asset points to the type through two attributes, use dot notation to choose one.

**Tested:** 2026-12-15, Jira Cloud.

## Find objects with no links at all

**Problem:** Objects that are linked to nothing are often leftovers from an import.

**Solution:**

```
objectSchema = "Demo" AND object NOT HAVING inboundReferences() AND object NOT HAVING outboundReferences()
```

**How it works:** The first condition removes objects that something points to, the second removes objects that point to something.

**Adapt it:** Run it for one object type at a time and start with the types that should always be linked.

**Limits:** References in your schema only. A user attribute is not a reference, so a laptop with an owner but no model is in the result.

**Tested:** 2026-12-15, Jira Cloud.

## Open several objects by key

**Problem:** A colleague sent you a list of object keys.

**Solution:**

```
Key IN ("DEMO-101", "DEMO-102", "DEMO-103")
```

**How it works:** `Key` works for every object type, so no schema or type is needed.

**Adapt it:** For one object, use `Key = "DEMO-101"`.

**Limits:** Objects you have no permission to see are not returned, and there is no message about them.

**Tested:** 2026-12-15, Jira Cloud.

## Find devices with urgent tickets or incidents

**Problem:** You want to see which devices cause serious trouble.

**Solution:**

```
objectSchema = "Demo" AND objectType = "Laptops" AND object HAVING connectedTickets(issuetype = Incident OR priority IN (High, Highest))
```

**How it works:** The text inside `connectedTickets()` is JQL. The query returns the devices that are linked to at least one matching work item.

**Adapt it:** Add a period: `connectedTickets(issuetype = Incident AND created >= -30d)`.

**Limits:** The result does not show how many tickets each device has.

**Tested:** 2026-12-15, Jira Cloud. The query ran without an error, but our demo data had no matching object.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
