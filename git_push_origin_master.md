Remember one simple rule:
**In&#x20;**`git push origin master`**, Git pushes your local&#x20;**`master`**&#x20;branch to GitHub's&#x20;**`master`**&#x20;branch.**

It doesn't matter which branch you are currently standing on!

Suppose you have two local branches:
- `master`
- `dev`

And two remote branches on GitHub:
- `origin/master`
- `origin/dev`

| Your current branch | Command                  | What gets pushed                 |
| ------------------- | ------------------------ | -------------------------------- |
| `dev`               | `git push origin master` | Local `master` → GitHub `master` |
| `dev`               | `git push origin dev`    | Local `dev` → GitHub `dev`       |
| `master`            | `git push origin master` | Local `master` → GitHub `master` |
| `master`            | `git push origin dev`    | Local `dev` → GitHub `dev`       |

### **How to remember?**
Think of it this way:
- `origin` = WHERE (GitHub)
- `master` / `dev` = WHAT (which local branch to push, and normally the same-named remote branch)

**Your current branch does not decide what gets pushed. The command decides.**
That's the key!


