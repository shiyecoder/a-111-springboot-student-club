# 基于SpringBoot+Vue的学生社团管理系统的设计与实现

**项目编号** `A-111`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-111，基于SpringBoot+Vue的学生社团管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统为高校学生社团管理系统，采用前后端分离架构，后端使用SpringBoot + MyBatis + MySQL，前端使用Vue3 + Element Plus。系统支持三种角色：学生、社团负责人、系统管理员。

为管理员提供活动、仪表盘、用户、Club、Showcase、Finance等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 核心功能

**社团负责人 (leader)**

管理社团成员（审核加入/退出申请）。发布社团活动（需管理员审核）。

**模块1：用户管理**

- **注册**　支持学生注册，填写用户名、密码、姓名、学号、手机号、邮箱、头像上传。
- **登录**　用户名+密码登录，区分三种角色。
- **个人信息**　查看和编辑个人资料，支持头像上传。
- **用户管理(管理员)**　查看用户列表、搜索、编辑、删除用户，分配角色。

**模块2：社团管理**

- **社团列表**　展示所有社团信息，支持搜索、分页。
- **创建社团**　学生可申请创建社团（需管理员审核），填写名称、类别、简介、Logo上传。
- **社团审核**　管理员审核社团创建/解散申请。
- **社团详情**　查看社团基本信息、成员列表、活动历史。
- **编辑社团**　社团负责人编辑社团信息。
- **解散社团**　社团负责人申请解散（需管理员审核）。
- **加入社团**　学生申请加入社团（需社团负责人审核）。
- **退出社团**　学生申请退出社团。
- **成员管理**　社团负责人查看/管理成员，审核入团申请。

**模块3：活动管理**

- **活动列表**　展示所有活动信息，支持搜索和分页。
- **发布活动**　社团负责人创建活动，填写名称、描述、时间、地点、人数限制、封面图上传。
- **活动审核**　管理员审核活动发布申请。
- **活动报名**　学生在线报名参加活动。
- **报名管理**　社团负责人查看/管理报名记录。
- **活动详情**　查看活动详细信息及报名情况。

**模块4：经费管理**

- **经费记录**　查看社团经费收支明细，支持分页。
- **新增记录**　社团负责人添加经费收支记录。
- **经费统计**　按社团统计经费收支情况。

**模块5：消息通知**

- **公告管理**　管理员发布/编辑/删除系统公告。
- **公告列表**　所有用户查看公告列表，支持分页。
- **留言管理**　学生在线留言，管理员查看/回复/删除留言。

**模块6：数据统计（管理员首页仪表盘）**

- **社团数量统计**　按社团类别统计各类社团数量（饼图）。
- **成员增长趋势**　近6个月社团成员增长趋势（折线图）。
- **活动数量统计**　近6个月活动发布数量（柱状图）。
- **活动参与率**　各社团活动参与率排名（横向柱状图）。
- **用户角色分布**　系统用户角色分布统计（环形图）。
- **经费收支对比**　近6个月社团经费收支对比（双轴图）。
- **热门社团TOP5**　成员数量最多的前5个社团（柱状图）。

- **AI智能问答**　集成DeepSeek大模型，通过SSE流式输出提供实时智能对话，辅助社团管理咨询。

与社团负责人共享Dashboard页面，但管理员可看到全局数据。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

**技术要求**

- **图片上传**　使用文件上传组件，保存至D盘根目录。
- **分页**　所有列表接口均支持分页。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-111/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
