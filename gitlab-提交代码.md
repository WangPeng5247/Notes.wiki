# Command line instructions

### Git global setup

`git config --global user.name "wangpeng"`

`git config --global user.email "448174958@qq.com"`

### Create a new repository

`git clone ssh://git@gitlab.ejiayou.com:2222/c/OilMachineApp.git`

`cd OilMachineApp`

`touch README.md`

`git add README.md`

`git commit -m "add README"`

`git push -u origin master`

### Existing folder

`cd existing_folder`

`git init`

`git remote add origin ssh://git@gitlab.ejiayou.com:2222/c/OilMachineApp.git`

`git add .`

`git commit -m "Initial commit"`

`git push -u origin master`

### Existing Git repository

`cd existing_repo`

`git remote rename origin old-origin`

`git remote add origin ssh://git@gitlab.ejiayou.com:2222/c/OilMachineApp.git`

`git push -u origin --all`

`git push -u origin --tags`
