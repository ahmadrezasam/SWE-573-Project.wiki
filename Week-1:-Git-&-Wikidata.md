Welcome to the SWE-573-Project wiki!
# [Git](https://git-scm.com/docs): Version Control System 

Git is a distributed version control system used for tracking changes in source code during software development. 

## Basic Concepts

- **Repository (Repo):** A collection of files and their change history. Repositories can be local (computer) or remote (GitHub or GitLab).

- **Add:** Stage changes for the next commit .

- **Commit:** Record changes to the repository. Creates new commit object with a unique ID. IDs are cryptographic checksums that identify commits and their content. Commits are immutable.

- **Head:** Head is a special reference that points to the latest commit in the currently checked-out branch. It's essentially where you are in your commit history. When you switch branches, HEAD moves to point to the latest commit of the new branch.

- **Branch:** A parallel version of the repository allowing work on different features or bug fixes without affecting the main codebase.

## How Git Works

### 1. Initialization

To start using Git in a project, initialize a Git repository in the project's root directory:

```bash
git init
```

### 2. Adding and Committing Changes

```bash
git add -A
git commit -m "description"
```

### 3. Branching and Merging
Create a new branch and switch branches
```bash
git branch feature-branch
git checkout feature-branch
```
Merge changes from a branch back to the main branch

```bash
git checkout main
git merge feature-branch
```

### 4. Remote Repositories
Clone a remote repository, push changes, fetch updates, and pull changes from a remote repository:

```bash
git clone [repository_url]
git push origin [branch_name]
git fetch origin
git pull origin [branch_name]
```

### 5. History and Log
View project history and commit logs:
```bash
git log
```

# [Wikidata](https://www.wikidata.org/)
Wikidata is a free and open knowledge **structured data** that acts as a central storage repository. It can be read and edited by both humans and machines.

##  Wikidata Query Service
Wikidata Query Service is a platform to get data from Wikidata. It allows users to query the Wikidata knowledge base using the SPARQL query language.


### SPARQL
SPARQL (SPARQL Protocol and RDF Query Language) is a powerful query language for querying RDF 