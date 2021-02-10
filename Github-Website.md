# 1. Code
## 1.1 About
> - Description
> - WebSite
> - Topics
> - Readme link to README.MD
> - License link to LICENSE
## 1.2 Releases
## 1.3 Packages
## 1.4 Environments
# 2. Issues
> 问题管理系统
# 3. Pull requests
> 代码提交系统
# 4. Actions
> 需要调查
# 5. Projects
> 项目管理系统
# 6.Wiki
> Sidebar 导航条
> Page 所有的页面
# 7.Security
# 8.Insights
> - Pulse Repostory的状态
> - Contributors 贡献者的数据
> - Community 社区
> - Traffic 流量数据
> - Commits 提交数据
> - Code frequency 代码频度
> - Dependecy graph 依赖视图
> - Network 网络
> - Forks 分叉
# 9. Settings
## 9.1 功能列表

+ 修改Repository名称
+ Repository Icon
+ 支持的功能
> + Wikis
> + 只允许Collaborators修改
> + Issues
> + Sponsorship 赞助商
> + Projects
> + 参加代码保存计划
> + 讨论
+ 合并
> 合并代码时，是否允许如下操作
> + 允许Merge
> + 允许Squash
> + 允许Rebase  

> Review和状态检查通过之后，是否允许自动合并代码

> 代码合并之后，原有的Branch是否自动删除。

+ 归档
> 归档时是否包含 LFS对象（大对象）

+ Github Pages
> 用于展示个人，组织，项目数据的网页。
> + Source 网页的路径
> + Theme 网页的主题
> + 自定义的URL

+ 危险区域
> + Repository是否可见
> + 转让所有权
> + 存档
> + 删除

## 9.2 Manage access
+ Repostory是Public还是Private.
> 通过 Setting>危险区域>是否可见 做切换

+ 管理访问者
> 添加贡献者

## 9.3 Security & analysis
+ Dependency graph 依赖视图 
> 给Github读的权限，github帮你分析出依赖视图  
> 通过 Insighs>Dependency graph 查看
+ Dependabot alerts
> 如果你的依赖受到攻击时候的警告
+ Dependabot security update
> 升级到不易受到攻击依赖

## 9.4 Branch
+ 默认branch的设置
+ Branch的保护规则
> 规则名。
> + 提交的时候，是否需要Review。
> > + Reviewer的个数。
> > + 当有新的提交（包含之前的提交）时，忽略之前的提交。
> > + 必须被代码的所有者Review。
> + 在合并之前，必须通过状态检查。
> + 提交之前，必须签名。
> + 禁止提交直接推送到匹配的分支。
> + 管理员也必须遵守此配置信息。
> + 允许强制推送
> + 允许删除

## 9.5 Webhooks
+ 当指定的事件发生的时候，github会给指定的URL发送Post请求。

## 9.6 Notifications
+ 当push发生时候的提醒信息。

## 9.7 Integrations
+ 和github整合的APP

## 9.8 Deploy keys
+ 部署的Key

## 9.9 Actions
+ Actions的权限
> + 允许所有的Actions
> + 禁止所有的Actions
> + 仅允许本地的Actions
> + 仅允许选中的Actions
+ 日志保存的时间
+ 自托管的运行着

## 9.10 环境
## 9.11 Secrets
## 9.12 Moderation settings