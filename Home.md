Welcome to the github-slideshow wiki!

git config commands

git config --global user.name "prafulpatel6"
git config --global user.email "praful1611@outlook.com"

verify that correct user name and email is configured in global


$ git config --global user.name
prafulpatel

$ git config --global user.email
praful1611@outlook.com


got an error
User1@DESKTOP-FCEO5EQ MINGW64 /c/github-slideshow (main)
$ git push --set-upstream origin my-slide
remote: Permission to prafulpatel16/github-slideshow.git denied to rpaauto.
fatal: unable to access 'https://github.com/prafulpatel16/github-slideshow.git/': The requested URL returned error: 403

solution link
https://stackoverflow.com/questions/7438313/pushing-to-git-returning-error-code-403-fatal-http-request-failed





Open your preferred command line interface, which we'll call your shell from now on.
Clone this repository:
git clone https://github.com/prafulpatel16/github-slideshow.git
Navigate to the repository in your shell:
cd github-slideshow
Create a branch, use whatever name you like. Feel free to use the suggested name below.
git branch my-slide
Push the branch to GitHub:
git push --set-upstream origin <BRANCH-NAME>

Create a new branach in local




