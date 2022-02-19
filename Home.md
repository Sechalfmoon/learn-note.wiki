**# 创建代码仓库**
首先配置一下身份，这样在提交代码的时候Git就可以知道是谁提交的了。打开Git Bash，输入下面的命令

git config --global user.name chuan
git config -global user.email "email.com"

**# 拉取代码**
git clone https://github.com/Sechalfmoon/wechat-app.git

**#让git忽略ssl证书错误**
git config --global http.sslVerify "false"