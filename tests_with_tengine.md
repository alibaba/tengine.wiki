## 测试库的来源
Tengine目前的测试库包含两个部分：nginx-tests (http://mdounin.ru/hg/nginx-tests/)和test-nginx (http://search.cpan.org/dist/Test-Nginx/)，前者是Maxim Dounin 开发的，后者是agentzh开发的。

## 测试库的位置
所有的测试代码位于tengine/tests目录下面。

## 如何使用nginx-tests
nginx-tests测试库的代码位于tengine/tests/nginx-tests里面，其中tengine/tests/nginx-tests/nginx-tests是Maxim针对Nginx官方的测试集位置，下面的lib目录是nginx-tests库的位置。

Tengine的测试集位于tengine/tests/nginx-tests/cases目录下面，在测试时可能缺失上述lib目录，你可以把nginx-tests包安装到你的系统测试目录，也可以直接软连接到cases目录下面：
  
    ln -s tengine/tests/nginx-tests/nginx-tests/lib tengine/tests/nginx-tests/cases/lib

当你安装了Tengine以后，就可以运行nginx-tests的测试集合了。下面是测试的命令：
 
    TEST_NGINX_BINARY=/path/to/your/nginx/sbin/nginx prove cases
    TEST_NGINX_BINARY=/path/to/your/nginx/sbin/nginx prove nginx-tests

TEST_NGINX_BINARY指向的是Tengine二进制代码的路径。



