# How to run the Project

This is the **main project repository** for BuntisCare that contains both the **Frontend** and **Backend** as submodules.

>**IMPORTANT**: You must have access to all 3 repositories:
> **One repo, three directories.**  
> - **buntiscare-mobile** ← you are here (meta-repo)  
> - **frontend**          (React Native, Expo)  
> - **backend**           (.NET, PostgreSQL)

---

## Make sure you have these installed:

| Tool | Why you need it | Install link |
|------|-----------------|--------------|
| **Git** | version control, submodules | <https://git-scm.com/downloads> |
| **Node ≥ 18** | runs the Expo / React Native tool-chain | <https://nodejs.org> |
| **.NET** | builds & runs the backend | <https://dotnet.microsoft.com/en-us/download> |
| **Android Studio** | Android emulator; physical devices work without it | <https://developer.android.com/studio> |

---

## Clone the project

```bash
# open a terminal, cd where you want the repo, then:

git clone --recurse-submodules https://github.com/notraiks/buntiscare-mobile.git

cd buntiscare-mobile
```

``--recurse-submodules`` pulls ``frontend`` and ``backend`` in one shot.

---

## Daily routine (For my team members)

#### 1. Get the latest code (root and submodules)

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

dotnet run
# run the backend and database
```

---

## Saving your work (For my team members)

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