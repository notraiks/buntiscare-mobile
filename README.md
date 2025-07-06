# Application Development Final Project - buntiscare-mobile

This is the **main project repository** for BuntisCare that contains both the **Frontend** and **Backend** as submodules.

>**IMPORTANT**: You must have access to all 3 repositories:
> - `buntiscare-mobile` (this one)
> - `buntiscare-frontend`
> - `buntiscare-backend`

### Prerequisites

Make sure you have these installed:
- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org) **(for frontend)**
- [Android Studio](https://developer.android.com/studio?gad_source=1&gad_campaignid=21831783726&gbraid=0AAAAAC-IOZk_UkNls0KGm8a1zYJszR9j-&gclid=CjwKCAjwmenCBhA4EiwAtVjzmsbM-_ratGvWEvrm0qo2T0iYcXrd3Fin13jnMALsR7GWi0OrMYrqmBoCOBEQAvD_BwE&gclsrc=aw.ds) **(For the emulator)**

<br>

## Cloning the Repository (ONE-TIME ONLY)

1. Open your terminal (VS Code terminal)
2. Choose where to save the project, like your Desktop
3. Run this:

```bash
git clone --recurse-submodules https://github.com/your-username/buntiscare-mobile.git
```
4. Go into your project folder by:
```bash 
cd buntiscare-mobile
```

<br>

## Daily Workflow (Cmds that you need to do every time you work)

Run these commands before making any changes, to stay updated.

```bash
git pull origin main
git submodule update --remote --merge
```
Go into the folders (frontend or backend) to start working:
```bash
cd frontend   # For the frontend
npm install   # Only once, then you can run npm start or expo start

cd ../backend   # For the backend (open with IntelliJ IDEA)
```

<br>

## Save Changes (by pushing to GitHub)

1. After you finished editing your codes, enter this command in the terminal:

```bash
cd frontend/backend
```

```bash
git add .                 #all files and folders will be pushed

git add <specific_file>   #Only a specific file will be pushed
```

2. Commit your work with a short message:

```bash
git commit -m "short comments like Fixed: Login Feature"
```

3. Push to GitHub:

```bash
git push origin main
```

4. If frontend and backend has changes do (for buntiscare-mobile main repository):

```bash
# Stage the submodule pointer updates
git add frontend backend

# Commit the updated references
git commit -m "Update submodules: frontend and backend to latest commits"

# Push to GitHub
git push origin main
```

<br>

## Create a New Branch (If you are working on a new feature)

1. Make sure you’re inside the main project folder
*(e.g., buntiscare-mobile)* in your terminal.

2. Create your branch and switch to it:


**NOTE:** Replace ***feature/your-feature-name*** with a short, clear name for your task.
```bash
git checkout -b feature/feature_name 
#For example: feature/user-registration
```

### 3. Saving and Pushing your work in the new branch

Once your feature is ready or you want to back it up:
```bash
git add .
git commit -m "Feature: Add login form layout"
git push origin feature/login-form
```

### 4. Create a Pull Request

- Go to GitHub:

- Visit the repository (e.g. buntiscare-mobile)

- Click the "Compare & Pull Request" button for your branch

- Write a short title and description of what you did

- Click “Create Pull Request”

<br>

## Updating the Root Repository when Submodules Change
If you ever see the submodules in a detached HEAD or pointing to an old commit, bump them in one go:
```bash
# Bring each submodule to the tip of 'main'
git submodule foreach 'git fetch && git checkout main && git pull'

# Stage the pointer updates in the root
git add frontend backend

# Commit and push
git commit -m "Bump submodules to latest main"
git push origin main
```