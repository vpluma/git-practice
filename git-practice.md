# Git Push and Pull Practice

This file is both the instructions and the test document. You will push it to
GitHub from one directory, then pull it into another directory on the same laptop.

    ~/git-practice/push-copy  --push-->  GitHub  --pull-->  ~/git-practice/pull-copy

- `push-copy` is where you edit and push.
- `pull-copy` stands in for a server: it only pulls.

Replace `YOUR-USERNAME` with your GitHub username wherever it appears.

## Part 1: One-time setup

### 1. Install Git and check your identity

```bash
sudo apt update
sudo apt install -y git openssh-client
git config --global user.name
git config --global user.email
```

If the last two commands print your name and email, go to step 2. If they print
nothing, set them:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 2. Check your SSH connection to GitHub

```bash
ssh -T git@github.com
```

The first time, you are asked to trust the host. Compare the fingerprint with the
one in GitHub's documentation, then type `yes`.

- "Hi YOUR-USERNAME! You've successfully authenticated..." means you are ready.
  Go to step 3.
- "Permission denied (publickey)" means you need to add a key, as below.

See whether you already have a key:

```bash
ls ~/.ssh/*.pub
```

If no `id_ed25519.pub` is listed, create one. If you are ever asked to overwrite
an existing key, answer `n`.

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Show the public key and copy the whole line:

```bash
cat ~/.ssh/id_ed25519.pub
```

On GitHub: **Settings > SSH and GPG keys > New SSH key**, paste it, and save.
Only share the `.pub` file, never the one without `.pub`.
Run `ssh -T git@github.com` again to confirm.

### 3. Create an empty repository on GitHub

1. Go to https://github.com/new
2. Repository name: `git-practice`
3. Visibility: **Private**
4. Leave README, .gitignore and license **off**. The repository must be empty.
5. Click **Create repository**

## Part 2: First push

### 4. Create the push directory and add this file

This assumes the file was saved to `~/Downloads`.

```bash
mkdir -p ~/git-practice/push-copy
cd ~/git-practice/push-copy
cp ~/Downloads/git-practice.md .
git init -b main
```

### 5. Commit and push

```bash
git add git-practice.md
git commit -m "Add practice document"
git remote add origin git@github.com:YOUR-USERNAME/git-practice.git
git push -u origin main
```

**Check:** refresh the repository page on GitHub. You should see this file.

## Part 3: Set up the second directory

### 6. Clone once

A new directory needs `git clone` the first time. After that, use `git pull`.

```bash
cd ~/git-practice
git clone git@github.com:YOUR-USERNAME/git-practice.git pull-copy
ls pull-copy
```

**Check:** `git-practice.md` is listed.

## Part 4: The push and pull cycle (repeat this part)

### 7. Change the file and push

```bash
cd ~/git-practice/push-copy
echo "- Test edit: $(date)" >> git-practice.md
git status
git diff
git add git-practice.md
git commit -m "Add a test edit"
git push
```

### 8. Pull the change

Look at the end of the file before and after the pull:

```bash
cd ~/git-practice/pull-copy
tail -n 3 git-practice.md
git pull
tail -n 3 git-practice.md
```

**Check:** your new "Test edit" line appears only after `git pull`.

### 9. Confirm both directories match

```bash
diff ~/git-practice/push-copy/git-practice.md ~/git-practice/pull-copy/git-practice.md && echo "They match"
```

Repeat steps 7 to 9 until they feel automatic.

## If something goes wrong

| Message | What to do |
| --- | --- |
| `Permission denied (publickey)` | Redo step 2. |
| `remote origin already exists` | `git remote set-url origin git@github.com:YOUR-USERNAME/git-practice.git` |
| `Repository not found` | Check the username and repository name with `git remote -v`. |
| `src refspec main does not match any` | Nothing is committed yet, or the branch has another name. Check `git status`. |
| `rejected ... fetch first` | GitHub has commits you don't. Run `git pull`, then `git push`. |
| `local changes would be overwritten by merge` | You edited `pull-copy`. To discard that edit: `git restore git-practice.md`, then `git pull`. |

## Start over

This permanently deletes both practice directories on your laptop:

```bash
rm -rf ~/git-practice
```

To delete the GitHub copy: repository **Settings > General > Danger Zone >
Delete this repository**.

## Practice log

Your test edits appear below this line.

