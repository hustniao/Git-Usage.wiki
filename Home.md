# Git 使用介绍
## Git简介
Git 有三种状态，你的文件可能处于其中之一：已提交（committed）、已修改（modified）和已暂存（staged）。 已提交表示数据已经安全的保存在本地数据库中。 已修改表示修改了文件，但还没保存到数据库中。 已暂存表示对一个已修改文件的当前版本做了标记，使之包含在下次提交的快照中。

由此引入 Git 项目的四个工作区域的概念：Git本地仓库、Git远程仓库、工作目录以及暂存区域。
![](https://github.com/hustniao/Git-Usage/blob/master/git1.png)

对上图中的专有名词进行说明：
* Workspace：工作区
* Index / Stage：暂存区
* Repository：仓库区（或本地仓库）
* Remote：远程仓库

Git仓库目录是Git用来保存项目的元数据和对象数据库的地方。 这是 Git 中最重要的部分，从其它计算机克隆仓库时，拷贝的就是这里的数据。
仓库区这里只本地仓库。

工作目录是对项目的某个版本独立提取出来的内容。 这些从 Git 仓库的压缩数据库中提取出来的文件，放在磁盘上供你使用或修改。
暂存区域是一个文件，保存了下次将提交的文件列表信息，一般在 Git 仓库目录中。 有时候也被称作“索引”，不过一般说法还是叫暂存区域。

基本的 Git 工作流程如下：
* 在工作目录中修改文件。
* 暂存文件，将文件的快照放入暂存区域。
* 提交更新，找到暂存区域的文件，将快照永久性存储到 Git 仓库目录。
* 如果 Git 目录中保存着的特定版本文件，就属于已提交状态。 如果作了修改并已放入暂存区域，就属于已暂存状态。 如果自上次取出后，作了修改但还没有放到暂存区域，就是已修改状态。

## 程序员场景介绍Git用法
### 场景一.新手上路
当你新加入某个团队，参与到一个项目中。现在，你需要获取项目代码，这个时候一般你需要克隆一份项目代码，下面都以 GitHub 上的项目地址为例：

`$ git clone git@github.com:hustniao/Git-Usage.git`

之后就进入项目目录，运行项目中的构建脚本，然后就可以熟悉代码，展开具体工作了。

当然，有的时候，有一个新项目是由你发起的，你要将初始化的项目工程放到 Git 版本仓库中：
<pre>
    `$ mkdir gittest  `  
    `$ cd gittest  `  
    `$ git init  `  
    `$ touch README.md  `  
    `$ git add README.md  `  
    `$ git commit  `  
</pre>

Git 是分布式的版本控制系统，所以刚才的操作，算是已经在你本地版本控制起来了，为了推送本地仓库到远程仓库，就还得执行：
<pre>
`$ git remote add origin git@github.com:hustniao/Git-Usage.git`  
`$ git push -u origin master`  
</pre>
### 场景二.更新
开始一天的工作，第一步先要更新自己的工作目录：
<pre>
  `cd myproject`  
  `git checkout develop  //在develop下开发`  
</pre>
* 更新方法一：
<pre>
  `$ git fetch --all  # 从远程仓库获取所有分支的代码变更`  
  `$ git merge` 
</pre> 
* 更新方法二：
<pre>
  `$ git fetch --all`  
  `$ git rebase  # 默认就衍合 develop 分支的代码了`  
</pre>
* 更新方法三：
  <pre>$ git pull  # 效果等同于fetch+merge ;懒得理解 fetch 和 merge 就直接 pull 吧</pre> 
<pre>
注解
git pull --rebase 相当于是前面的方式二的合集
有关 “fetch + merge” VS “fetch + rebase” VS pull 的差异后续单独写一篇文章说明
这里说的三种方式，可能每个人或团队都有自己的习惯吧
想了解 Git 中的“衍合”，可以实践下这个文档：Git-分支-分支的衍合
</pre>

### 场景三 修改
可能你写了一个新的模块，需要纳入项目的版本控制：
<pre>$ git add tools.py</pre>

可能你发现某个模块已经陈旧了，不再使用了：
<pre>$ git rm utils.py</pre>
可能你发现一个模块的命名不太合理，需要改名：
<pre>$ git mv model.py models.py</pre>
可能你要创建一个新的较大的模块，需要归档为目录的方式：
<pre>
$ mkdir groups
$ touch groups/__init__.py
$ git add groups/__init__.py
</pre>
注解
Git 不支持空文件加加入版本控制，非得必要咋办，后续的其它场景会简单说明下

可能你发现要写的模块代码布局类似于旧的模块，直接复制个代码模版：
<pre>
$ cp users/tests.py groups/tests.py
$ git add groups/tests.py
</pre>
### 场景四 检查
忙碌的一天过去了，或者一个任务完成了，这个时候一般会将你的工作成果，也就是代码更新到版本仓库（分为本地版本仓库和远程版本仓库）。
习惯上会先检查下修改状态：
<pre>$ git status</pre>
看到一些 Git 状态信息，确认是修改了哪些文件，之后一般会自己 code review 一下代码的改动，可能有的人会习惯直接用 Git 方式来查看：
<pre>$ git diff</pre>
这里的 diff 只是查看其中“工作目录”和“暂存区域”的区别。要查看“暂存区域”和“本地仓库”的区别，可以用：
<pre>$ git diff --staged  # 或 git diff --cached</pre>
### 场景五 取消修改
当你 code review 完后，发现有些改动不满意你可能会进行取消这些修改的操作。
如果还没 add，那么可以：
<pre>$ git checkout -- main.py</pre>
如果已经 add 了，但还没 commit，那么可以：
<pre>$ git reset HEAD main.py</pre>
如果已经commit+push了
<pre>$ git revert HEAD 取消上一次提交</pre>