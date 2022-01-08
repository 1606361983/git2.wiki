Git认证

安装Git后首先要做的事情是设置你的用户名称和e-mail地址。

- 全局配置

```
git config --global user.name "你的用户名"  #名称
git config --global user.email "你的邮箱"   #邮箱
```

对应的配置文件位置：C:\Users\“用户名”\ .gitconfig

- 分项目配置

```
$ git config user.name "你的用户名"  #名称
$ git config user.email "你的邮箱"   #邮箱
```

对应配置文件位置：该项目中.git文件夹下config文件



- SSH公钥

使用远程仓库时，设置本机绑定SSH公钥，可以实现免密码登录！

```
# 进入 C:\Users\用户名\.ssh 目录
# 生成公钥
ssh-keygen -t rsa
```

将生成好的id_rsa.pub文件内容贴到远程仓库中对应的SSH秘钥中。