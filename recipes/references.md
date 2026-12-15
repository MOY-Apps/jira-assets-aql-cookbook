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

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
