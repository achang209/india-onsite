# Port User Story Template

Use this template to draft and refine your user stories. Keep your answers concise and specific, with numbers wherever possible. If you prefer a spreadsheet, feel free to turn each section into a column. A completed example is at the bottom.

---

## 1. The user story

> As a **[persona]**, I want to **[action in Port]**, so that **[outcome]**.

---

## 2. Personas

List every persona explicitly, even if they are already named in the story: the person asking, and anyone whose work changes.

- **Persona 1:** _[role], and how they are involved_
- **Persona 2:** _[role], and how they are involved (add more as needed)_

---

## 3. Before: how it works today

- **What they do today, in plain words:**
- **How long it takes:**
- **Baseline metric (tickets per year, and total time per ticket across everyone involved):** _[number] [unit], for example "100 tickets a year, 2 hours each"._

---

## 4. After: how it will work with Port

- **What they will do, in plain words:**
- **How long it will take:**
- **Target metric:** _[number] [unit], in the same units as your baseline, so the improvement can be measured._

---

## 5. Effort and impact

**Effort size:** _Small / Medium / Large / Extra large_

**Impact size:** _Low / Medium / High_

### Sizing guide

**Effort** is the calendar time to deliver a first usable version.

| Size | Time to first usable version |
| --- | --- |
| Small | 1 to 2 weeks |
| Medium | 2 to 4 weeks |
| Large | 1 to 2 months |
| Extra large | More than 2 months. **Split the story into smaller ones.** |

**Impact** is how many people the story affects, or how much it saves. These are starting points; adjust them to the size of your organization.

| Size | People affected | Or, in your After metric |
| --- | --- | --- |
| Low | One team | A small number of hours or tickets saved per year |
| Medium | Several teams or a department | A meaningful number of hours or tickets saved per year |
| High | Most of engineering, or a company-wide process | A large number of hours or tickets saved per year |

---

## 6. Check yourself

- [ ] Are all the personas named, both the person asking and anyone whose work changes?
- [ ] Does the story start from a real pain someone feels today?
- [ ] Does the Before have a baseline number?
- [ ] Does the After use the same units as the Before?
- [ ] Is it small enough to ship in a first iteration?
- [ ] Do you know which data and integrations Port needs for it?

---

## Example

**Story:** As an engineer, I want to request a new database through self-service, so that it is provisioned in minutes, not months, without a DevOps engineer writing Terraform and provisioning it by hand.

**Personas:**
- Engineer: requests the database
- DevOps engineer: writes the Terraform code and provisions the database

**Before:**
- Engineers fill in a static ServiceNow form, and a DevOps engineer writes the Terraform code and provisions the database by hand
- Takes up to 2 months to get a database
- Baseline metric: 100 tickets a year, 2 hours each across both engineers to create, refine and provision

**After:**
- Engineers submit a simple self-service form in Port
- Provisioned within minutes, with no manual approvals and no DevOps work per request
- Target metric: 200 hours saved per year (100 tickets × 2 hours)

**Effort size:** Medium (2 to 4 weeks). One self-service action with a simple request form.

**Impact size:** Medium. Several teams request databases, and it saves 200 hours a year.
