Before you can push your work to GitHub, you need to tell Git who you are. This information is attached to every "commit" (save point) you create, so your teammates and GitHub know who wrote the code.

## 1. Set Your Identity
Run these two commands in your Linux terminal. This only needs to be done once on your computer.
```
git config --global user.name "Your Full Name"
git config --global user.email "your_email@example.com"
```

* user.name: This is your display name (e.g., "Jane Doe").
* user.email: This must be the same email you used to set up your GitHub account and your SSH key.

## 2. Configure Merging (No Rebase)
When you pull new code from GitHub that your teammates have written, Git has to "merge" their work with yours. By default, Git sometimes tries to "rebase" (rewrite your history), which can be confusing for beginners.
To tell Git to always use a standard merge instead of a rebase, run this command:
```
git config --global pull.rebase false
```

* Why do this? This keeps your project history simple and predictable. If there's a conflict between your code and the remote code, Git will create a "merge commit" to join them together safely.

## 3. Verify Your Settings
To make sure everything is saved correctly, you can list your configuration:

git config --list

Look for the `user.name`, `user.email`, and `pull.rebase` lines in the output to confirm they match what you typed.
------------------------------

When you have a project on your Linux machine (the local repo) and you want to link it to a new project on GitHub (the remote repo), follow these steps. Since your local branch is called master and GitHub uses main, we will also rename your local branch to match.

## 1. Link Your Local Repo to GitHub
Open your terminal inside your project folder. You need the SSH URL from your GitHub repository (it looks like git@github.com:username/repo-name.git).
Run this command to tell your local project where its "home" is on the internet:

```
git remote add origin git@github.com:username/repo-name.git
```

* origin is just a nickname for your GitHub URL so you don't have to type the whole link every time.

## 2. Rename 'master' to 'main'
To avoid confusion and errors, it is best to rename your local master branch to main so it matches GitHub’s default:

```
git branch -M main
```

## 3. Push Your Content to GitHub
Now that they are linked and the names match, you can upload your code. The first time you do this, you use a special "set-up" command:

```
git push -u origin main
```

* -u: This "tracks" the branch. It tells your computer, "From now on, when I'm on the main branch, always send my code to origin."
* origin: The nickname for your GitHub repo.
* main: The name of the branch you are sending.

Note: Since you set up a passphrase earlier, Linux will ask you to type it in now to "unlock" your SSH key and allow the upload.
## Future Pushes
Because you used the -u flag in the step above, every time you want to save new work to GitHub in the future, you only need to type:

```
git push
```
------------------------------

## 1. Stage Your Changes (git add)
First, you need to tell Git which files you want to include in your "save point."

* To add one specific file:

```
git add filename.txt
```


## 2. Create a Save Point (git commit)
Now, wrap those files into a "commit." You must include a short message describing what you changed so you (and your teacher) can track your progress.

```
git commit -m "Initial commit: added my first project files"
```


* `-m`: Stands for "message."
* The Message: Keep it in quotes and make it helpful!

## 3. Send to GitHub (git push)
Finally, upload your "save point" to your GitHub repository. Since you already linked your repo and renamed your branch to main earlier, just run:

```
git push -u origin main
```

* Note: Because you set up a passphrase for your SSH key, Linux will prompt you to enter it now to authorise the upload.

## 4. Check Your Work
To see if your files are properly tracked and if there’s anything left to save, use this command anytime:

```
git status
```

If it says "nothing to commit, working tree clean," your local computer and GitHub are synced. 


