# Introduction to Git
Git is a distributed Version Control System (VCS), which means it is a useful tool for easily tracking changes to your code, collaborating, and sharing. With Git you can track the changes you make to your project so you always have a record of what you’ve worked on and can easily revert back to an older version if need be. It also makes working with others easier—groups of people can work together on the same project and merge their changes into one final source!

If you are new to the Linux terminal and version control, it is completely normal to feel a bit intimidated. Think of the terminal as a text-based way to talk directly to your computer, and Git as a time machine for your project files. It keeps track of every saved change so you never lose your hard work.

In this tutorial, we will start by understanding the core commands, we will then apply them step-by-step to set up your [PHYS1026 essay project](https://ulwazi.wits.ac.za/courses/86182/assignments/295436) using the terminal and Visual Studio Code (VS Code).

---

## 1. The Core Git Commands Explained

Before typing anything, it helps to visualise how Git tracks your files. Git uses three main stages to manage your work:

1. **Working Directory:** Your actual folder where you are actively editing files.
2. **Staging Area:** A "waiting room" where you place specific files right before you permanently save them.
3. **Repository (History):** Your permanent timeline of saved changes.

Here are the essential commands you will use to move files through these stages:

* **`git init` (Initialise):** This is the very first command you run in a new project. It creates a hidden folder named `.git` inside your directory. This hidden folder is Git's brain—it is where it stores all the different versions of your project. You only need to run this once per project.

* **`git status` (Check Status):** This is your most used command. It tells you exactly what Git sees at any given moment. It will show you which files have been modified, which are in the staging area waiting to be saved, and which are currently untracked.

* **`git add <filename>` (Stage):** This command moves a specific file from your Working Directory into the Staging Area. *Note: While there are shortcuts to add multiple files at once, it is much safer for beginners to spell out the exact file name. This prevents you from accidentally staging files you didn't mean to include.*

* **`git commit -m "Message"` (Save):** This takes a permanent snapshot of exactly what is in the Staging Area and saves it to your Repository history. The `-m` stands for "message." You must always include a short, descriptive message inside the quotation marks so your future self knows exactly what changes were made in that specific save.

* **`git log` (View History):** This prints out a timeline of all the commits you have ever made in the project, showing the author, date, and the commit message.

---

## 2. Managing Your PHYS1026 Essay Project

Now let's put those commands to use! For this assignment, you were given one of three topics: *Life in the Universe*, *Observing Instruments*, or *Planets in the Solar system*. We will set up your project structure for your specific topic, while using a hypothetical essay outline to practice.

### Step 1: Setting Up Your Project Folder

First, we need to create a folder on your computer to hold your essay and figures. Open your Linux terminal and follow these steps:

1. **Create the folder:** Type the following command and press Enter. `mkdir` stands for "make directory".
```bash
mkdir PHYS1026_Essay

```


2. **Move into the folder:** Right now, you are just looking at the folder from the outside. You need to go inside it using `cd`, which stands for "change directory".
```bash
cd PHYS1026_Essay

```



### Step 2: Initializing Git

Now that you are inside your project folder, tell Git to start watching it.

```bash
git init

```

### Step 3: Creating Your README File

Every good project starts with a `README.md` file. The `.md` stands for Markdown, a simple way to format text. We will use the `code` command to create the file and open it directly in VS Code.

1. **Open VS Code from the terminal:**
```bash
code README.md

```


2. **Type your information:** VS Code will now open. Inside the editor, type out your details and your executive summary. Remember, you must base your summary on your **assigned topic**.
```markdown
# PHYS1026 Essay Project
**Name:** Nikisha 
**Surname:** Abbu
**Student Number:** 1234567

## Executive Summary
This essay explores the topic of [Insert your assigned topic here: Life in the Universe / Observing Instruments / Planets in the Solar system]. It will provide an overview of current scientific consensus, key discoveries, and future research directions relevant to the physics of our universe.

```


3. **Save your file:** In VS Code, go to `File > Save` (or press `Ctrl + S`).

### Step 4: Making Your First Commit

Let's go back to your terminal to save this file into Git's history.

1. **Check the status:** Notice how Git tells you `README.md` is "untracked".
```bash
git status

```


2. **Add the file to the Staging Area:**
```bash
git add README.md

```


3. **Commit the file:**

```bash
git commit -m "Create README with student details and executive summary"

```



### Step 5: Creating the Figures Folder and Essay Outline

Now let's set up the actual essay outline and a place to store your plots. To demonstrate how to structure your outline, we will use the hypothetical topic: *Galileo's observations of Jupiter and its moons*.

1. **Create the figures folder:**
```bash
mkdir figures

```


> **Important Git Rule:** Git tracks *files*, not empty folders. Download the Wits logo from this [link](https://www.wits.ac.za/media/wits-university-style-assets/images/wits-logo.svg) and use it as your first image in the folder. Include this log at the top of your essay write up. 

```bash
wget --output-document figures/wits-logo.svg https://www.wits.ac.za/media/wits-university-style-assets/images/wits-logo.svg # or download it manually
```


2. **Create your essay outline in VS Code:**
```bash
code essay_outline.md

```


3. **Draft your hypothetical outline in VS Code:**
```markdown
# Galileo's Observations of Jupiter and its Moons

## 1. Introduction
* Overview of the geocentric vs. heliocentric models in the early 17th century.
* Galileo's improvements to the telescope.

## 2. The Observations
* January 1610: The initial discovery of "three fixed stars" near Jupiter.
* Tracking the movement of the moons over successive nights.
* Identification of the fourth moon.
* [Placeholder for Figure 1: Galileo's observation sketches, to be saved in /figures]

## 3. Implications for Physics and Astronomy
* Proof that celestial bodies can orbit a centre other than Earth.
* The blow to the Ptolemaic system.

## 4. Conclusion
* Summary of how this shifted our understanding of the universe.

```


*(Save the file in VS Code using `Ctrl + S`)*

### Step 6: Committing the Rest of Your Project Safely

You have made new changes to your working directory (added a `figures` folder and the `essay_outline.md` file). Let's go back to the terminal and save them **one at a time**. This is a good habit to keep your project organised!

1. **Check status:**
```bash
git status

```


2. **Add and commit the figures folder file:**
```bash
git add figures/wits-logo.svg
git commit -m "Add figures directory for essay plots and figures"

```


3. **Add and commit the essay outline:** Let's do another status check just to see how the staging area updated, then commit our outline.
```bash
git status
git add essay_outline.md
git commit -m "Add hypothetical Galileo essay outline"
```

**Task: Use the `git log` command to view the commit history of your project.**