svn迁移到github上的简易方法(以tengine为例子)

0. 向叔度申请加入taobao这个组织（当然，你也需要建立一个github账号，假如你没有的话）

1. svn代码库转换成git （如果命令失败，可能得需要安装git和git-svn这两个包）

    git svn clone http://code.taobao.org/svn/tengine/trunk tengine

2. 添加github上的代码库位置 （如果taobao代码库里还没有这个项目，请在自己名下先建立这个项目，然后再transfer到taobao名下，这时也得向叔度申请commit该代码库的权限）

    git remote add taobao git@github.com:taobao/tengine.git

3. 将本地代码push到github上

    git push taobao master:master

4. svn有更新，想同步到github上：

    git svn rebase

    git push taobao master:master

5. git有更新，想同步到svn上：

    git fetch taobao

    git merge taobao/master

    git svn dcommit


tips：

1. git svn需要安装git-svn，公司内部的源没有的，可以自己去centos的源里下。

2. 可能上面的方法会出现git push fatal http request failed的错误，可以试用下ssh的模式而不是https的模式，具体看github的说明文档https://help.github.com/articles/generating-ssh-keys