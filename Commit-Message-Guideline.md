# Github Commit Messages Guideline

## 1. Commit Message Format
```
<type>(<scope>): <short summary>
```

Example of how to use
```
feat(profile): add POST /profile endpoint for student and employer
```

---

## 2. Allowed `<type>`

Type | When to Use
-- | --
feat | New feature for users (API endpoint, service, etc.)
fix | Bug fix
docs | Documentation changes only
style | Code style changes (formatting, no logic change)
refactor | Code restructure without changing behavior
test | Adding or updating tests
chore | Build process, tooling, dependencies, configs (no code change)
revert | Revert a previous commit

---

## 3. `<scope>` Guidelines

`<scope>` is recommended.
Use the folder, feature, or module name. 

For example: `profile`, `degree-type`, `jobs`, `auth`, `config`, `db`, `routes`, `service`.

---

## 4. Summary Line

Limit to 50 characters if possible (max ~72).

Use imperative mood: add, fix, update, not added, fixed.

---

## 5. Another Examples
```
feat(profile): implement GET /profiles endpoint
fix(db): correct foreign key on Resume model
refactor(services): extract prisma client to singleton util
test(profile): add integration tests for PATCH /profile
docs(readme): add instructions for running migrations
```
---
