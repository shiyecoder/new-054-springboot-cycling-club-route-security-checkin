# 基于SpringBoot+Vue的骑行俱乐部路线规划与安全打卡系统

**项目编号** `NEW-054`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-054，基于SpringBoot+Vue的骑行俱乐部路线规划与安全打卡系统」。具体材料以回复为准。

## 项目简介

路线在线规划与分享、活动报名、途中安全打卡、掉队预警与紧急联系人，骑行数据（里程、爬升、均速）自动记录并生成轨迹海报。

骑行活动路线靠发 GPX 文件，新手看不懂。途中掉队没人知道，出事故找不到人，俱乐部也不敢组织长距离活动。

#### 适用角色

- **骑友**　查看路线、报名活动、途中打卡。
- **领队**　规划路线、发布活动、查看队伍位置。
- **俱乐部**　路线库、活动审核、安全管理。

#### 核心功能

- **地图划线**　规划路线并计算里程爬升。

- **途中打卡**　到点打卡，超时提醒。

- **海报**　生成带路线图的成绩海报。

#### 业务流程与规则

**核心业务流程**

领队在地图上规划路线，标注补给点与危险路段。发布活动，设置分组（快慢队）与集合点。出发签到，途中每 10 公里或补给点打卡。超时未打卡自动提醒领队，可触发 SOS。活动结束生成轨迹与数据海报。

**关键业务规则**

未填写紧急联系人与健康声明不可报名。超过预计到达时间 30 分钟未打卡，自动提醒领队。SOS 触发后立即推送领队与紧急联系人，并记录处置。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **骑行路线**　相关记录包括路线名、里程 km、累计爬升 m、休闲、进阶、挑战、轨迹点 JSON、补给点 JSON。
- **骑行活动**　相关记录包括路线、领队、集合时间、集合点、分组说明、报名中、进行中、已结束、已取消。
- **报名**　相关记录包括活动、骑友、紧急联系人、紧急电话、快队、慢队、已报名、已签到、已取消。
- **途中打卡**　相关记录包括活动、骑友、打卡点、经度、纬度、时间、是否 SOS。
- **骑行数据**　相关记录包括活动、骑友、里程、均速 km/h、时长分钟、轨迹海报。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用骑行路线、骑行活动、报名定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-054/10.jpg)

### 功能要点

- 路线规划

- 活动与安全

- 数据与海报

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-054」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
