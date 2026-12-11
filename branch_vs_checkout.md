Q. git branch asdf, git branch -c asdf, git switch .asdf or git checkout -c asdf, git checkout which way do you recommand best to use and standard

=>
I recommend using `git switch`**&#x20;for switching branches** and `git branch`**&#x20;for creating/listing branches**.

### **Standard commands to learn**

| Task               | Recommended command  |
| ------------------ | -------------------- |
| Create a branch    | `git branch asdf`    |
| Switch to a branch | `git switch asdf`    |
| Create + switch    | `git switch -c asdf` |
| List branches      | `git branch`         |
| Delete a branch    | `git branch -d asdf` |

### **What about the other commands?**

- `git checkout asdf` → Older way to switch branches.
- `git checkout -b asdf` → Older way to create + switch.
- `git branch -c asdf` → Copies an existing branch; it does NOT create a new branch in the usual sense.
- `git switch .asdf` → Not valid for switching to a branch named `asdf`.

### **My recommendation**

Learn these three and use them consistently:

```
git branch asdf       # Create
git switch asdf       # Switch
git switch -c asdf    # Create + switch
```

**Why?** Modern Git introduced `switch` to make branch switching clearer and safer than the overloaded `checkout` command.