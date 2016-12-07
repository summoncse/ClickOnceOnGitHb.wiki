# Welcome to ClickOnce on GitHub :)

I spend almost one day for ClickOnce in GitHub, I googled but I did not get any clear solution for this, I am really happy at last  I have successfully done it. I am going to share how to push ClickOne in GitHub step by step -

### Step - 1 Properties

Right-Click on Project -> Properties

![Project Properties](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/ProjectProperties.png)

### Step - 2 Installation URL

Select Publish tab and give Installation Folder URL and Update location  
https://raw.githubusercontent.com/[account_name]/[repo_name]/[branch]/[solution_name]/[project_name]/publish/  
For example - 
https://raw.githubusercontent.com/summoncse/ClickOnceOnGitHb/master/ClickOnceOnGit/ClickOnceOnGit/publish/

![Installation Folder URL and Update location](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/Update%20Url.png)

### Step - 3 Edit .gitignore

you used the [GitHub Visual Studio ignore template](https://github.com/github/gitignore/blob/master/VisualStudio.gitignore), you’ll need to change it to not ignore ClickOnce outputs. This may be as simple as deleting “`publish/`” from the file. 


