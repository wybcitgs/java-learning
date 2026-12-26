# 第 14 周 Day 06 - 2026.12.26

> 今天推进 P143–P147，**Spring Boot 原理篇全部结束**，共 1h56m 课程（部分集看了两遍，实际耗时更久）
> 并把「自定义 starter」真正写进了项目，端到端验证通过

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P143 | 04:02 | 起步依赖原理 |
| P144 | 34:27 | 自动配置-两种方案 |
| P145 | 22:30 | 自动配置-源码跟踪 |
| P146 | 18:07 | 自动配置-源码跟踪（@Conditional） |
| P147 | 37:04 | 自动配置-自定义 starter（动手） |

**进度：JavaWeb 147 / 200 集**

---

## 一、起步依赖原理（P143）

### 现象

项目里只写了一个依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

但实际引入了 spring-web、spring-webmvc、tomcat、jackson……**几十个包**。

### 原因：starter 只是一个"依赖集合包"

- **starter 里几乎没有代码**，它的 pom 只做一件事：把一组相关的依赖列出来
- Maven 有**依赖传递**：A 依赖 B，B 依赖 C，引入 A 就自动带上 C
- 所以 `spring-boot-starter-web` = web + mvc + tomcat + json 的集合

### 命名规范

| 类型 | 命名 |
|---|---|
| 官方 starter | `spring-boot-starter-xxx` |
| 第三方 starter | `xxx-spring-boot-starter` |

看名字就知道是谁提供的。例如 `mybatis-spring-boot-starter` = MyBatis 团队提供的。

**一句话**：起步依赖 = 把"做某件事需要的一堆依赖"打包，省去一个个引入。

---

## 二、自动配置：两种方案（P144）

### 要解决的问题

引了 starter 之后，那些 jar 里的 Bean（比如 `DispatcherServlet`、数据源）**是怎么被自动注册进容器的？**

项目里没有写任何 `@Bean`，但它们就是能用——这就是自动配置。

### 方案一：`@Import` 直接导入配置类

```java
@Import(CommonConfig.class)      // 写死导入
@SpringBootApplication
public class App { }
```

```java
@Configuration
public class CommonConfig {
    @Bean
    public DispatcherServlet dispatcherServlet() { ... }
}
```

**问题**：`@Import` 里的配置类**一定会生效**。

假设有 100 个自动配置类，全部 `@Import` 进来 → **不管用不用得上，全部加载**，浪费内存、还可能冲突（比如同时引入两个数据源配置）。

### 方案二：`@Import` + `ImportSelector`（现在用的）

```java
@Import(MyImportSelector.class)   // 导入的是一个"选择器"，不是配置类
public class App { }
```

```java
public class MyImportSelector implements ImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        // 返回"要导入哪些类的全限定名"——可以动态决定
        return new String[]{"com.itheima.config.CommonConfig"};
    }
}
```

**关键区别**：

| | 方案一 | 方案二 |
|---|---|---|
| 导入什么 | 配置类本身 | **类名字符串数组** |
| 何时决定 | 编译期写死 | **运行时动态返回** |
| 能否按需 | ❌ 全部生效 | ✅ 根据条件筛选 |

**Spring Boot 用的是方案二**——`selectImports` 会去读一个配置文件，把里面列的所有自动配置类名读出来，再逐个判断要不要装配。

**方案二的 Spring Boot 实现**：

```
@EnableAutoConfiguration
  └─ @Import(AutoConfigurationImportSelector.class)
       └─ AutoConfigurationImportSelector implements ImportSelector
```

---

## 三、源码跟踪（P145）

### 第一步：`@SpringBootApplication` 是三个注解的组合

```java
@SpringBootConfiguration   // 本质是 @Configuration，标识这是配置类
@EnableAutoConfiguration   // 开启自动配置（核心）
@ComponentScan             // 扫描当前包及子包下的 @Component 等
public @interface SpringBootApplication { }
```

**面试必须能答出这三个**，以及各自作用。

### 第二步：`@EnableAutoConfiguration` 的内容

```java
@AutoConfigurationPackage
@Import(AutoConfigurationImportSelector.class)   // ← 关键
public @interface EnableAutoConfiguration { }
```

### 第三步：`AutoConfigurationImportSelector.selectImports()`

它做的事：

1) 读取 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
2) 拿到里面列出的**所有自动配置类全限定名**（Spring Boot 自带 100 多个）
3) **去重**（用 `LinkedHashSet`）
4) **排除**：`@SpringBootApplication(exclude = ...)` 指定的类会被去掉
5) **过滤**：交给 `@Conditional` 系列判断，不满足条件的不装配
6) 返回最终要导入的类名数组

> ⚠️ **版本差异**：Spring Boot 2.7 之前在 `META-INF/spring.factories` 里配；**3.0 之后改成 `AutoConfiguration.imports`**。
> 网上很多老文章还说 `spring.factories`，看到时要知道是旧版本。

### 第四步：这些自动配置类长什么样

以数据源为例（简化）：

```java
@AutoConfiguration
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource(DataSourceProperties properties) {
        return properties.initializeDataSourceBuilder().build();
    }
}
```

**你会发现它和你今天写的 starter 自动配置类长得一模一样**——这就是为什么要先做自定义 starter。

---

## 四、@Conditional 条件装配（P146）

自动配置类有一百多个，但**不是全都生效**。每次启动时，Spring Boot 会逐个判断条件，不满足就跳过。

### 常用的条件注解

| 注解 | 判断什么 | 典型用途 |
|---|---|---|
| `@ConditionalOnClass` | **类路径上**有没有某个类 | 没引 MyBatis 的 jar，就不加载 MyBatis 自动配置 |
| `@ConditionalOnMissingBean` | **容器里**有没有这个 Bean | 用户自己定义了就用用户的，否则用默认的 |
| `@ConditionalOnBean` | 容器里**有**这个 Bean | 依赖别的 Bean 才能创建 |
| `@ConditionalOnProperty` | 配置文件里的开关 | `spring.datasource.enabled=false` 时关闭 |
| `@ConditionalOnWebApplication` | 是不是 Web 环境 | 非 Web 项目不加载 MVC 相关配置 |

### `@ConditionalOnClass` 的实际意义

```java
@ConditionalOnClass(DispatcherServlet.class)
public class WebMvcAutoConfiguration { ... }
```

如果项目里没有 `spring-webmvc`（比如是个纯命令行程序），这个自动配置自动跳过——**这就是"按需装配"的实现方式**。

### `@ConditionalOnMissingBean` 的实际意义（今天亲身踩到）

```java
@Bean
@ConditionalOnMissingBean
public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties properties) { ... }
```

含义：**容器里已经有 `AliyunOSSOperator` 这个 Bean，就不用我创建的了**。

今天项目里同时存在：

```
项目自己的 com.itheima.utils.AliyunOSSOperator（@Component，Bean 名 aliyunOSSOperator）
starter 里的 @Bean aliyunOSSOperator
```

结果启动失败：

```
BeanDefinitionOverrideException:
Cannot register bean definition ... since there is already
[com.itheima.utils.AliyunOSSOperator] bound.
```

**原因**：`@ConditionalOnMissingBean` 按**类型**判断，两者类型不同（`com.itheima.utils.AliyunOSSOperator` vs `com.aliyun.oss.AliyunOSSOperator`），所以条件成立、都尝试注册；但**Bean 名字相同**（都叫 `aliyunOSSOperator`），后注册的撞车。

**解决**：把项目自己那份删掉，统一用 starter 的——这本来就是 starter 存在的意义。

> 顺手记住：`spring.main.allow-bean-definition-overriding=true` 可以让后者覆盖前者，但**默认关闭是有道理的**——覆盖错误应该被发现，不是被掩盖。

---

## 五、自定义 starter（P147，今天动手）

### 为什么要拆成两个模块

```
aliyun-oss-spring-boot-starter            ← 只做依赖聚合，几乎没有代码
        └─ 依赖 aliyun-oss-spring-boot-autoconfigure
                └─ 自动配置类 + Properties + imports 文件
```

**为什么不合成一个？** 这是**规范**：

| 模块 | 职责 |
|---|---|
| `starter` | 依赖聚合，用户只引这一个 |
| `autoconfigure` | 真正的自动配置代码 |

好处：别人想只复用自动配置、自己控制依赖版本时，可以直接引 `autoconfigure`。

### 完整的三件套

**① starter 的 pom：只依赖 autoconfigure**

```xml
<dependency>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-oss-spring-boot-autoconfigure</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

**② autoconfigure：自动配置类**

```java
@AutoConfiguration
@EnableConfigurationProperties(AliyunOSSProperties.class)
public class AliyunOssAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties properties) {
        return new AliyunOSSOperator(properties);
    }
}
```

**③ autoconfigure：`AutoConfiguration.imports` 文件**

路径（**固定，不能改**）：

```
src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

内容一行一个类名：

```
com.aliyun.oss.AliyunOssAutoConfiguration
```

**没有这个文件，自动配置类就不会被加载**——它就是 P145 源码里 `selectImports()` 读的那个文件。

### 两个关键改动（今天踩到的）

**1) `AliyunOSSOperator` 必须去掉 `@Component`**

```java
// ❌ 跨包扫描不到
@Component
public class AliyunOSSOperator { }
```

使用方（tlias）扫描的是 `com.itheima` 包，**扫不到 `com.aliyun.oss`**。所以只能由自动配置类用 `@Bean` 注册，工具类改成构造器注入：

```java
public AliyunOSSOperator(AliyunOSSProperties aliyunOSSProperties) {
    this.aliyunOSSProperties = aliyunOSSProperties;
}
```

**2) `AliyunOSSProperties` 也要去掉 `@Component`**

改由 `@EnableConfigurationProperties(AliyunOSSProperties.class)` 注册，配置才会从**使用方**的 yml 绑定进来。留着 `@Component` 同样扫不到。

### 端到端验证

**Bean 是否存在**（`OssStarterTest`）：

```
AliyunOSSOperator Bean: {aliyunOSSOperator=com.aliyun.oss.AliyunOSSOperator@...}
AliyunOSSProperties Bean: {aliyun.oss-com.aliyun.oss.AliyunOSSProperties{
    endpoint='https://oss-cn-beijing.aliyuncs.com',
    bucketName='java-ai--mh0',
    region='cn-beijing'}}
```

包名是 `com.aliyun.oss`（starter 里的），配置从 yml 正确绑定。

**功能是否正常**（真实上传）：

```
POST /upload → HTTP 200，1.56 秒
{"code":1,"data":"https://java-ai--mh0.oss-cn-beijing.aliyuncs.com/2026/12/fe0b8e1c-....jpg"}
```

**说明自动配置出来的 Bean 完全可用**。

---

## 六、把整条链路串起来

```
① 用户引入 starter
       ↓
② starter 的 pom 依赖 autoconfigure（Maven 传递）
       ↓
③ 启动时 @SpringBootApplication
       ├─ @SpringBootConfiguration
       ├─ @ComponentScan          → 扫用户自己的包
       └─ @EnableAutoConfiguration
              ↓
④         @Import(AutoConfigurationImportSelector)
              ↓
⑤         selectImports() 读 META-INF/spring/...AutoConfiguration.imports
              ↓
⑥         得到一大堆自动配置类名（官方 100+ 个 + 你自己的）
              ↓
⑦         逐个过 @Conditional 筛选
              ├─ @ConditionalOnClass        类路径有才装
              ├─ @ConditionalOnMissingBean  用户没自定义才装
              └─ @ConditionalOnProperty     配置开关打开才装
              ↓
⑧         通过筛选的类被注册，里面的 @Bean 进入容器
              ↓
⑨         用户 @Autowired 直接拿到 Bean，无需任何配置
```

**这条链就是 Spring Boot "开箱即用"的全部秘密。**

---

## 七、面试三问（必须能脱口而出）

### 1) `@SpringBootApplication` 是哪三个注解？

```
@SpringBootConfiguration  标识配置类
@EnableAutoConfiguration  开启自动配置
@ComponentScan            扫描组件
```

### 2) 自动配置类从哪个文件读出来？

```
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

（**Spring Boot 3 之前**是 `META-INF/spring.factories`，别答错版本）

### 3) `@ConditionalOnMissingBean` 解决什么问题？

**允许用户覆盖默认配置**：自动配置类先判断容器里有没有同类型的 Bean，有就不创建，让用户的定义生效。

---

## 八、今天的理解卡点（看了两遍的部分）

| 卡点 | 想通后的关键 |
|---|---|
| 方案一和方案二的区别 | 方案一 `@Import(配置类)` 全部生效；方案二 `@Import(选择器)` 返回**类名字符串数组**，运行时才决定 |
| `ImportSelector` 返回的是字符串 | 不是对象、不是类，是**全限定名字符串**——因为要用反射动态加载 |
| `imports` 文件为什么必须有 | 它替代了旧的 `spring.factories`，是自动配置的"清单"，没有它没人知道有这些类 |
| 为什么工具类不能加 `@Component` | 组件扫描只扫**使用方的包**，第三方包扫不到，必须靠 `@Bean` 注册 |
| Bean 名冲突 | `@ConditionalOnMissingBean` 按类型判断，类型不同都会注册；但**名字相同会撞车** |

---

## 力扣

**189. 轮转数组** ✅

三次反转法：

```java
k = k % n;                        // 关键，k > n 时不处理会越界
reverse(nums, 0, n - 1);          // 整体反转：两段位置互换，但内部倒序
reverse(nums, 0, k - 1);          // 前 k 个反转回来
reverse(nums, k, n - 1);          // 后 n-k 个反转回来
```

**理解要点**：整体反转 = **两段互换位置 + 每段内部倒序**。位置是我们想要的，倒序是副作用，再分别反转各段就把副作用抵消掉。

**这个技巧的来源**：解决"两段互换位置"的通用套路（整体反转 → 分段反转），同样用于 151 反转字符串中的单词。

**`k = k % n` 必须写**：`k = 10, n = 7` 时，不取模会让 `reverse(nums, 0, 9)` 数组越界。

**151. 反转字符串中的单词** ✅

```java
String[] words = s.trim().split("\\s+");
StringBuilder sb = new StringBuilder();
for (int i = words.length - 1; i >= 0; i--) {
    sb.append(words[i]);
    if (i > 0) sb.append(" ");     // 最后一个单词后面不加空格
}
return sb.toString();
```

**三个空格坑**：

| 写法 | 问题 |
|---|---|
| `split(" ")` | 多个连续空格会产生空串 `""` |
| 忘记 `trim()` | 开头空格也会产生空串 |
| 无条件 `append(" ")` | 末尾多一个空格，判题报格式错误 |

`split("\\s+")` 把"连续空白"当成一个分隔符，天然避开空串。

week14 配额 **5/5 清零**（202 快乐数、70 爬楼梯、118 杨辉三角、189 轮转数组、151 反转字符串中的单词）。

## 明天计划（12.27 周日 · 复盘日）

- [ ] **本周闭卷自测**（P127–P147）
- [ ] **week14 周复盘**
- [ ] 力扣 2 题（补到 5/5）
- [ ] 掘金本周文章
- [ ] 当天 commit：week14 复盘

> 自测重点：`@SpringBootApplication` 三个组成注解、自动配置从哪个文件读、`@ConditionalOnMissingBean` 的作用、Filter 与 Interceptor 的区别、AOP 五种通知的执行时机。
