# 青岛滨海学院中央图书馆座位预约系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51736) · [GitHub](https://github.com/ouyangxiaobai/bh-library-seats) · [Gitee](https://gitee.com/asdfasdasdfe/bh-library-seats)

图书馆按区域组织座位，读者可查看座位分布并预约。BlockController 管理区域，BookController 处理预约，ChartController 汇总统计。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 系统登录

![系统登录](docs/1.png)

### 座位分布

![座位分布](docs/2.png)

### 预约操作

![预约操作](docs/3.png)

### 使用统计

![使用统计](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 18 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_library_seats CHARACTER SET utf8mb4;
USE db_library_seats;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 编辑 [连接属性](src/config.properties)，将上下文设为 LibrarySeats。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/LibrarySeats`，访问 `http://localhost:8080/LibrarySeats/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

新建测试区域和座位，预约一个时段后刷新座位图。取消预约，核对可用状态。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
activation.jar
aopalliance.jar
apache-mime4j-0.6.jar
asm.jar
aspectjrt.jar
aspectjweaver.jar
cglib-2.1.3.jar
cglib-nodep-2.1_3.jar
commons-beanutils-1.8.0.jar
commons-codec-1.9.jar
commons-collections-3.2.1.jar
commons-dbcp-1.4.jar
commons-fileupload-1.2.1.jar
commons-fileupload-1.3.1.jar
commons-httpclient-3.0.1.jar
commons-io-1.4.jar
commons-io-2.4.jar
commons-lang-2.4.jar
commons-logging-1.1.1.jar
cssparser-0.9.5.jar
dsn.jar
ezmorph-1.0.4.jar
gimap.jar
iText-2.1.1.jar
imap.jar
jackson-all-1.6.2.jar
jackson-core-asl-1.6.2.jar
jackson-mapper-asl-1.6.2.jar
jcommon-1.0.13.jar
jfreechart-1.0.10-experimental.jar
jfreechart-1.0.10-swt.jar
jfreechart-1.0.10.jar
jmf.jar
jsf-api.jar
jsf-impl.jar
json-lib-2.2.1-jdk15.jar
json.jar
jstl-1.2.jar
junit.jar
log4j-1.2.15.jar
mail.jar
mailapi.jar
mybatis-3.0.2.jar
mybatis-spring-1.0.0-RC2.jar
mysql-connector-java-8.0.11.jar
nekohtml-1.9.14.jar
org.springframework.aop-3.0.5.RELEASE.jar
org.springframework.asm-3.0.5.RELEASE.jar
org.springframework.aspects-3.0.5.RELEASE.jar
org.springframework.beans-3.0.5.RELEASE.jar
org.springframework.context-3.0.5.RELEASE.jar
org.springframework.context.support-3.0.5.RELEASE.jar
org.springframework.core-3.0.5.RELEASE.jar
org.springframework.expression-3.0.5.RELEASE.jar
org.springframework.jdbc-3.0.5.RELEASE.jar
org.springframework.transaction-3.0.5.RELEASE.jar
org.springframework.web-3.0.5.RELEASE.jar
org.springframework.web.servlet-3.0.5.RELEASE.jar
poi-3.6-20091214.jar
poi-ooxml-3.7-20101029.jar
poi-ooxml-schemas-3.7-20101029.jar
pop3.jar
sac-1.3.jar
serializer-2.7.1.jar
servlet.jar
smtp.jar
swtgraphics2d.jar
ueditor-1.1.1.jar
xalan-2.7.1.jar
xercesImpl-2.9.1.jar
xml-apis-1.3.04.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
