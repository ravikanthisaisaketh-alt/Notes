### What is it
- Git is a version control system  ( VCS ) which is used to track changes in file, especially source code
- Git records:
     1. What changed
     2. When changed
     3. Who changed
     4. Where changed
      
- It saves different versions of your files, you can advance or revert back to other versions when ever you want
### Git – Local vs Remote Repository
- Git uses **repositories** to store and track changes in a project.  
- Repositories can exist in **two locations**:
         1.  Local repository
         2.  Remote repository
        
	 - ### Local Repository:
		 -A local repository is git repository that stored in your computer
	    	 Characteristics:
				- Stored inside the project folder
				- Contains a hidden `.git` directory				    
				- Tracks commits and history locally				    
				- Works **offline**
				
	 - ### Remote Repository:
	     -A **remote repository** is a Git repository stored **on a remote server or cloud platform**.
	         Characteristics:
	             - Used for **sharing and collaboration**    
			     - Stores project backup online
			     - Multiple developers can contribute	                 	      
	         Example:
			     - GitHub
			     - GitLab
			     - BitBucket
	    
### Git Workflow:
   There are 3 phases:
     1. Working Directory
     2. Stage Files
     3. Local Repository
        **Working Directory**:
            -The folder where your working on your project.
         **Stage**:
             -Changes are ready to get committed.
          **Local Repository** :
             -Git database storing project history. 
### Git Commands (Basic)

- **git init**
    Converts a local directory into a Git repository so Git can start tracking changes to files.
    When executed, it creates a hidden directory called `.git` which stores all repository data.

- **git clone**
    Used to copy an existing remote repository to your local machine.

    **Syntax**
    ```
    git clone <repository-url>
    ```

- **git status**
    Shows the current state of the repository.

    It displays:
    - Modified files
    - Untracked files
    - Staged files
    - Files ready to commit

- **git add**
    Moves changes from the **working directory** to the **staging area**.

    **Examples**
    ```
    git add file.txt
    ```
    Adds a specific file.

    ```
    git add .
    ```
    Adds all changed files in the current directory.

- **git commit**
    Saves the staged changes to the repository history.

    **Syntax**
    ```
    git commit -m "commit message"
    ```

    A commit acts like a **snapshot of the project at a specific point in time**.

- **git log**
    Used to view the commit history of the repository.

    **Example**
    ```
    git log
    ```

    Short version:
    ```
    git log --oneline
    ```

- **git reset**
    Used to undo commits or unstage files.

    **Example**
    ```
    git reset HEAD~1
    ```
    Moves the repository back by one commit.

- **git reset --hard**
    Resets the repository to a previous state and removes all changes.

    ⚠ This command permanently deletes changes.

- **git rm**
    Removes a file from the repository and stages the deletion.

    **Example**
    ```
    git rm file.txt
    ```

- **git rm -r**
    Removes a folder and everything inside it.

    **Example**
    ```
    git rm -r foldername
    ```

## Git – Key Points

- Git is a **Distributed Version Control System (DVCS)** used to track changes in files, especially source code.
- It allows developers to **record, manage, and revert changes** in a project over time.
- Every developer has a **complete copy of the repository**, including its history.
- Git helps in **collaboration**, allowing multiple developers to work on the same project simultaneously.
- A **repository (repo)** is a folder where Git tracks project files and their changes.

- Git repositories can be:
  - **Local repository** – stored on your computer.
  - **Remote repository** – stored on platforms like GitHub, GitLab, or Bitbucket.
- Git tracks changes using **commits**, which are snapshots of the project at a particular time.
- 
- Each commit has a **unique hash ID** used to identify it.

- Git maintains three main areas:
  1. **Working Directory** – where you edit files.
  2. **Staging Area** – where changes are prepared before committing.
  3. **Repository** – where commits are permanently stored.

- Git allows developers to **undo changes, compare versions, and view project history**.

- Git supports **branching**, allowing developers to work on different features independently.

- Branches can later be **merged** into the main project branch.

- Git does **not require internet** for most operations because it works locally.

- Platforms like **GitHub** are used to host remote repositories and enable team collaboration.	
## References:
- Youtube Video:https://youtu.be/wNrbaAGE2PY?si=dVbHCEgSiVSbECNt
- Official git document:https://git-scm.com/docs