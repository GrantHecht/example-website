
# Steps to follow (project website):
1. Create an empty repository on GitHub
2. Generate a new site locally with Franklin.jl:
```julia
using Franklin
newsite("ExampleWebsite"; template="pure-sm") # Many template options

serve() # To serve locally with LiveServer.jl
```
3.  Open `config.md` (ideally, just use VS Code and open the full website source dir)
	- Set author name
	- IMPORTANT: Set prepath to the name of the GitHub repository you created
4. Sync your local folder with GitHub repository
```bash
git init && git remote add URL_TO_YOUR_REPO
git add -A && git commit -am "initial commit"
git push --set-upstream origin main
```
5. In your repository on GitHub, go to "Settings" and then select "Pages" in the column on the left. 
6. In the "Branch" drop-down menu, change "None" to "gh-pages"
7. After a few minutes, your website should be deployed at: https://your-user-name-or-organization.github.io/your-repo-name/ (where everything should be lowercase)
    - For example, the site for this repo is at https://granthecht.github.io/example-website