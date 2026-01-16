# Git Basics

## 📌 Overview

This repository documents a hands-on exercise designed to practice and reinforce the basics of the Git workflow. The goal is to understand how to initialize a repository, track files, commit changes, view commit history, and manage Git configuration settings.

As part of this checkpoint, screenshots are taken at each step of the process and pushed to this GitHub repository as evidence of completion.

---

## 🛠️ Prerequisites

Before starting, ensure you have:

* Git installed on your machine
* A terminal or command-line interface
* A GitHub account

You can verify Git installation by running:

```bash
git --version
```

---

## 📂 Project Setup

### Step 1: Create the Project Directory

Create a new folder named `learn_git` and navigate into it:

```bash
mkdir learn_git
cd learn_git
```

---

### Step 2: Create `third.txt`

Create a new file called `third.txt`:

```bash
touch third.txt
```

---

### Step 3: Initialize Git Repository

Initialize an empty Git repository:

```bash
git init
```

---

### Step 4: Stage `third.txt`

Add `third.txt` to the staging area:

```bash
git add third.txt
```

---

### Step 5: Commit `third.txt`

Commit the staged file with the message:

```bash
git commit -m "adding third.txt"
```

---

### Step 6: View Commit History

Check the commit history:

```bash
git log
```

---

## ➕ Adding Another File

### Step 7: Create `fourth.txt`

Create a second file:

```bash
touch fourth.txt
```

---

### Step 8: Stage `fourth.txt`

Add it to the staging area:

```bash
git add fourth.txt
```

---

### Step 9: Commit `fourth.txt`

Commit with the message:

```bash
git commit -m "adding fourth.txt"
```

---

## ➖ Removing a File

### Step 10: Remove `third.txt`

Delete the `third.txt` file:

```bash
rm third.txt
```

---

### Step 11: Stage the Removal

Stage the change using:

```bash
git add .
```

---

### Step 12: Commit the Removal

Commit with the message:

```bash
git commit -m "removing third.txt"
```

---

### Step 13: Review Commit History

View all commits again:

```bash
git log
```

---

## ⚙️ Git Configuration

### Step 14: Change Global Pager Setting

Update Git’s global configuration to disable paging:

```bash
git config --global core.pager cat
```

---

### Step 15: List Global Git Configurations

List all global Git configuration settings:

```bash
git config --global --list
```

---

## 📷 Screenshots

All screenshots demonstrating each step above are included in this repository as required for the checkpoint submission.

---

## ✅ Conclusion

This exercise demonstrates a complete basic Git workflow, including repository initialization, file tracking, committing changes, viewing commit history, removing files, and managing global Git configuration settings. Completing this project helps build a solid foundation for working with Git and GitHub.
