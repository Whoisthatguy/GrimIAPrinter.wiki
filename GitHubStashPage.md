### GitHub StashPage

To present your GrimDawn stash to other people for trading in a nice way, while also
keeping it updated easier than maintaining a googlesheets document or forum post manually.

At this point you should have an html output file from GrimIAPrinter.  
If you do not have this run GrimIAPrinter with the OutputFormat setting set to html.  
***
**Steps to your own StashPage:**

1. If you do not have a GitHub account create one [here](https://github.com).
1. Login with your account and create a new repository in the top left corner.  
![CreateNewRepo](https://github.com/Whoisthatguy/GrimIAPrinter/blob/master/docs/wikiScreenshots/CreateNewRepo.png?raw=true)  
Set a name (this will be the name of your site too example: GrimDawnStash) and click Create Repository
1. Click create new file under the Quicksetup  
![CreateNewFile](https://github.com/Whoisthatguy/GrimIAPrinter/blob/master/docs/wikiScreenshots/CreateNewFile.png?raw=true)
1. A text editor window should have opened in your browser. Name the file index.html
1. Open the html file that was generated from GrimIAPrinter with a text editor.  
(basic windows editor rightclick html file -> edit)  
copy everything (Ctrl+a, Ctrl+c) and paste everthing into the GitHub editor window.
1. Scroll to the bottom of the site and click Commit new file.
(you also should write commit messages to keep track of your edits)  
Now you should see your index.html file in your repository.
1. After this click on settings in your repository.  
![RepoSettings](https://github.com/Whoisthatguy/GrimIAPrinter/blob/master/docs/wikiScreenshots/RepoSettings.png?raw=true)  
1. Scroll down until you see the GitHub Pages sections.
1. Under source open the dropdown that currently says none and change it to master branch.
![GitHubPagesSource](https://github.com/Whoisthatguy/GrimIAPrinter/blob/master/docs/wikiScreenshots/GitHubPagesSource.png?raw=true)  
1. After this the page will refresh. Scroll down to GitHub Pages again and you will find the url to your stash site. (or just put it together yourself https://yourgithubusername.github.io/repositoryname)
![GitHubPagesUrl](https://github.com/Whoisthatguy/GrimIAPrinter/blob/master/docs/wikiScreenshots/GitHubPagesUrl.png?raw=true)  
1. Enjoy
***
**Updating your Page:**

This will be way shorter than creating it ;).

1. Run GrimIAPrinter to generate a new updated html and copy the full html again. 
1. Open your repository click on index.html and then click on the edit button.
![EditButton](https://github.com/Whoisthatguy/GrimIAPrinter/blob/master/docs/wikiScreenshots/EditButton.png?raw=true)  
1. Delete or ctrl + a the current content of index.html and copy the new generated html into it.
1. Scroll down to the bottom of the site and click commit changes
(again you should write commit messages to keep track of your edits)
1. Your site is now updated (it can take a little bit until it's actually deployed)
***