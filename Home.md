# Welcome to ClickOnce on GitHub :)

I spend almost one day for ClickOnce in GitHub, I googled but I did not get any clear solution for this, I am really happy at last  I have successfully done it. I am going to share how to push ClickOne in GitHub step by step -

### Step-1 Properties

Right-Click on Project -> Properties

![Project Properties](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/ProjectProperties.png)

### Step-2 Installation URL

Select Publish tab and give Installation Folder URL and Update location  
https://raw.githubusercontent.com/[account_name]/[repo_name]/[branch]/[solution_name]/[project_name]/publish/  
For example - 
https://raw.githubusercontent.com/summoncse/ClickOnceOnGitHb/master/ClickOnceOnGit/ClickOnceOnGit/publish/

![Installation Folder URL and Update location](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/Update%20Url.png)

Before pushing you have to complete Step-3 and Step-4

### Step-3 Edit `.gitignore`

You have to create the [GitHub Visual Studio ignore template](https://github.com/github/gitignore/blob/master/VisualStudio.gitignore), you’ll need to change it to not ignore ClickOnce outputs. This may be as simple as deleting “`publish/`” from the [GitHub Visual Studio ignore template](https://github.com/github/gitignore/blob/master/VisualStudio.gitignore) or you’ll have to explicitly allow the publish directory for the specific repo you want to deploy by adding this line: `!publish/` (Just add the bang to the beginning of the existing line.). More details about [Ignoring files](https://help.github.com/articles/ignoring-files/) and creating `.gitignore` file click [here](https://github.com/summoncse/ClickOnceOnGitHb/wiki/Troubleshooting).

### Step-4 Edit `.gitattributes`

Just add this to your `.gitattributes`, allowing GitHub with the line endings of the ClickOnce deployment files.  
> *.manifest binary  
> *.application binary  
> *.deploy binary  

More details about [Dealing with line endings](https://help.github.com/articles/dealing-with-line-endings/).
