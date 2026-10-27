# java百货中心管理系统

> 🎓 **计算机毕业设计 · java百货中心管理系统**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/13.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>java百货中心管理系统</h1>
<h2>项目概述</h2>
<p>本项目名为“java百货中心管理系统”，旨在构建一个集前台用户交互与后台数据管理于一体的综合性商业服务平台。系统核心功能涵盖商品信息管理、库存入库记录、订单处理及评论互动、公告发布以及用户权限管理等模块，适用于中小型百货商店或线上零售场景的日常运营需求。技术架构上，后端采用 Spring Boot 框架结合 MyBatis-Plus 实现高效的数据持久层操作，引入 Apache Shiro 进行安全认证与授权；前端基于 Vue 框架构建单页应用，实现了前后端分离的开发模式。通过该系统，管理员可集中管控商品与订单数据，普通用户则能便捷地浏览商品、下单及查看个人中心信息，有效提升了百货中心的管理效率与用户体验。</p>
<h2>技术架构</h2>
<h3>1. 总体架构设计</h3>
<p>系统采用经典的前后端分离架构（Vue-integrated），分为表现层、业务逻辑层和数据访问层。</p>
<ul>
<li><strong>表现层</strong>：由 Vue.js 构建，负责页面渲染、路由跳转及用户交互。包含前台展示端和后台管理端两套视图体系。</li>
<li><strong>业务逻辑层</strong>：基于 Spring Boot 框架，利用其自动配置特性快速搭建 RESTful API 接口服务。集成 Apache Shiro 实现身份认证、会话管理及细粒度的权限控制。</li>
<li><strong>数据访问层</strong>：使用 MyBatis-Plus 作为 ORM 框架，简化了 CRUD 操作的代码量，并通过 mysql-connector-java 驱动连接 MySQL 数据库。</li>
</ul>
<h3>2. 核心技术选型理由</h3>
<ul>
<li><strong>Spring Boot</strong>：提供了开箱即用的微服务基础能力，简化了配置流程，适合快速开发企业级应用。</li>
<li><strong>MyBatis-Plus</strong>：在保留 MyBatis 灵活性的基础上，增强了通用 CRUD 功能和分页插件，提高了开发效率并降低了 SQL 注入风险。</li>
<li><strong>Apache Shiro</strong>：轻量级的安全框架，能够轻松实现用户登录验证、角色权限分配及资源访问控制，保障系统安全性。</li>
<li><strong>Vue.js</strong>：响应式数据绑定机制使得界面更新更加流畅，组件化开发模式便于维护复杂的后台管理界面。</li>
</ul>
<h3>3. 数据库设计要点</h3>
<p>根据路由与功能模块推断，数据库主要包含以下核心实体表：</p>
<ul>
<li><strong>用户表 (yonghu/users)</strong>：存储注册用户的基本信息及账号状态。</li>
<li><strong>商品信息表 (shangpinxinxi)</strong>：记录商品名称、价格、库存、分类等详细属性。</li>
<li><strong>商品类型表 (shangpinleixing)</strong>：用于对商品进行分类管理。</li>
<li><strong>商品入库表 (shangpinruku)</strong>：记录商品的进货批次、数量及时间，关联商品ID。</li>
<li><strong>订单表 (wodedingdan)</strong>：存储用户的购买记录、订单状态及总金额。</li>
<li><strong>评论表 (discusswodedingdan)</strong>：记录用户对已购商品或订单的评价内容。</li>
<li><strong>公告表 (news)</strong>：存储系统发布的新闻或通知信息。</li>
</ul>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h2>功能模块</h2>
<h3>1. 前台用户端功能</h3>
<p>前台面向普通消费者，提供商品浏览、交易及个人中心服务。</p>
<ul>
<li><strong>首页展示 (<code>/index/yonghuList</code> 等聚合入口)</strong>：展示最新公告、热门商品列表及推荐内容。</li>
<li><strong>用户注册与登录 (<code>/yonghuRegister</code>, <code>/index/yonghuDetail</code>)</strong>：新用户需填写基本信息完成注册，已有账户可通过凭证登录进入个人中心。</li>
<li><strong>商品浏览与搜索 (<code>/index/shangpinxinxiList</code>, <code>/index/shangpinxinxiDetail</code>)</strong>：用户可以按分类查看所有上架商品，点击查看详情获取图片、描述及价格信息。</li>
<li><strong>商品分类导航 (<code>/index/shangpinleixingList</code>, <code>/index/shangpinleixingDetail</code>)</strong>：提供清晰的类目树状结构，帮助用户快速定位所需商品类型。</li>
<li><strong>我的订单管理 (<code>/index/wodedingdanList</code>, <code>/index/wodedingdanAdd</code>, <code>/index/wodedingdanDetail</code>)</strong>：用户可查看历史订单列表，创建新订单（模拟下单流程），并查看订单详情及状态。</li>
<li><strong>订单评论 (<code>/index/discusswodedingdan</code> 对应的前台交互)</strong>：允许用户对完成的订单或商品发表评价。</li>
<li><strong>个人中心 (<code>/index/yonghuCenter</code>)</strong>：用户可修改个人资料、查看收藏或历史行为记录。</li>
<li><strong>公告资讯 (<code>/index/newsList</code>)</strong>：阅读百货中心发布的最新动态或促销信息。</li>
</ul>
<h3>2. 后台管理端功能</h3>
<p>后台面向管理员，提供全面的数据管理与系统配置功能。</p>
<ul>
<li><strong>系统登录 (<code>admin/login</code>)</strong>：管理员专属入口，通过 Shiro 进行身份校验。</li>
<li><strong>用户管理 (<code>/users</code>, <code>/yonghu</code>)</strong>：查看所有注册用户列表，执行禁用、删除或重置密码等操作。</li>
<li><strong>商品信息管理 (<code>/shangpinxinxi</code>)</strong>：支持商品的新增、编辑、上下架及删除操作，维护商品库完整性。</li>
<li><strong>商品分类管理 (<code>/shangpinleixing</code>)</strong>：配置商品所属类别，确保前台导航结构的准确性。</li>
<li><strong>商品入库管理 (<code>/shangpinruku</code>)</strong>：记录每次进货的商品明细、数量及供应商信息，同步更新库存数据。</li>
<li><strong>订单管理 (<code>/wodedingdan</code>)</strong>：监控所有用户的订单状态，支持发货确认、退款处理等后台操作。</li>
<li><strong>评论管理 (<code>/discusswodedingdan</code>)</strong>：审核用户提交的评论内容，删除违规或不实评价。</li>
<li><strong>公告信息管理 (<code>/news</code>)</strong>：发布、编辑或删除系统通知，实时推送至前台首页。</li>
<li><strong>系统配置 (<code>/config</code>)</strong>：设置网站基本参数，如Logo、名称、联系方式等全局配置项。</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统基于 Apache Shiro 实现 RBAC（基于角色的访问控制）模型，主要划分为两类角色：</p>
<h3>1. 普通用户 (User)</h3>
<ul>
<li><strong>权限范围</strong>：仅拥有前台页面的访问权限及部分个人数据的读写权。</li>
<li><strong>可访问功能</strong>：</li>
<li>浏览所有公开的商品、分类及公告信息。</li>
<li>注册新账号、登录系统。</li>
<li>查看和编辑自己的个人信息（<code>/index/yonghuCenter</code>）。</li>
<li>创建和管理属于自己的订单（<code>/index/wodedingdan...</code>）。</li>
<li>对自己购买的订单进行评论。</li>
<li><strong>限制</strong>：无法访问任何后台管理路由（如 <code>/admin/*</code>），无法查看其他用户的信息或订单，无权修改商品库存或发布公告。</li>
</ul>
<h3>2. 管理员 (Admin)</h3>
<ul>
<li><strong>权限范围</strong>：拥有系统的最高权限，可访问后台所有管理模块及前台展示页面。</li>
<li><strong>可访问功能</strong>：</li>
<li><strong>用户管理</strong>：增删改查用户信息，冻结或解冻账号。</li>
<li><strong>商品管理</strong>：全权管理商品基础信息、分类标签及入库记录。</li>
<li><strong>订单管理</strong>：查看所有订单，处理异常订单，导出报表（若支持）。</li>
<li><strong>内容管理</strong>：发布新闻公告，审核用户评论。</li>
<li><strong>系统设置</strong>：修改全局配置参数。</li>
<li><strong>限制</strong>：通常不直接参与前台购物流程，但具备模拟用户视角查看数据的能力。</li>
</ul>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>一体化前后端分离架构</strong>：虽然部署为整体项目，但在代码层面严格区分了 <code>front</code> 和 <code>admin</code> 的路由体系与视图组件，既保证了管理界面的专业性，又维持了用户界面的轻量化体验。</li>
<li><strong>完善的库存闭环管理</strong>：通过“商品入库”模块与“商品信息”模块的联动，实现了从进货登记到销售扣减的逻辑闭环，相较于简单的单体商城，更贴近真实百货中心的供应链管理模式。</li>
<li><strong>基于 Shiro 的安全防护</strong>：引入了成熟的 Apache Shiro 框架，而非简单的 Session 判断，提供了包括加密存储密码、会话超时控制、URL 拦截在内的多层次安全防护，保障了用户隐私与交易数据的安全性。</li>
<li><strong>灵活的配置化管理</strong>：后台设有独立的 <code>/config</code> 路由，允许管理员在不修改代码的情况下动态调整系统基础参数，提升了系统的可维护性和扩展性。</li>
</ol>
<h2>部署环境</h2>
<p>为确保“java百货中心管理系统”正常运行，需准备以下软硬件环境：</p>
<h3>1. 硬件环境</h3>
<ul>
<li><strong>服务器/PC</strong>：建议内存不低于 8GB，硬盘剩余空间至少 20GB。</li>
<li><strong>处理器</strong>：Intel Core i5 或同等性能以上 CPU。</li>
</ul>
<h3>2. 软件环境</h3>
<ul>
<li><strong>操作系统</strong>：Windows 10/11, Linux (CentOS 7+, Ubuntu 20.04+), 或 macOS。</li>
<li><strong>JDK</strong>：Java Development Kit 1.8 或以上版本（推荐 JDK 1.8，兼容性好）。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0 及以上版本。</li>
<li><strong>Web 容器</strong>：内置 Tomcat（由 Spring Boot 提供），无需单独安装外部 Tomcat。</li>
<li><strong>Node.js</strong>：v12.x 或 v14.x 版本（用于编译 Vue 前端资源，若前端已打包为静态文件则可选）。</li>
<li><strong>Maven</strong>：3.6+ 版本（用于后端依赖管理与项目构建）。</li>
</ul>
<h3>3. 开发工具（可选）</h3>
<ul>
<li><strong>IDE</strong>：IntelliJ IDEA 或 Eclipse。</li>
<li><strong>数据库管理工具</strong>：Navicat Premium 或 DBeaver。</li>
<li><strong>浏览器</strong>：Chrome, Firefox, Edge 等现代浏览器。</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h4>前台-首页</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="前台-首页"></a></p>
<h4>前台-登录</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="前台-登录"></a></p>
<h4>前台-用户注册</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="前台-用户注册"></a></p>
<h3>后台管理端</h3>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台-登录页"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-公告信息"></a></p>
<h4>后台-商品入库</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台-商品入库"></a></p>
<h4>后台-商品信息</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台-商品信息"></a></p>
<h4>页面-首页</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="页面-首页"></a></p>
<h4>后台-我的订单</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="后台-我的订单"></a></p>
<h4>后台-我的订单评论</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="后台-我的订单评论"></a></p>
<h4>后台-用户</h4>
<p><a href="https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="后台-用户"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | java百货中心管理系统 |
| 运行截图 | 本文 12 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github](https://geekcode.top/archives/java%E7%99%BE%E8%B4%A7%E4%B8%AD%E5%BF%83%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
