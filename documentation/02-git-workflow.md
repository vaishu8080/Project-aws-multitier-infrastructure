# Git and GitHub Workflow

## 1. Introduction

Git is a distributed version control system used to track changes in project files.

GitHub is a cloud-based platform used to host Git repositories and collaborate on software projects.

In this project, Git is used on an Amazon Linux EC2 instance, while GitHub stores the remote repository.

## 2. Repository Configuration

Repository Name:
enterprise-aws-multitier-infrastructure

Working Environment:
Amazon Linux 2023 EC2 instance

Default Branch:
main

Remote Name:
origin

## 3. Initial Setup

### Step 1: Install Git

Command:

sudo yum install git -y

Purpose:

Installs Git on the Amazon Linux environment.

### Step 2: Verify Git Installation

Command:

git --version

Purpose:

Checks the installed Git version.

### Step 3: Clone the GitHub Repository

Command:

git clone https://github.com/vaishu8080/Project-aws-multitier-infrastructure.git

Purpose:

Downloads the existing GitHub repository to the EC2 instance.

### Step 4: Navigate to the Repository

Command:

cd Project-aws-multitier-infrastructure

Purpose:

Moves into the local project directory.

### Step 5: Verify Remote Configuration

Command:

git remote -v

Purpose:

Checks whether the local repository is connected to GitHub.

## 4. Daily Git Workflow

Whenever project documentation, scripts or configuration files are modified, the following workflow is used.

### Step 1: Check Repository Status

git status

Purpose:

Displays modified, untracked and staged files.

### Step 2: Stage Changes

git add .

Purpose:

Stages the project changes for the next commit.

### Step 3: Commit Changes

git commit -m "Add project documentation"

Purpose:

Records the staged changes in the local Git history.

### Step 4: Push Changes

git push origin main

Purpose:

Uploads committed changes to the remote GitHub repository.

## 5. Important Git Concepts

Git:
Tracks changes in files and maintains version history.

GitHub:
Hosts Git repositories online.

Repository:
A project directory containing files and Git history.

Clone:
Creates a local copy of a remote repository.

Stage:
Prepares changes for a commit.

Commit:
Records changes in Git history.

Push:
Uploads local commits to a remote repository.

Remote:
A reference to a hosted repository.

Branch:
An independent line of development.

## 6. Troubleshooting Notes

During initial setup, the project directory was created separately from the cloned GitHub repository.

Git returned:

fatal: not a git repository (or any of the parent directories): .git

Root Cause:

The directory did not contain a .git folder because it was not cloned from GitHub.

Resolution:

Git was installed, and the existing GitHub repository was cloned under the ec2-user home directory.

The remote configuration was verified using:

git remote -v

## 7. Outcome

The GitHub repository was successfully cloned onto the EC2 Linux instance.

The local repository is connected to GitHub through the origin remote.

Project documentation is maintained locally and uploaded using Git commits and pushes.
