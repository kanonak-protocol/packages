# A key was lost or stolen

**First, see where you stand.** In your packages' repository, `kanonak keys show` says which level you have. On a new computer, install the command with `npm install -g @kanonak-protocol/cli`, and fetch the repository again. If it has the signing workflow in `.github/workflows`, you publish from GitHub.

| What happened | What to do |
|---|---|
| Somebody got into your GitHub account, your website or your computer, or your everyday key leaked | [Somebody may have my everyday key](#somebody-may-have-my-everyday-key). With One key, [the same, with One key](#the-same-with-one-key) |
| Your computer was stolen | The same. **If your password manager was open on it, or a root key was saved there,** then [replace the root key](#replace-a-root-key) too |
| Somebody who had a root key has left | Both: [Somebody may have my everyday key](#somebody-may-have-my-everyday-key), which locks them out, then [replace the root key](#replace-a-root-key) |
| One root key was lost or stolen | [Replace a root key](#replace-a-root-key) |
| Every copy of your only root key is gone, or two of your three | [Start again](#start-again) |
| Your computer broke, and nobody else has it | [My computer broke](#my-computer-broke) |

**On this page, "publish" means all of it,** since nothing changes for anyone until then:

- **From GitHub:** commit, get it merged into your main branch, and see the run under the Actions tab pass
- **From anywhere else:** commit, run `kanonak publish` as you always do, and put the new `site` folder on your website

**Work on a computer you trust,** never one somebody may have got into. When a command needs a root key, save it from where you keep it to a file outside your repository, such as `../root-key.txt`.

## Somebody may have my everyday key

For Root key and Two root keys.

1. **Take the key out of where you publish first,** so that an undo that's half done can't sign the thief's version. On GitLab or another service, delete its secret variable. On GitHub:

```bash
gh secret delete KANONAK_SIGNING_KEY --env publish
```

2. **Lock them out.** Go through all of these:
   - **Passwords,** with two-factor sign-in, for everyone who can change your repository or your website, and for any password manager they could have opened
   - **On GitHub,** each person's other sessions, access tokens, SSH keys and authorized apps, which a new password doesn't end
   - **In the repository,** its deploy keys, and anybody who shouldn't be there
   - **The rules,** that changes reach your main branch only by an approved pull request
3. **Undo what they did, and merge it.** Fetch the newest from GitHub, and look at what changed since you last knew it was right: the workflow files, your packages and `kanonak-keys.json`. Undo everything that none of you did. The run that follows says it has no key, and that's right for now
4. **Replace the key.** Leave out `--github` if you publish from elsewhere. With Two root keys, name two files, with a space between:

```bash
kanonak keys replace-everyday --root-key ../root-key.txt --github
```

5. **Without `--github`,** the command says where it saved the new key. Put it where you publish, as `KANONAK_SIGNING_KEY`, in place of the old one
6. **Publish.** This signs all your versions again. From then on, the old key counts for nothing with anyone who checks
7. **Delete the root key's file.** This hasn't changed your root key. If nobody could have seen it, the copies you kept are still good
8. **If the thief published a version, say which one,** where people already know you. Signing can't take it back from whoever installed it

## The same, with One key

**Be quick: the thief has the only key you have.** If they can change your website, they could replace it before you do.

1. **Do steps 1 to 3 above**
2. **Replace the key,** with the copy you kept, saved as `../old-key.txt`. Add `--github` if you publish from there:

```bash
kanonak keys replace-everyday --root-key ../old-key.txt
```

3. **Keep a copy of the new key** in your password manager. The command says where it saved it. **It's now the only key that can replace itself**
4. **Without `--github`,** put the new key where you publish, as `KANONAK_SIGNING_KEY`
5. **Publish.** Only then, delete the old key everywhere you kept it
6. **If the thief published a version, say which one,** where people already know you

**You can't always tell whether the thief got there first.** If people say your packages are refused after this, they did: [start again](#start-again). Do that too if you kept no copy.

**When it's over, move to Root key,** so one stolen key can't do this again: [Move up a level](signing.md#move-up-a-level).

## Replace a root key

**You still have a copy of the same key, and nobody else could have the lost one?** Make another copy, and stop here. With Two root keys, each of the three is a different key, so a colleague's isn't a copy of yours.

**If it may be stolen, do this now.** Until you've published, the stolen one still counts.

1. **Make the new key:**

| Level | What to give it | Command |
|---|---|---|
| **Root key** | Your copy of the one you're replacing | `kanonak keys replace-root --root-key ../root-key.txt` |
| **Two root keys** | The two you're **keeping**. It replaces the third | `kanonak keys replace-root --root-key ../root-1.txt ../root-2.txt` |

2. **Put the new key away.** The command says where it saved it:
   - **Root key:** in your password manager, and one other place
   - **Two root keys:** with whoever had the one it replaces, or whoever takes over from them, and nowhere near the other two. Hand it over in person if you can, never by email or chat
3. **Publish**
4. **Only then,** delete the files, and every copy of the key you replaced

**Two of your three were stolen?** Whoever has both can replace your keys, so be quick. You need two to change anything:

- **You have the safe one, and a copy of one stolen one:** give it those two, which replaces the other stolen one. Publish. Then give it the safe one and the new one, which replaces the last stolen one. Publish again
- **You have fewer:** [start again](#start-again) now

## Start again

For when you have too few keys left to change anything. **If they're lost and nobody has them,** and your everyday key still works, nothing breaks today, and you have until the date `kanonak keys show` gives. **If they're stolen, do it now.**

1. **If they were stolen,** do steps 1 to 3 of [Somebody may have my everyday key](#somebody-may-have-my-everyday-key) first
2. **Note your level,** from `kanonak keys show`
3. **Delete `kanonak-keys.json`.** If the folder your old keys were saved in is still on your computer, move it somewhere else
4. **Make new keys.** Add `--two-root-keys` or `--one-key` if you want that level, and leave out `--github` if you publish from elsewhere:

```bash
kanonak keys create example.com --github
```

5. **Put them away,** as in [Sign your packages](signing.md), and publish
6. **Tell people, somewhere they already know you.** Everyone who checks is asked whether the new key is really yours, and their automatic builds stop until they've said so. **Until then, their computers still believe the old keys.** A thief who has those needs your website to use them, so keep it locked
7. **Then delete the old keys,** wherever you find them

**If a stranger has your domain too,** get it back first. If you can't, publish under a new one, and tell people.

## My computer broke

**Was it stolen, or could anybody else have it?** Then go back to the table at the top.

| How you publish | What to do |
|---|---|
| **From GitHub** | Nothing, if your root key is safely somewhere else. If it was only on that computer, [start again](#start-again) |
| **From elsewhere,** with Root key or Two root keys | Make a new everyday key: steps 4 to 7 of [Somebody may have my everyday key](#somebody-may-have-my-everyday-key) |
| **With One key** | Use the copy you kept, as `KANONAK_SIGNING_KEY`. With no copy, [start again](#start-again) |
