# 校园社团活动与报名管理系统

本地教学项目，覆盖活动、社团、公告和报名管理。首次运行生成 SQLite 教学库。

## 系统截图

**校园活动与报名**

卡片显示活动地点、时间、报名进度和类型，点开可查看详情。

![校园活动与报名](docs/screenshots/workspace-activities.webp)

**日程列表**

可在卡片与日程列表之间切换，保留关键词、类型和状态筛选。

![日程列表](docs/screenshots/workspace-agenda.webp)

**活动详情与报名状态**

打开单场活动，查看活动说明、名额和报名操作。

![活动详情与报名状态](docs/screenshots/workspace-detail.webp)

**学生工作台**

查看学生活动和报名概览，进入各项常用功能。

![学生工作台](docs/screenshots/workspace-dashboard.webp)

**登录青禾**

使用学生或管理员账号进入对应工作区。

![登录青禾](docs/screenshots/workspace-login.webp)

**发布活动表单**

管理员设置时间、地点、容量、社团、封面和发布状态。

![发布活动表单](docs/screenshots/workspace-create.webp)

**统计分析**

核对活动分类、参与和到场相关统计。

![统计分析](docs/screenshots/workspace-reports.webp)

**手机端校园活动**

在窄屏上操作筛选和视图切换。

![手机端校园活动](docs/screenshots/workspace-mobile.webp)

活动缩略图是为教学活动生成的场景示例。

## 启动

~~~powershell
python -m pip install -r requirements.txt
python app.py
~~~

打开启动日志中的本地地址。可使用学生教学账号 `student` / `student123`，或管理员 `admin` / `admin123`。演示数据与账号仅用于本机练习。
