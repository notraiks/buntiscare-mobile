# Application Development Final Project - buntiscare-mobile

This is the **main project repository** for BuntisCare that contains both the **Frontend** and **Backend** as submodules.

>**IMPORTANT**: You must have access to all 3 repositories:
> **One repo, three directories.**  
> - 🗂 **buntiscare-mobile** ← you are here (meta-repo)  
> - 📱 **frontend**          (React Native + Expo)  
> - ☕ **backend**           (Spring Boot + PostgreSQL)

---

## Make sure you have these installed:

| Tool | Why you need it | Install link |
|------|-----------------|--------------|
| **Git** | version control, submodules | <https://git-scm.com/downloads> |
| **Node ≥ 18** | runs the Expo / React Native tool-chain | <https://nodejs.org> |
| **OpenJDK 17.0.15 LTS** | builds & runs the Spring Boot backend | <https://learn.microsoft.com/en-us/java/openjdk/download> |
| **Android Studio** | Android emulator; physical devices work without it | <https://developer.android.com/studio> |

> **Tip (Windows):** Use **WSL 2** or **Git Bash** to avoid path-related pain.

---

## Clone the project  (one time only)

```bash
# open a terminal, cd where you want the repo, then:

git clone --recurse-submodules https://github.com/notraiks/buntiscare-mobile.git

cd buntiscare-mobile
```

``--recurse-submodules`` pulls ``frontend`` and ``backend`` in one shot.

---

## Daily routine (do every time you start work)

#### 1. Get the latest code (root + submodules)

```bash
git pull origin main

git submodule update --remote --merge
```
#### 2. Install / update dependencies (first run only)

```bash
cd frontend

npm install

npx expo start
# run the app; QR code works on real phones

-----------------------------------------------------------

cd backend

./mvnw spring-boot:run
# run the backend and database
```

---

## Saving your work

#### A. When making changes inside a submodule (``frontend`` or ``backend``)

```bash
# make changes …

git add .                 # or git add <file>

git commit -m "fix: login validation"

git push origin main
```
**NOTE:** ``git add .`` will add all changes in the working directory to the staging area

#### B. Update the root repo so it points at those new commits

```bash
cd ..          # make sure you are in buntiscare-mobile root

git add frontend backend

git commit -m "chore: bump frontend & backend submodules"

git push origin main
```

---

## Create a New Branch (``RECOMMENDED`` If you are working on a new feature)

```bash
# from root or the submodule you’ll work in
git checkout -b feature/user-registration

# code → add → commit

git add .

git commit -m "feature: test"

git push origin feature/user-registration
```
1. Open GitHub → **Compare & pull request**

2. Fill in title + description → **Create pull request**

---

# TROUBLESHOOTING & ERRORS
<br>

| Error message                                   | What it means                                       | Quick fix                                  |
|-------------------------------------------------|-----------------------------------------------------|--------------------------------------------|
| `Updates were rejected… fetch first`            | You’re behind `origin/main`.                        | `git pull --rebase` *(then re-push)*       |
| `fatal: refusing to merge unrelated histories`  | Submodule cloned without `--recurse-submodules`.    | Delete the folder and re-clone with flag.  |
| **Need to force-push**                          | *Only if you **know** history can be rewritten.*    | `git push --force-with-lease`              |

## IF IT DOESN'T WORK, AT LEAST YOU TRIED. SI GOD NA ANG BAHALA HAHAHAHAHAHAHAHAHA