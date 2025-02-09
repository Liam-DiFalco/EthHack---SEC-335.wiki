### Linking Git on Debian

To start this lab we needed to link out github repository to our Kali box.

**Generate a new SSH Key**
`ssh-keygen -t ed25519 -C "your@email.com"`
_You need to set a password for it to work with github_

**Ensure SSH is running**
`eval "$(ssh-agent -s)"`

**Veiw your public Key**
`cat /root/.ssh/id_ed25519.pub`

Copy your key to github, Click on "New SSH key" and specify "Authentication Key"

Click add then return to your Debian box.

**To test your connection**
`ssh -T git@github.com`

**Clone your repository**
`git clone <RepositoySSHlink>`

Use your Kali box as normal, making directories in the repository directory, adding files, etc

**To actually push files to github first do this command**
`git add .`

**Then to commit the files**
`git commit -m "Description"

**Then push!**
`git push`