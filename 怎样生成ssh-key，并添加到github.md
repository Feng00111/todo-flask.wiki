
## 第一步，检查本机电脑中现有的SSH密钥
ref [github checking-for-existing-ssh-keys](https://help.github.com/en/articles/checking-for-existing-ssh-keys)
1. 打开Git Bash

2. 输入 `ls -al ~/.ssh`, 列出`.ssh`目录下文件列表

3. 检查目录列表以查看您是否已拥有公共SSH密钥，公钥是以 `.pub` 后缀的文件

## 第二步，生成新的SSH密钥
1. 打开Git Bash

2. 粘贴下面的文本，替换您的GitHub电子邮件地址。
```
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
> 这将使用提供的电子邮件作为标签创建一个新的ssh密钥。

3. 当系统提示您“输入要保存密钥的文件”时，按Enter键。这接受默认文件位置。

```
> Enter a file in which to save the key (/c/Users/you/.ssh/id_rsa):[Press enter]
```

4. 在提示符下，键入安全密码。可按Enter键跳过，不设置密码（建议）。
```
> Enter passphrase (empty for no passphrase): [Type a passphrase]
> Enter same passphrase again: [Type passphrase again]
```