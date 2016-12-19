1.修改配置文件redis.conf

将这行 # requirepass foobared去掉注释，foobared改为自己的密码，我在这里改为123456

2.kill掉redis进程【记得先备份】，重启redis

sudo kill pid

3.再次登录redis客户端，输入info，会提示

127.0.0.1:6379> get name

(error) NOAUTH Authentication required. 表示没有权限

4.输入AUTH 12345，会提示 (error) ERR invalid password。密码错误

5.输入AUTH 123456，会提示ok.表示登录成功

127.0.0.1:6379> AUTH admin

OK


**在Java编程中获取连接后要在Jedis对象后加上**

`jedis.auth("设置的密码");`
