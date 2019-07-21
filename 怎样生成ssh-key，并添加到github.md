
## 第一步，检查本机电脑中现有的SSH密钥
ref： [github checking-for-existing-ssh-keys](https://help.github.com/en/articles/checking-for-existing-ssh-keys)
1. 打开Git Bash

2. 输入 `ls -al ~/.ssh`, 列出`.ssh`目录下文件列表

3. 检查目录列表以查看您是否已拥有公共SSH密钥，公钥是以 `.pub` 后缀的文件

## 第二步，生成新的SSH密钥
ref：[generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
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

## 第三步，将新SSH密钥添加到您的 GitHub 帐户
ref：[adding-a-new-ssh-key-to-your-github-account](https://help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account)
1. 将SSH密钥复制到剪贴板。
```
$ clip < ~/.ssh/id_rsa.pub
```

2. 在任意页面的右上角，单击您的个人资料照片，然后单击“Settings”

3. 在用户设置侧栏中，单击"SSH and GPG keys"

4. 单击“New SSH Key”或“Add SSH Key”

5. 在“Title”字段中，为新密钥添加描述性标签。例如，如果您使用的是个人Mac，则可以将此键称为“Personal MacBook Air”

6. 将您的密钥粘贴到“Key”字段中

7. 单击“Add SSH Key”

8. 如果出现提示，请确认您的GitHub密码。

## 第四步，使用 SSH 来 clone 代码
1. 进入到项目仓库页面
```
本仓库: [todo-flask](https://github.com/Feng00111/todo-flask)
```

2. 单击“Clone or download”

3. 如果链接，以 `https://github.com/` 开头，则点击弹窗右上角 "Use SSH"，将链接变为`git@github.com:`开头。

4. 复制`git@github.com:`开头的链接，在cmd 或 git bash 中，输入:```git clone "你复制的链接"```
```
$ git clone git@github.com:Feng00111/todo-flask.git
```

5. 如果出现提示，选 yes。