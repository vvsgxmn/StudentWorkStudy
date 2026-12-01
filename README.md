# 基于SpringBoot+Vue的学生勤工助学系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校校内勤工助学场景的数字化管理平台，针对岗位信息分散、纸质申请流转缓慢、考勤核验与酬金统计依赖人工等问题，将岗位推荐与检索、在线报名、面试录用、考勤填报、工时审核、月度酬金发放及评价反馈整合为完整业务闭环。学生可集中追踪申请进度、核对助学收入，管理人员可统一维护岗位资源与资助服务。

系统采用 Spring Boot、MyBatis-Plus、MySQL 与 Vue、TypeScript 前后端分离架构，通过 JWT 和路由守卫区分学生、管理员两类角色。录用结果联动招聘名额，考勤仅面向已录用岗位开放，月度酬金依据审核通过的工时与岗位时薪计算，并记录绩效补贴和发放状态；结合 ECharts 看板、政策公告及资料维护，适合作为毕业设计、课程设计与高校资助业务流程参考。

## 主要功能模块

- **统一认证与账号管理**：支持学生注册、账号登录与角色分流，结合 JWT、路由守卫和接口身份校验隔离双端权限，管理员可维护档案、启停账号及重置密码
- **学生首页与岗位推荐**：集中展示在招岗位、用工单位、在岗学生和已发酬金指标，提供推荐岗位卡片、最新公告与业务入口，支持从首页直达岗位详情
- **岗位大厅与收藏**：按关键词、分类、用工单位、固定或临时性质及招聘状态组合检索，分页查看岗位并切换收藏，在我的收藏中快捷访问或取消收藏
- **岗位详情与在线申请**：展示岗位职责、时段、时薪、月工时上限、剩余名额和单位联系人，学生填写空闲时段、申请理由与困难说明并上传证明材料，拦截重复有效申请
- **申请审核与面试录用**：学生追踪申请状态、面试安排和审核意见，可撤回待审申请；管理员审阅材料、安排面试并决定录用，录用人数联动岗位名额与招满状态
- **考勤填报与工时核验**：仅允许已录用学生申报岗位工时，填写日期、起止时间、工作内容与佐证图片，限制单次0.5至8小时；管理员按月核验或驳回，学生可删除待核验记录
- **月度酬金核算与发放**：按月份、学生和岗位汇总已审核通过的工时，结合岗位时薪自动生成基础酬金，支持绩效补贴、手动补录与确认发放，学生查看实发金额和发放明细
- **岗位与基础资源管理**：管理员维护岗位封面、招聘人数、截止时间、推荐标记及招聘状态，配置用工单位档案、月度预算和实景图，以及岗位分类、参考时薪与排序
- **政策公告与评价互动**：按政策解读、通知公告、发放公示和招聘动态发布与置顶公告；学生对岗位评分、填写标签并晒图，管理员集中管理评价并回复，前台同步展示
- **个人档案与资助资料**：学生维护头像、学籍、学院专业、困难认定等级、技能简介及补贴银行卡，支持原密码校验后修改密码，为申请与酬金发放提供资料支撑
- **管理数据可视化**：看板汇总岗位招聘、待审申请、核定工时与酬金指标，通过 ECharts 展示岗位分类、用工单位名额和月度酬金趋势，并呈现近期申请列表

## 技术架构

- **后端**：Spring Boot + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E5%AD%A6%E7%94%9F%E9%A6%96%E9%A1%B5.png" alt="学生首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E5%B2%97%E4%BD%8D%E5%A4%A7%E5%8E%85.png" alt="岗位大厅" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E6%88%91%E7%9A%84%E5%8A%A9%E5%AD%A6.png" alt="我的助学" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E5%B2%97%E4%BD%8D%E7%AE%A1%E7%90%86.png" alt="岗位管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E5%B7%A5%E6%97%B6%E5%AE%A1%E6%A0%B8.png" alt="工时审核" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E9%85%AC%E9%87%91%E5%8F%91%E6%94%BE.png" alt="酬金发放" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/studentworkstudy/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
