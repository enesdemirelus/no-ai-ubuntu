**1. Install git**

```
sudo apt update
sudo apt install git
```

**2. Set your name and email** (use the email on your GitHub account)

```
git config --global user.name "Enes Demirel"
git config --global user.email "you@example.com"
```

**3. Create an SSH key**

```
ssh-keygen -t ed25519 -C "you@example.com"
```

**4. Copy your public key**

```
cat ~/.ssh/id_ed25519.pub
```

**5. Add it to GitHub**

In your browser, go to GitHub > Settings > SSH and GPG keys > New SSH key. Give it a title like "enes-lab", paste the key, and save.

**6. Test it**

```
ssh -T git@github.com
```
