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

### 能够支持多个统计，每个统计可以指定条件进行分类：
* 按域名
* 按location
* 按用户
....

### 能够指定只显示某些统计，默认会显示全部统计内容

## 使用
### 范例
> http {
>     req_status_zone server "$host,$server_addr:$server_port" 10M;
>     server {
>        location /us {
>            req_status_show;
>     }
> 
>     req_status server;
> }