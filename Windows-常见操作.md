### 查看端口所占用的程序

```
查看被占用端口对应的PID，输入命令：netstat -aon|findstr "49157"
找到对应的PID之后。
继续输入：tasklist|findstr "2720"，
查找PID对应的任务名。
```