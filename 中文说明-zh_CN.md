# git-backup

git-backup.
## 安装插件

如果你的hexo版本是2.x.x滴，那你应该使用如下代码来安装插件：

`$ npm install hexo-git-backup@0.0.91 --save`

如果你的hexo版本是3.x.x滴，那你就得使用这个代码来安装了：

`$ npm install hexo-git-backup --save`

## 更新插件

如果你安装时使用了 --save ， 那么在你更新之前，首先得卸载原来的插件。

`$ npm remove hexo-git-backup`

`$ npm install hexo-git-backup --save`

## 配置

在_config.yml里配置这个插件

    backup:

       type: git

       repository:

          github: git@github.com:xxx/xxx.git,branchName

          gitcafe: git@github.com:xxx/xxx.git,branchName`


## 使用

`hexo backup `

或者

`hexo b`

来备份。

## 可选服务

如果你想把主题也一起备份，只需要在_config.yml文件里加入`theme: theme name,theme name`

    backup:

      type: git

      theme: coney,landscape,xxx

      repository:

         github: git@github.com:xxx/xxx.git,branchName

         gitcafe: git@github.com:xxx/xxx.git,branchName


### 注意！如果你按照上面的主题备份步骤备份了主题，那目录中的`themes/coney/.git`这个文件就会被移除掉哦。

如果你想DIY commit消息，只需要在_config.yml文件里加上一句'message: update xxx'。

    backup:

      type: git

      message: update xxx

      repository:

         github: git@github.com:xxx/xxx.git,branchName

         gitcafe: git@github.com:xxx/xxx.git,branchName



从现在开始，你就可以备份你整个的博客了！

## 存在的问题

电脑权限可能会引起一些问题。

## Error: EISDIR, open

权限导致的，直接使用'sudo hexo b'就可以了。

`sudo hexo b`
