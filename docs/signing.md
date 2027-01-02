# Sign your packages

A signature lets anyone who uses your package check that it's yours, and that nobody changed it on the way. Signing is your choice. Once you sign, everyone who checks refuses a copy of your package that has no signature.

**Three words used throughout:**

- **Your domain** is your name as a publisher, and the address of the website your packages are served from. This page uses `example.com`: type yours instead
- **Your everyday key** signs each version. It's a line of secret text, and whoever has it can sign as you
- **Your root key** signs no packages. It's the only thing that can replace your everyday key, so you keep it somewhere else. At the level called One key, you have none: one key does both

**You need the `kanonak` command:** `npm install -g @kanonak-protocol/cli`.

## Choose a level

| Level | What you have | Good for |
|---|---|---|
| **One key** | One key that does everything | A first try, from your own computer |
| **Root key** | An everyday key, and one root key | Most publishers |
| **Two root keys** | An everyday key, and three root keys. Replacing a key takes any two of the three | Companies, and widely used packages |

**Not sure? Choose Root key.** It's what you get if you ask for nothing else. You can [move up](#move-up-a-level) later, and your users do nothing.

What each level protects, for people who check signatures:

| If this happens | One key | Root key | Two root keys |
|---|---|---|---|
| Somebody passes on a changed copy | Safe | Safe | Safe |
| Your everyday key is stolen | Safe if you replace it before the thief does | Safe once you replace it | Safe once you replace it |
| It's stolen, and the thief can change your website too | **They can take over your name** | Safe once your website is yours again and you replace the key | The same |
| You lose your everyday key | Safe only if you kept a copy | Safe | Safe |
| A root key is stolen | | Replace it at once, before the thief does | Safe: one alone is no use |
| You lose a root key | | Safe only if you kept a copy | Safe: the other two replace it |

## Publish from GitHub

**Before you start:**

- You administer the repository that holds your packages, and GitHub's own command, [`gh`](https://cli.github.com), is signed in
- **The repository is public, or on a paid plan.** GitHub's Free plan can't keep a secret to one branch of a private one. There, [publish from somewhere else](#publish-from-anywhere-else)
- **Changes reach your main branch only by a pull request that somebody else approves,** if there are several of you. Turn that rule on in the repository's settings, since whoever can change that branch can use your key

**1. Make your keys,** in your repository's folder. For three root keys, add `--two-root-keys`:

```bash
kanonak keys create example.com --github
```

Your everyday key goes into a GitHub secret that only your main branch can use, and isn't kept on your computer. Your root key is saved in a folder outside your repository, and the command says where.

**2. Put your root key away,** then delete the saved file:

- **One root key:** in your password manager, with a second copy somewhere else, such as a USB stick in a safe. **If you lose every copy, you can never replace a key**
- **Three root keys:** each with a different person, or in a different place, so no thief finds two together. Hand them over in person or through a shared password manager, never by email or chat

**3. Record what each version is built on.** This writes a small file beside each version, its release lock, which is what gets signed:

```bash
kanonak release-lock
```

**4. Add the signing workflow** from the signing Action's page, as `.github/workflows/publish.yml`, with your domain in it.

**5. Get it all onto your main branch:** the workflow, the release locks, and `kanonak-keys.json`, which says which keys are yours and holds nothing secret. From then on, every change to that branch signs and publishes. **To see that it worked,** open the run under your repository's Actions tab. Its summary says how many versions were signed.

**Be careful what else you put in that workflow.** GitHub hides a secret in its logs only when it's whole, so a step you don't know could print part of your key.

## Publish from anywhere else

**1. Make your keys.** For another level, add `--one-key` or `--two-root-keys`:

```bash
kanonak keys create example.com
```

**2. Put your keys away.** They're saved in a folder outside your packages, and the command says where. Save each root key as in step 2 above, and delete its file. With One key, keep a copy of that key the same way.

**3. Commit `kanonak-keys.json`.** It says which keys are yours, and holds nothing secret.

**4. Publish,** with the text of your everyday key in a variable named `KANONAK_SIGNING_KEY`. On GitLab or another build service, make it a secret variable of that name. On your own computer, set it from the saved file, using the folder the command named:

```bash
export KANONAK_SIGNING_KEY="$(cat ~/.kanonak/keys/example.com/everyday-key.txt)"
kanonak release-lock
kanonak publish --workspace . --publisher example.com --out site
```

The last line says how many versions were signed. **If the key is missing or wrong, nothing is published,** and it says why. Then put the folder `site` on your website, as you do today.

## Each new version

Run `kanonak release-lock`, commit what it writes with your version, and publish as before. If you forget, publishing stops and tells you.

## Once a year: renew

`kanonak keys show` says by when. **Put it in your calendar when you make your keys, since nothing reminds you.** Your keys stay the same, so the copies you kept are still good.

1. **Save your root key to a file outside your repository,** such as `../root-key.txt`
2. **Renew.** With Two root keys, name two files, with a space between. With One key, name that key's file:

```bash
kanonak keys renew --root-key ../root-key.txt
```

3. **Delete the file, commit `kanonak-keys.json`, and publish.** It counts only once it's on your website: from GitHub, that means merged, and the run passed

If you miss the date, people who check are asked whether to go on, and their automatic builds stop, until you renew.

## Move up a level

Your everyday key stays the same. Save the key you have now to a file outside your repository. That's your root key, or with One key, your only key:

```bash
kanonak keys raise-level --root-key ../root-key.txt
```

From One key, this gives you a root key. For three root keys, from either level, add `--two-root-keys`. **Put each new root key away** as you would the first time, commit `kanonak-keys.json`, and publish.

## If something goes wrong

**[A key was lost or stolen](lost-or-stolen-keys.md)** says what to do, for each level. **Somebody who had a root key leaves?** That page covers it too.

**You published a bad version?** Publish a fixed one, and tell people. Signing can't take a version back.

## Check what you install

**Checking is off until you turn it on.** Put this in the file `.kanonak/config.json` in your home folder:

```json
{ "checkSignatures": true }
```

Most of the time you'll see nothing. Where only you can judge, such as a publisher with a new key, it says what it found and goes on only if you type `yes`. A build with nobody to ask stops.

**A signature tells you** whose package it is, and that nobody changed it. **It doesn't tell you** that the package is any good, or who somebody is the first time you meet them.
