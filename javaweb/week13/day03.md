# 第 13 周 Day 03 - 2026.12.16

> 今天推进 P104–P109（文件上传全章），约 2h10m
> 状态：赶进度，节奏比前两天快。原定今晚的事务回炉挪到周日跟 week13 复盘一起做

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P104 | 26:05 | 文件上传-介绍 |
| P105 | 19:48 | 文件上传-本地存储 |
| P106 | 26:26 | 文件上传-阿里云 OSS-准备工作 |
| P107 | 15:51 | 文件上传-阿里云 OSS-入门程序 |
| P108 | 21:18 | 文件上传-阿里云 OSS-案例集成 |
| P109 | 21:18 | 程序优化（@Value & @ConfigurationProperties） |

## 1) 文件上传的基本模型（P104）

浏览器把文件放进 **multipart/form-data** 格式的请求体里（不是 JSON），Spring 用 `MultipartFile` 接：

```java
@PostMapping("/upload")
public Result upload(String name, Integer age, MultipartFile file) { ... }
```

**三个核心方法**：

| 方法 | 作用 |
|---|---|
| `getOriginalFilename()` | 原始文件名（含扩展名） |
| `getBytes()` | 文件内容（字节数组） |
| `transferTo(File)` | 把文件写到指定位置 |
| `isEmpty()` | 是否空文件（没选文件或选了空文件） |

**参数名必须和前端表单字段名一致**（这里都是 `file`），不一致就接不到，值是 `null`。

## 2) 本地存储（P105）

```java
String originalFilename = file.getOriginalFilename();
String extension = originalFilename.substring(originalFilename.lastIndexOf("."));
String newFilename = UUID.randomUUID() + extension;   // 防重名覆盖
file.transferTo(new File("D:/imgs/" + newFilename));
```

**为什么要 UUID**：两个人都传 `头像.jpg`，后传的把先传的覆盖掉。UUID 保证每个文件一个唯一名字，扩展名单独保留（`.jpg`），否则浏览器认不出类型。

### 今天踩的坑：默认只允许 1MB

Spring Boot 默认配置：

| 配置项 | 默认值 |
|---|---|
| `spring.servlet.multipart.max-file-size` | **1MB** |
| `spring.servlet.multipart.max-request-size` | 10MB |

手机照片随手 2–5MB，直接被拒，而且**在进入 Controller 之前就抛异常**，控制台只有一句：

```
MaxUploadSizeExceededException: Maximum upload size exceeded
```

前端收到的是空白 500，看起来像"莫名其妙失败"。改法：

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 100MB
```

改完**必须重启**，配置类不热更新。

### 另一个坑：不选文件直接空指针

`file` 会是 `null`，`file.getOriginalFilename()` 就 NPE。加一行判断：

```java
if (file == null || file.isEmpty()) {
    return Result.error("请选择要上传的文件");
}
```

## 3) OSS 准备工作（P106）

| 步骤 | 要点 |
|---|---|
| 开通 OSS | 阿里云控制台 |
| 创建 Bucket | **记下名字和地域**，两者都要填进代码 |
| 创建 AccessKey | 拿到 AccessKeyId + AccessKeySecret |
| 加依赖 | OSS SDK + 三个 JAXB 相关依赖 |

**为什么还要 JAXB**：JDK 9 之后移除了 `javax.xml.bind`，老版 OSS SDK 依赖它，不加会报 `NoClassDefFoundError: javax/xml/bind/DatatypeConverter`。

```xml
<dependency>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-sdk-oss</artifactId>
    <version>3.18.4</version>
</dependency>
<!-- JDK 9+ 补 JAXB -->
<dependency>
    <groupId>javax.xml.bind</groupId>
    <artifactId>jaxb-api</artifactId>
    <version>2.3.1</version>
</dependency>
<dependency>
    <groupId>javax.activation</groupId>
    <artifactId>activation</artifactId>
    <version>1.1.1</version>
</dependency>
<dependency>
    <groupId>org.glassfish.jaxb</groupId>
    <artifactId>jaxb-runtime</artifactId>
    <version>2.3.3</version>
</dependency>
```

> 版本选择：阿里云文档写的是 3.18.4，Maven 中央仓库最新是 3.18.5。**以文档为准**，不用追最新的补丁号。

## 4) OSS 入门程序（P107）

四步：建客户端 → 组请求 → 上传 → 关闭。

```java
// V4 签名（新版 SDK 必须显式设置）
ClientBuilderConfiguration cfg = new ClientBuilderConfiguration();
cfg.setSignatureVersion(SignVersion.V4);

OSS ossClient = OSSClientBuilder.create()
        .endpoint("https://oss-cn-beijing.aliyuncs.com")
        .credentialsProvider(CredentialsProviderFactory.newEnvironmentVariableCredentialsProvider())
        .clientConfiguration(cfg)
        .region("cn-beijing")
        .build();

try {
    ossClient.putObject(bucketName, objectName, new ByteArrayInputStream(content));
} finally {
    ossClient.shutdown();   // 必须释放，否则连接泄漏
}
```

**三个参数必须互相对应**：

```
endpoint: oss-cn-beijing.aliyuncs.com
region:   cn-beijing
bucket:   建在"华北2（北京）"的那个
```

任何一个写错，报的都可能是同一句 `NoSuchBucket`。

### 今天最大的坑：Bucket 名少一个连字符

代码写 `java-ai-mh0`，实际是 `java-ai--mh0`（两个连字符）。报错：

```
Error Code: NoSuchBucket
Error Message: The specified bucket does not exist.
```

**排查方法（要记住）**：写个 `listBuckets()` 把账号下真实存在的 Bucket 和地域打出来，一次就能确认「认证是否有效 / 名字是什么 / 在哪个地域」三件事：

```java
for (Bucket b : oss.listBuckets()) {
    System.out.println(b.getName() + " | " + b.getLocation());
}
```

`NoSuchBucket` 这个错有三种完全不同的原因（名字错、地域错、Bucket 真不存在），光看代码永远猜不出来，必须让服务端告诉你真实值。

## 5) 案例集成：封装工具类（P108）

把 OSS 上传逻辑从 Controller 挪到 `utils/AliyunOSSOperator`，Controller 只留一行调用：

```java
@Autowired
private AliyunOSSOperator aliyunOSSOperator;

@PostMapping("/upload")
public Result upload(MultipartFile file) throws Exception {
    String url = aliyunOSSOperator.upload(file.getBytes(), file.getOriginalFilename());
    return Result.success(url);   // 返回图片的完整访问地址
}
```

工具类里做了三件事（除了上传本身）：

1) **按日期分目录**：`yyyy/MM/` → `2026/12/uuid.jpg`，避免单个目录下文件过多
2) **UUID 重命名**：和本地存储同样的防重名思路
3) **拼接访问 URL**：`协议 + bucketName + "." + endpoint域名 + "/" + objectName`

```java
return endpoint.split("//")[0] + "//" + bucketName + "." + endpoint.split("//")[1] + "/" + objectName;
```

例如：

```
https://java-ai--mh0.oss-cn-beijing.aliyuncs.com/2026/12/14aaeb6a-....jpg
```

实测这个地址 `HTTP 200`，能直接访问到图片（Bucket 是公共读）。

## 6) 程序优化：配置外置（P109）

### 方式一：`@Value`

```java
@Value("${aliyun.oss.endpoint}")
private String endpoint;
```

能用，但**每个属性写一个注解**，属性多了很啰嗦，而且只能注入简单类型（List、对象就不好办）。

### 方式二：`@ConfigurationProperties`（现在用的）

```java
@Data
@Component
@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSProperties {
    private String endpoint;
    private String bucketName;
    private String region;
}
```

```yaml
aliyun:
  oss:
    endpoint: https://oss-cn-beijing.aliyuncs.com
    bucket-name: java-ai--mh0
    region: cn-beijing
```

三个好处：

1) **按前缀批量绑定**，字段名自动对应（`bucket-name` 的短横线写法能自动映射到 `bucketName`）
2) 支持复杂类型，不只字符串
3) 代码里只剩 `aliyunOSSProperties.getEndpoint()`，没有魔法字符串

### 那 AccessKey 呢？

**没有放进 yaml**，仍然走环境变量：

```java
CredentialsProviderFactory.newEnvironmentVariableCredentialsProvider()
```

这是对的做法——`application.yaml` 很容易被提交到 Git，AccessKey 等于账号钥匙，泄露后果比配置泄露严重得多。生产环境一般用 RAM 子账号 + 最小权限 + 密钥轮换。

## 今天踩的坑汇总

| 坑 | 现象 | 本质 |
|---|---|---|
| 默认 1MB 限制 | 大图片 500，无任何提示 | 框架默认配置没改 |
| 未选文件 | NPE 500 | 没做空值判断 |
| Bucket 名多/少一个连字符 | `NoSuchBucket` | 字符串没逐字符核对 |
| `/upload` 写成 `/update` | 404 | 单词拼错一个字母 |
| Apifox 响应校验报红 | "`$.data` 应当是 object" | 文档定义过时，非代码错误 |

**共同规律：这类问题的第一反应不该是"改代码再试"，而是"把真实值打出来对照"。** `listBuckets()` 就是典型——它一次性把三个可疑点全排除了。

## 复盘调整为周末

原定今晚 40 分钟的事务回炉，**挪到 12.20（周日）跟 week13 复盘一起做**，要口述的四个问题：

1) 为什么 `save()` 里两张表插入要用事务？
2) `@Transactional` 生效的三个前提？
3) 默认对哪些异常回滚？受检异常怎么办？
4) 日志服务为什么必须 `REQUIRES_NEW`？

## 力扣

今日未做（week13 配额 0/5），周末一起补。

## 明天计划（12.17 周四 · week13 Day04）

- [ ] **P110** 员工管理-删除员工-请求参数接收（16:50）
- [ ] **P111** 员工管理-删除员工-逻辑实现（13:29）
- [ ] **P112** 员工管理-修改员工-查询回显（31:36）
- [ ] **P113** 员工管理-修改员工-修改数据（22:09）
- [ ] **P114** 员工管理-修改员工-程序优化-动态更新（12:40）
- [ ] 当天 commit：第13周Day04笔记

> P110–P114 共 1h37m，是员工管理章节的最后一段，做完就能接 P115 全局异常处理器。
