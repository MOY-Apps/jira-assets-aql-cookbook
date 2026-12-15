# My assets and the reporter's assets

Show a person only the equipment that belongs to them, in a request form, in an agent view or in a list.

## Show the current user only their own assets

**Problem:** An employee reports a broken laptop and has to pick it from a list of every laptop in the company.

**Solution:**

```
objectType IN ("Laptops", "Phones") AND Owner = currentUser()
```

**How it works:** `currentUser()` is the person who is looking at the list. Put the query in the filter of the Assets object field on the request form, and each person sees only their own devices.

**Adapt it:** Replace `Owner` with your attribute. It must have the type User.

**Limits:** The person must be logged in. If your owner is a reference to an employee object instead of a Jira user, use the recipe below.

**Tested:** 2026-12-15, Jira Cloud. The query ran without an error, but our demo data had no matching object.

## Show assets when the owner is an employee object

**Problem:** Owners are stored as objects in a People or Employees type, so `currentUser()` finds nothing.

**Solution:**

```
objectType = "Laptops" AND "Owner"."Atlassian Account" = currentUser()
```

**How it works:** The dot goes from the laptop to the employee object and compares the User attribute stored there.

**Adapt it:** `Atlassian Account` stands for the User attribute of your employee object type. Every employee object needs it filled in.

**Limits:** An employee without this attribute sees an empty list.

**Tested:** Not tested. The syntax comes from [Atlassian's documentation](https://support.atlassian.com/assets/docs/use-assets-query-language-aql/).

## Show the reporter's assets to an agent

**Problem:** An agent opens a request and wants to choose from the reporter's devices, not from their own.

**Solution:**

```
objectType IN ("Laptops", "Phones") AND Owner = currentReporter()
```

**How it works:** `currentReporter()` is the reporter of the work item that is open. Use it in **Filter issue scope (AQL)** of the Assets object field.

**Adapt it:** Use `currentUser()` on the customer portal and `currentReporter()` where agents work on behalf of someone else.

**Limits:** Atlassian states that the function works only when a work item is selected. It cannot be used in the general object search.

**Tested:** Not tested. The syntax comes from [Atlassian's documentation](https://support.atlassian.com/assets/docs/use-assets-query-language-aql/).

## Find assets that belong to members of a group

**Problem:** You need the equipment of one team, and the team exists as a Jira group.

**Solution:**

```
objectSchema = "Demo" AND Owner IN group("jira-administrators")
```

**How it works:** `group()` expands to the users in the group, and the query compares each of them with the User attribute.

**Adapt it:** Name several groups separated by commas: `group("finance", "legal")`.

**Limits:** The group is read now. People who left the group disappear from the result together with their devices.

**Tested:** 2026-12-15, Jira Cloud. The query ran without an error, but our demo data had no matching object.

## Find the assets of one person before they leave

**Problem:** Someone is leaving, and you need the list of what they have to return.

**Solution:**

```
objectSchema = "Demo" AND objectType IN objectTypeAndChildren("Hardware Assets") AND Owner = "Jane Doe"
```

**How it works:** The query covers all device types under the parent type and filters by one owner.

**Adapt it:** In a Jira Automation rule, take the person from the offboarding request with a smart value instead of typing the name.

**Limits:** Two people can have the same display name. Check the result before you collect the devices.

**Tested:** 2026-12-15, Jira Cloud.

---

Want a query from this page as a counter, chart or table on a Jira dashboard? [Assets Gadgets](https://github.com/MOY-Apps/moy-apps-catalog/blob/main/apps/assets-gadgets.md) by MOY Apps takes the same AQL.
