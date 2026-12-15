# 基于SpringBoot+微信小程序的本地小众美食探店分享系统的设计与实现

**项目编号** `A-229`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-229，基于SpringBoot+微信小程序的本地小众美食探店分享系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于微信小程序的本地小众美食探店分享平台，旨在解决小众美食信息传播不畅、商户引流困难等问题。系统包含三个端：微信小程序端（用户/商户使用）、Web管理后台（管理员使用）、后端API服务。

为管理员提供店铺、仪表盘、Note、角色、菜单、菜品等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统管理，审核内容，管理用户、商户、菜单、角色等。
- **用户(user)**　浏览探店内容、发布探店笔记、评论、收藏、投票等。
- **商户(merchant)**　管理店铺信息、发布菜品、查看评论等。

#### 核心功能

**首页仪表盘（数据统计图表）**

用户注册趋势折线图（近7天/30天）。探店笔记发布数量柱状图（近7天）。热门店铺TOP10排行榜条形图。用户活跃度统计折线图（每日活跃用户数）。评论数量统计柱状图（近7天）。

文件上传管理（保存到D盘根目录）。

发布探店笔记（图片上传、标签选择）。

店铺详情（基本信息、特色菜品、营业时间、地址）。

个人信息管理（头像上传、昵称修改）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户ID / 点赞类型：1-探店笔记 2-评论 / 点赞对象ID / 创建时间。

- **展示列**　商户用户ID / 店铺名称 / 店铺封面图 / 店铺简介 / 详细地址 / 经度 / 纬度 / 联系电话。

- **展示列**　所属店铺ID / 菜品名称 / 菜品图片 / 价格 / 菜品描述 / 是否特色菜：0-否 1-是 / 分类ID / 状态：0-下架 1-上架。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，21 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

**数据库表设计**

sys_role_menu（角色菜单关联表）。sys_user_role（用户角色关联表）。shop_tag（店铺标签关联表）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/01.jpg)
[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/02.jpg)

[![商家管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/03.jpg)
[![系统界面5](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/04.jpg)

[![评论管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/05.jpg)
[![公告管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/06.jpg)

[![列表页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/07.jpg)
[![演示视频 00:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/08.jpg)

[![演示视频 00:24](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/09.jpg)
[![演示视频 00:35](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-229/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-229」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
