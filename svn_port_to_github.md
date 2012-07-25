svn迁移到github上的简易方法(以tengine为例子)

1. svn代码库转换成git

    git svn clone http://code.taobao.org/svn/tengine/trunk tengine

2. 添加github上的代码库位置 （如果taobao代码库里还没有这个项目，请在自己名下先建立这个项目，然后再transfer到taobao名下）

    git remote add taobao git@github.com:taobao/tengine.git

3. 将本地代码push到github上

    git push taobao master:master

4. svn有更新，想push到github上：

    git svn rebase

    git push taobao master:master

5. git有更新，想update到svn上：

    git fetch taobao

    git merge taobao/master

    git svn dcommit
