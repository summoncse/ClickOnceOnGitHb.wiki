### Creating .`gitignore` and `.gitattributes` file  

If you're using Windows it will not let you create a file without a filename. It will give an error 

![Error](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/RenameException.PNG)

To sort out this problem, use the following steps -  
1. Create the text file gitignore.txt  
2. Open it in a text editor and add your rules, then save and close  
3. Hold SHIFT, right click the folder you're in, then select Open Command Line window here  
4. Then rename the file in the Command Line, with `ren gitignore.txt .gitignore` 

### The manifest may not be valid or the file could not be opened

![](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/Exception1.png)

Fix to this is, change the app.config file encoding to "utf-8" instead of default as displayed below - 

![Encoding](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/Encoding.PNG)

### DTD is prohibited in this XML document

When you double click on setup.exe, it may give an error bellow - 

![DTD Problem](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/Exception2.png)

Because you have given wrong Installation Folder Url  

![Installation Folder Url](https://github.com/summoncse/ClickOnceOnGitHb/blob/master/Solusion2.png)

It should be https://raw.githubusercontent.com/[account_name]/[repo_name]/[branch]/[solution_name]/[project_name]/publish/  
For example https://raw.githubusercontent.com/summoncse/ClickOnceOnGitHb/master/ClickOnceOnGit/ClickOnceOnGit/publish/