# Introduction:

On this page I will outline several general rules to follow when pushing to this repository. I will also include some good references and examples for git commands, as well as some best practices (which you may find do not fit your style). 

# Rules:

1. Make sure you have permission to edit a file before you make changes to it. If you believe there is a bug in a file you do not have permission to edit, please create an issue. If you don't know if you have permission to edit a file, please email Tyler at sylsr9@gmail.com

2. If you know a local commit contains bugs, do not push it. Keep bugs out of master.

3. If you have a conflict with the remote DO NOT force your push. Resolve the conflict and then push.

4. Make your commit message clear and concise. Be sure you mention if you added functionality, fixed a bug, or upgraded something already implemented. Then be sure to describe those changes.

5. Do not commit files that are generated, such as build files. Also, do not commit any files that do not need to be in the repository. Add these files to the .gitignore file.

# Workflow 

At the highest level the workflow should look something like this:

1. Pull changes from the remote.

2. Make local changes.

3. Resolve merge conflicts (THERE SHOULD NEVER BE ANY).

4. Run tests.

5. Push to remote.

6. Repeat.




