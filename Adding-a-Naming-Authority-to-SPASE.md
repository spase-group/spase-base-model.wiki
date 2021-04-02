Steps to add a Naming Authority to SPASE 

1. Create (or locate) a GitHub Repository
   a. Log in to GitHub
   b. Switch to "hpde" organization (https:/github.com/hpde)
   c. Click on "New"
   d. Set name and description, make public, and check "Add a README file"
   e. Add default README.md text with overview and "How To Use" text.
   f. Switch to new repo.
   g. Click on "settings", click on "Manage Access"
   h. Invite "/hpde/repo-admins" and give "Admin" privileges
   i. Invite "/hpde/smwt" and give "Write" privileges
   
2. Update the Naming Authority page on spase-group.org website.
   a. change file pages/services/naming-authority.hbs
   b. Rebuild web site (run "grunt" in web site source home directory)
   c. Push content back to github (git commit -a -m "Updated naming authority list"; git push)