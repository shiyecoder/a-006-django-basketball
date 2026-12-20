# 基于Django+Vue的篮球赛事管理

**项目编号** `A-006`  
**技术栈** Django / Vue

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 A-006，基于Django+Vue的篮球赛事管理」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

本系统是一个功能全面、操作便捷的篮球赛事管理与分析系统，基于Python+Django+MySQL+Vue3+Element-Plus技术栈开发。系统涵盖球员信息管理、球队管理、赛事组织管理、赛程安排、成绩统计、数据分析等多个核心功能模块，支持多角色权限管理。

**功能范围覆盖**　赛事创建管理、单双循环赛程生成、场地自动分配、球队与球员档案、比赛成绩录入、球员数据排行。

#### 核心功能

**用户管理模块**

- **注册功能**　用户注册账号，选择角色（参赛人员/观众），管理员由系统预设。
- **个人信息管理**　修改个人信息（昵称、手机、邮箱等）、修改密码、上传头像（右上角同步显示）。
- **用户列表管理（管理员）**　查看所有用户、搜索、启用/禁用账号。

**权限管理模块**

- **菜单管理**　管理系统菜单（增删改查），支持多级菜单，隐藏菜单管理选项避免普通角色看到。
- **角色管理**　管理系统角色（增删改查），为角色分配菜单权限。
- **菜单分配**　为角色分配对应的菜单，菜单根据角色权限动态获取。

**球队管理模块**

- **球队信息管理**　创建、编辑、删除球队（队名、队标图片上传、简介、教练、联系方式等）。
- **球队列表**　分页展示所有球队，支持按队名搜索。
- **球队详情**　查看球队详细信息及其球员列表。

**球员管理模块**

- **球员信息管理**　录入、编辑、删除球员信息（姓名、照片上传、球衣号码、位置、身高、体重、所属球队等）。
- **球员列表**　分页展示所有球员，支持按姓名、球队、位置搜索。
- **球员详情**　查看球员详细信息及比赛数据统计。

**赛事管理模块**

- **赛事创建**　录入赛事名称、类型（联赛/杯赛/友谊赛）、时间范围、场地、赛事海报图片上传、描述等。
- **赛事列表**　分页展示所有赛事，支持按名称、类型、状态搜索。
- **赛事详情**　查看赛事信息、参赛球队、赛程安排等。
- **赛事报名**　球队报名参加赛事，管理员审核报名。

**赛程管理模块**

- **赛程安排**　手动录入对阵信息（主队、客队、比赛时间、场地）。
- **赛程列表**　分页展示赛程，支持按赛事、日期、球队搜索。
- **赛程详情**　查看对阵双方、比赛时间地点等信息。

**成绩管理模块**

- **成绩录入**　录入比赛成绩（比分、球员数据：得分、篮板、助攻、抢断、盖帽、犯规等）。
- **成绩列表**　分页展示比赛成绩，支持按赛事、球队搜索。
- **球员数据统计**　查看球员赛季各项数据汇总。

**数据统计与展示模块（首页仪表盘）**

- **图表1**　赛事数量统计（按月/按类型 - 柱状图）。
- **图表2**　球员得分排行榜TOP10（横向柱状图）。
- **图表3**　球队胜率排行（饼图/环形图）。
- **图表4**　各位置球员分布（饼图）。
- **图表5**　近期比赛数量趋势（折线图）。
- **图表6**　球员篮板/助攻排行TOP10（柱状图）。
- **图表7**　赛事状态分布（进行中/已结束/未开始 - 环形图）。

**新闻公告模块**

- **公告管理**　发布、编辑、删除赛事公告（标题、内容、封面图片上传）。
- **公告列表**　分页展示公告，支持按标题搜索。
- **公告详情**　查看公告详细内容。

**场馆管理模块**

- **场馆信息管理**　创建、编辑、删除场馆（名称、地址、容量、场馆图片上传、联系方式等）。
- **场馆列表**　分页展示场馆，支持按名称搜索。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-006/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
