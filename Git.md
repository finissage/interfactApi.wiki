# Git 教程
git 的三种状态  
`commited`:已提交，表示该文件已经被安全保存在本地数据库中。  
`modified`:已修改，表示改了某个文件  
`staged`:已暂存，表示已经修改的文件放在下次提交要保存的清单中  

## 克隆
`git clone [url] [文件夹名称]`  
## 创建本地分支用于跟踪远程仓库中的`master`分支。
`git pull`  
*目的是从原始克隆的远端仓库中抓取数据后，并合并到工作目录当前分支。*  
## 查看文件修改状态
`git diff [filename]`  
## 查看本地仓库状态
`git status`  
## 工作区添加到暂存区
`git add filename`  
## 跳过 add 直接提交工作区的文件
`git commit -a -m '提交描述'`