# 第 14 周 Day 07 - 2026.12.27（周日）

> week14 收官日：P148–P152（Maven 高级）+ 闭卷自测 + 周复盘 + 掘金第 11 篇
> **后端部分（P31–P152）全部结束**

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P148 | 25:46 | Maven 高级-分模块设计与开发 |
| P149 | 37:22 | Maven 高级-继承 |
| P150 | 13:25 | Maven 高级-聚合 |
| P151 | 26:38 | Maven 高级-私服 |
| P152 | 06:00 | Web 后端开发-总结 |

**进度：JavaWeb 152 / 200 集**

## 1) 分模块设计（P148）

原来的 tlias 是一个单体工程，按**职责**拆成三个模块：

```
tlias-parent/            父工程（packaging=pom，不放代码）
├── tlias-pojo/          实体类
├── tlias-utils/         工具类（JwtUtils、AliyunOSSOperator）
└── tlias-web-management/ 业务代码（controller/service/mapper）
```

**拆分标准**：**被多处复用**的东西单独成模块。pojo 和 utils 是典型——以后新加一个 task 模块，也能直接依赖它们。

## 2) 继承（P149）

子模块通过 `<parent>` 指向父工程，获得两样东西：

**a) 统一管理版本**

```xml
<!-- 父工程 -->
<properties>
    <aliyun.sdk.version>3.18.4</aliyun.sdk.version>
    <jjwt.version>0.9.1</jjwt.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.aliyun.oss</groupId>
            <artifactId>aliyun-sdk-oss</artifactId>
            <version>${aliyun.sdk.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

```xml
<!-- 子模块：不用写版本 -->
<dependency>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-sdk-oss</artifactId>
</dependency>
```

**改一个属性值，所有子模块同步生效。**

**b) 复用依赖配置**

父工程 `<dependencies>` 里写的依赖，**所有子模块都会自动继承**（比如 lombok、spring-boot-starter）。

### 注意 `dependencies` 和 `dependencyManagement` 的区别

| 标签 | 效果 |
|---|---|
| `<dependencies>` | **直接引入**，子模块都有 |
| `<dependencyManagement>` | **只声明版本**，子模块要用还得写 `<dependency>`（不写版本） |

## 3) 聚合（P150）

```xml
<modules>
    <module>../tlias-utils</module>
    <module>../tlias-pojo</module>
    <module>../tlias-web-management</module>
</modules>
```

作用是**一次构建全部模块**：

```bash
cd tlias-parent
mvn clean install -DskipTests    # 三个子模块依次构建
```

**解决了什么痛点**：之前改完 `tlias-utils`，必须先单独 install 它，`tlias-web-management` 才能拿到新 jar。有聚合之后一条命令搞定。

## 4) 私服（P151）

用 Nexus 搭本地仓库，团队共享 jar。

**实际验证结果**：Nexus 启动秒退 → 查端口发现 **8081 被我之前启动的 Spring Boot 实例占了**。杀掉后正常启动。

```xml
<distributionManagement>
    <repository>
        <id>maven-releases</id>
        <url>http://localhost:8081/repository/maven-releases/</url>
    </repository>
</distributionManagement>
```

**这段配置已经注释保留**（`tlias-parent/pom.xml` 里）——个人开发用 `mvn install` 到本地仓库就够了，私服适合团队协作，不必常开。

## 今天踩的两个坑

### 1) `mvn deploy` 被过期令牌卡住

```
JwtTest.testParseJwt: ExpiredJwt JWT expired at 2026-12-21T17:22:41Z
```

测试里**硬编码了一个令牌**，过期了测试必然失败，导致整个 deploy 中断。

**改法**：测试里先生成令牌再解析，不依赖外部状态。

> **规律**：测试里不要硬编码令牌、时间戳、绝对路径——这些会随时间/环境失效。

### 2) 改 utils 后 management 行为没变

原因：Maven 依赖的是**本地仓库里的 jar**，不是源码目录。改完必须 `mvn install`。

有了 P150 的聚合，这个坑自然消失。

## 闭卷自测（P127–P152）

**成绩：10 对 / 5 半对 / 4 错 / 1 未答**

四道错题（都是"机制细节"，不是"会不会用"）：

| 题 | 我的答案 | 正确 |
|---|---|---|
| 自动配置为什么生效 | 以为缺形参 | 必须有 `AutoConfiguration.imports` 文件列出类名 |
| `@ConditionalOnMissingBean` 判断依据 | 答"名称" | **按类型** |
| 改 utils 不生效 | 以为没引依赖 | 没重新 `mvn install` |
| Interceptor 后两个方法时机 | 未答 | `postHandle` 控制器后视图前、`afterCompletion` 最后 |

**还有一题作废**：CGLIB vs JDK 代理——查课程目录发现 P133–P140 里没有任何一集讲代理原理，**属于我出题超纲**，不计入成绩。

详细假会清单见 `week14-review.md`。

## week14 周复盘 ✅

提交 `38a6b72`。本周：视频 33 集 / 11.8h（超前 20 集），力扣 5/5 清零。

## 今天发布

- 🚀 **掘金第 11 篇**：《从零写一个 Spring Boot Starter：我踩过的三个坑》

https://juejin.cn/post/7723616282721550387

素材全部来自本周实际做的 starter：

- 两个模块的结构与拆分理由
- 四个文件（starter pom / 自动配置类 / 属性类 / imports 文件）
- 三个坑：`@Component` 扫不到、Bean 名冲突、Spring Boot 4 把 AOP starter 改名
- 验证方法（Bean 存在 + 配置绑定 + 真实上传）

**这篇欠了一周（week14 周中该发），今天补上。**

## 本周收尾

| 项 | 结果 |
|---|---|
| 视频 | P120–P152，33 集 / 11.8h |
| 后端部分 | **P31–P152 全部结束** |
| 力扣 | 5/5 清零 |
| 掘金 | 第 11 篇已发 |
| 复盘 | 已提交 |

## 明天（12.28 周一 · week15 Day01）

- [ ] **P153–P155** Vue 工程化（1h35m）
- [ ] 力扣 1 题（week15 配额 1/5）
- [ ] 当天 commit：第15周Day01笔记

> week15–16 是最后冲刺：P153–P181（Vue 工程化 + ElementPlus + Tlias 案例）→ P182–P199（Linux + Docker）。
> **1.10 完结 JavaWeb，共 200 集。**
