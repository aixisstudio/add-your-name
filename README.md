# Add Your Name

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

Your first merged pull request, guaranteed - if you follow the steps. This repo exists for exactly one purpose: getting you through the fork-branch-commit-push-PR cycle once, so the second time is not scary.

## The steps (no shortcuts, no fear)

**1. Fork this repository** - the Fork button, top right.

**2. Clone your fork:**

```
git clone https://github.com/YOUR-USERNAME/add-your-name.git
cd add-your-name
```

**3. Create a branch:**

```
git checkout -b add-YOUR-USERNAME
```

**4. Open `Contributors.md`** (exact capitalization) and add one line at the bottom of the list:

```
- [@your-username](https://github.com/your-username) - Your city, country
```

**5. Commit and push:**

```
git add Contributors.md
git commit -m "add YOUR-USERNAME to contributors"
git push origin add-YOUR-USERNAME
```

**6. Open the pull request** - GitHub will show a yellow banner on your fork. Click it, then click Create pull request. Done.

## What happens next

A workflow checks that your PR changes **only** `Contributors.md`, then merges it automatically within a minute. If you touch any other file it will ask you to edit your PR. Keep the change to that one file. You are now an open-source contributor with a merged PR in your profile. Nobody can take that away.

## Common mistakes (so you skip them)

- **Editing the fork you do not have**: you cannot push to this repo directly. Fork first, always.
- **Working on main**: use a branch. Maintainers merge branches, not main-to-main chaos.
- **Wrong filename**: it is `Contributors.md`, not `CONTRIBUTORS.md` or `contributors.md`.
- **Joining lines**: put your entry on its own new line.
- **One PR per person**: the point is the exercise, not collecting lines.

## Why this works

The first PR is never about the code - it is about proving to yourself that the machinery is not hostile. Everything after this one is just variations on a loop you now know. Welcome in.
