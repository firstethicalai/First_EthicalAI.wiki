Welcome to the First_EthicalAI Github Guidelines!

# How to Use GitHub to Support the First EthicalAI Community

## What is GitHub?
GitHub is a platform for collaboration, allowing developers and contributors to store, manage, and track changes in projects.

## FeAI Motivation for Using GitHub
GitHub is useful for projects where a groups of people are collaborating together as it has features to manage and discuss issues related to documents. It provides user friendly interfaces for version control.

It can be used to store documentation such as frameworks, policies and guidelines. Also it allows easier management of projects being carried out by First EthicalAI as it allows for the creation of  project boards that include to-do lists and issues, and problems or tasks that need to be done. The file formatting syntax for documents within Github is called Markdown. You can learn more about Markdown by clicking on this link [ [Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github)].

In the following section, we will explain how someone can easily register and start collaborating on documentation within Github.

## First Steps on GitHub
1. **Create a GitHub Account**  
   If you don’t have one, sign up at [GitHub](https://github.com/).
2. **Search for the First EthicalAI Repository**  
   Type firstethicalai in the search bar or you can go directly by clicking this link :

   https://github.com/firstethicalai/

   Then you can click on the repo (for example AI_Foundations) that you that you would like to join and comment on. 

3. **Fork the Repository**  
   
   In order to make changes to the FeAI repository, you will have to get the rights for the repository. On Github, this means that you make a 
   copy of the repository under your account. This process is called forking a repository.

   Steps to Fork a repository :

   Select Fork and then select  + Create a New Fork, Our example shows us forking the Turing Way.

  ![Adding a new fork](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/fork-newfork.jpg)


  ![new fork](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/new-fork.jpg)

   You can now select Create Fork.
   A fork of the repository should now appear under your account name. You should also still see the original repository. The picture of the 
   Turing Way repository that has been forked and now appears in the account:
   
 ![forked repo](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/forked-repo.jpg)

4. **Steps to Create a Branch and Edit Docs**
   - Go to Your Forked Repository.
     Navigate to your fork: https://github.com/<your-username>/<repo-name>
   - Create a New Branch
     Click the “Main" dropdown (top-left, above the file list).
     Type a new branch name (e.g., update-terminology).
     Click "Create branch update-terminology from main“ that appears below. (Now you’re on your new branch!)
     
   ![new branch](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/new-branch.jpg)

   - Make Changes to Documentation

     Edit files directly:
     Navigate to the file you want to edit (e.g., README.md).
     Click the pencil (✏️) icon (top-right of the file).
     Make your changes in the web editor.
     Preview: Use the "Preview" tab to check formatting (for Markdown).
   - Commit Changes to Your Branch
     At the bottom of the editor:
     Commit message: Describe your changes (e.g., "Fix typo in installation guide").
     Ensure the dropdown says "Commit directly to your-branch-name".
     Click Commit changes.
   - Open a Pull Request (PR)
     Select Code on and GitHub may show a yellow banner: "Compare & pull request"—click it. 
     (If not:)
     Go to the "Pull requests" tab in the original repo (not your fork).
     Click "New pull request".
     Set: Base repository: original-owner/repo-name → main, Head repository: your-username/repo-name → your-branch-name
     Click "Create pull request”.
     Add a title/description explaining your changes (e.g., "Fixes #123" if addressing an issue).

     To add yourself or someone else as a contributor, comment on the relevant Issue or Pull Request with the following:

     @all-contributors please add <username> for <contributions>
     e.g @all-contributors please add @MonsoonEspana for creation, ideas and edit

| Action                      | Bot Command Example                             | Auto-Recognized As |
|-----------------------------|-------------------------------------------------|-------------------|
| Create or edit content      | `@all-contributors please add @user for doc`    | 📖 doc           |
| Review contributions        | `@all-contributors please add @user for review` | 👀 review        |
| Propose or suggest ideas    | `@all-contributors please add @user for ideas`  | 💡 ideas         |


1. **Key notes for web only workflow**  

**Branch Safety:**  
Your `main` branch stays untouched. All edits are in your new branch.  

**Syncing Your Fork:**  
If the original repo updates, sync your fork’s `main` branch:  
- Go to your fork’s **Code** tab.  
- Click **Sync Fork**.  


      ![sync fork](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/sync-fork.jpg)
    
 More Edits?: Just repeat Steps c and d in the same branch—the PR will update automatically.

## Creating Issues

    One important feature on Github is Issues which are the main tool for communication on Github. Collaborators often open issues to indicate 
    the lack of a feature a problem or give some ideas related to the project. Issues can be assigned to a certain person, and they are often 
    the base for a pull request.

    Its best to create issues in the upstream repository rather than the fork, so that originators of the repo can see your issue.

   - Select Issues 
     ![selecting an issue](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/issue-1.jpg)

   - Select New Issue
     ![selecting a new issue](https://raw.githubusercontent.com/firstethicalai/First_EthicalAI/main/assets/issue-2.jpg)

     From the next step you can select the type of issue based on the topics listed.

     Its good to add a label for an issue or Pull Requests and these can be added by clicking on the settings symbol next to the Labels 
     heading.

     There is so much more to learn about Github and you can delve deeper by learning from some of the references below.

## Useful Links on Github

[Benefits of using GitHub](https://the-turing-way.netlify.app/collaboration/github-novice/github-novice-motivation)  
[How to write better markdown](https://ghost.org/changelog/markdown/)  
[Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)  
[Basic Syntax](https://www.markdownguide.org/basic-syntax/)  
[Git for collaborative documentation](https://cassgvp.github.io/github-for-collaborative-documentation/)


