## 功能
### 能够统计下面这些数据
* 从客户端接受的总字节数
* 发送到客户端的总字节数
* 总连接数
* 总请求数
* 状态为2XX的请求总数
* 状态为3XX的请求总数
* 状态为4XX的请求总数
* 状态为5XX的请求总数
* 状态为其他的请求总数
* 总rt

### 能够支持多个统计，每个统计可以指定条件进行分类
* 按域名
* 按location
* 按用户
....

### 能够指定只显示某些统计，默认会显示全部统计内容

## 使用
### 范例
<pre>
http {
    req_status_zone server "$host,$server_addr:$server_port" 10M;
    server {
       location /us {
           req_status_show;
    }

    req_status server;
}
</pre>

建立一个名为server的统计组，组内的key是"$host,$server_addr:$server_port"，对于所有HTTP请求开启按此key的分类统计，并对外提供/us接口展现统计结果。

### 指令

<pre>
指令：req_status_zone zone_name value size;
默认值：无
范围：main
</pre>

创建统计使用的共享内存。zone_name是共享内存的名称，value设置用于计算共享内存的key的内容，支持变量。size是共享内存的大小。
举例：
req_status_zone server "$host$uri" 10M;

<pre>
指令：req_status zone_name1 [zone_name2 [zone_name3]];
默认值：无
范围：main、srv、loc
</pre>

开启统计，可以指定同时统计多个目标，每一个zone_name对应一个目标。

<pre>
指令：req_status_show [zone_name1 [zone_name2 [...]]];
默认值：所有建立的共享内存目标
范围：loc
</pre>

指定访问此location时返回request统计状态。可指定返回部分目标的统计结果。

### 输出格式
一个统计项为一行，格式如下：
<pre>
key,bytes_in_total,bytes_out_total,conn_total,req_total,2xx,3xx,4xx,5xx,others,rt
</pre>
* key               定义的键的解析值，如果key中含有","，会原样输出
* bytes_in_total    从客户端接收流量总和
* bytes_out_total   发送到客户端流量总和
* conn_total        处理过的连接总数
* req_total         处理过的总请求数
* 2xx               响应状态为2xx的请求总数
* 3xx               响应状态为3xx的请求总数
* 4xx               响应状态为4xx的请求总数
* 5xx               响应状态为5xx的请求总数
* others            响应状态为其他的请求总数
* rt                处理过的请求的总处理时间