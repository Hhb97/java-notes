---
level: 进阶
tags: [Spring Boot 4, Spring Framework 7, 升级, 模块化, Jackson 3, 破坏性变更]
summary: Spring Boot 4.0 / Framework 7.0 的基线与升级路线：模块化与 starter 重命名、Jackson 3、被移除的功能、测试与默认行为变化，以及 Framework 7 的新特性
---

# Spring Boot 4 与 Framework 7：升级路线与破坏性变更

> [!ABSTRACT] 核心要点
> - Spring Framework 7.0 于 2025-11-13 GA，Spring Boot 4.0.0 于 2025-11-20 GA（均见官方博客）。Boot 4 **仍支持 Java 17**，推荐用最新 LTS（Java 25）；Jakarta EE 11、Servlet 6.1 成为基线，所以 **Undertow 被移除**。
> - 最大的结构性变化是**模块化**：不再是几个大 jar，而是按技术拆成 `spring-boot-<技术>` 模块，每个技术配一个 `spring-boot-starter-<技术>` 和一个 `-test` 测试 starter。**只有第三方依赖、没有对应 starter** 的写法（如 Flyway、Liquibase）需要补 starter。
> - **Jackson 3 成为首选 JSON 库**：包名从 `com.fasterxml.jackson` 变为 `tools.jackson`（`jackson-annotations` 例外），自动配置的是 `JsonMapper`，只定义 `ObjectMapper` Bean 不再能替换它。
> - 升级路径：先升到最新 3.5.x 并清理弃用 → 用 `spring-boot-properties-migrator` 与 **classic starter** 过渡 → 升 4.0 → 逐步换成细粒度 starter。
> - 测试侧：`@MockBean`/`@SpyBean` 删除（改用 `@MockitoBean`/`@MockitoSpyBean`）；`@SpringBootTest` 不再自带 MockMvc 与 `TestRestTemplate`，需显式 `@AutoConfigure…`。

本页内容依据 Spring 官方发布博客、Boot 4.0 迁移指南与 Framework 7.0 发行说明整理（链接见文末），版本号与行为以官方文档为准；小版本才引入的行为会标注“7.0.x 起”。

## 基线与版本矩阵

| 项 | Boot 3.x / Framework 6.x | Boot 4.0 / Framework 7.0 |
| --- | --- | --- |
| Java | 17+ | **仍是 17+**，一等公民支持 Java 25（Boot）；推荐最新 LTS |
| Jakarta EE | 9+/10 | **11**（Servlet 6.1、JPA 3.2、Bean Validation 3.1） |
| 内嵌容器 | Tomcat 10.1 / Jetty 12.0 / Undertow | Tomcat 11.0、Jetty 12.1；**Undertow 移除**（暂不兼容 Servlet 6.1） |
| ORM | Hibernate 6.x | Hibernate ORM 7.1 / 7.2 |
| Kotlin | — | 2.2+ |
| GraalVM | — | native-image 需 25+（“exact reachability metadata” 格式） |
| 其他 | — | Netty 4.2、JUnit 6、Jackson 3、JSpecify 空安全 |

> [!NOTE] 为什么 Java 基线没升到 25
> 两个项目都保持 Java 17 兼容，同时把 Java 25 作为推荐与一等支持目标。所以“升 Boot 4”和“升 JDK”是两件可以拆开做的事；但 Jakarta EE 11 / Servlet 6.1 基线决定了**容器必须同步升级**（Tomcat 11+、Jetty 12.1+）。

## 升级路线

<figure class="fig">
<svg viewBox="0 0 760 236" class="dg" role="img" aria-label="Boot 4 升级的九个步骤：先升级到最新 3.5.x，清理弃用，核对第三方依赖，加入 migrator 与 classic starter，升级到 4.0，修复编译与测试，换成细粒度 starter，回归验证，最后移除过渡依赖">
<rect class="b1" x="20" y="20" width="128" height="64" rx="8"/>
<text class="tb" x="84" y="42" text-anchor="middle" dominant-baseline="middle">① 先升到 3.5.x</text>
<text class="ts" x="84" y="64" text-anchor="middle">最新补丁版本</text>
<rect class="b1" x="168" y="20" width="128" height="64" rx="8"/>
<text class="tb" x="232" y="42" text-anchor="middle" dominant-baseline="middle">② 清理弃用项</text>
<text class="ts" x="232" y="64" text-anchor="middle">3.x 弃用的已删除</text>
<rect class="b3" x="316" y="20" width="128" height="64" rx="8"/>
<text class="tb" x="380" y="42" text-anchor="middle" dominant-baseline="middle">③ 核对依赖</text>
<text class="ts" x="380" y="64" text-anchor="middle">Spring Cloud 等</text>
<rect class="b3" x="464" y="20" width="128" height="64" rx="8"/>
<text class="tb" x="528" y="42" text-anchor="middle" dominant-baseline="middle">④ 加过渡件</text>
<text class="ts" x="528" y="64" text-anchor="middle">migrator + classic</text>
<rect class="b5" x="612" y="20" width="128" height="64" rx="8"/>
<text class="tb" x="676" y="42" text-anchor="middle" dominant-baseline="middle">⑤ 升到 Boot 4</text>
<text class="ts" x="676" y="64" text-anchor="middle">最新 4.0.x 版本</text>
<line class="l" x1="148" y1="52" x2="168" y2="52" marker-end="url(#arr)"/>
<line class="l" x1="296" y1="52" x2="316" y2="52" marker-end="url(#arr)"/>
<line class="l" x1="444" y1="52" x2="464" y2="52" marker-end="url(#arr)"/>
<line class="l" x1="592" y1="52" x2="612" y2="52" marker-end="url(#arr)"/>
<line class="ld" x1="676" y1="84" x2="676" y2="106"/>
<line class="ld" x1="676" y1="106" x2="84" y2="106"/>
<line class="l" x1="84" y1="106" x2="84" y2="128" marker-end="url(#arr)"/>
<rect class="b2" x="20" y="128" width="128" height="64" rx="8"/>
<text class="tb" x="84" y="150" text-anchor="middle" dominant-baseline="middle">⑥ 修编译与测试</text>
<text class="ts" x="84" y="172" text-anchor="middle">import、测试注解</text>
<rect class="b2" x="168" y="128" width="128" height="64" rx="8"/>
<text class="tb" x="232" y="150" text-anchor="middle" dominant-baseline="middle">⑦ 细粒度 starter</text>
<text class="ts" x="232" y="172" text-anchor="middle">换掉 classic</text>
<rect class="b4" x="316" y="128" width="128" height="64" rx="8"/>
<text class="tb" x="380" y="150" text-anchor="middle" dominant-baseline="middle">⑧ 回归验证</text>
<text class="ts" x="380" y="172" text-anchor="middle">探针、序列化、日志</text>
<rect class="b1" x="464" y="128" width="128" height="64" rx="8"/>
<text class="tb" x="528" y="150" text-anchor="middle" dominant-baseline="middle">⑨ 移除过渡件</text>
<text class="ts" x="528" y="172" text-anchor="middle">去掉 migrator 等</text>
<line class="l" x1="148" y1="160" x2="168" y2="160" marker-end="url(#arr)"/>
<line class="l" x1="296" y1="160" x2="316" y2="160" marker-end="url(#arr)"/>
<line class="l" x1="444" y1="160" x2="464" y2="160" marker-end="url(#arr)"/>
<text class="ts" x="380" y="220" text-anchor="middle">可分两步：先用 classic starter 跑通，再逐步换成细粒度 starter</text>
</svg>
<figcaption>图 1：Boot 4 升级路线——先在 3.5.x 上把弃用清干净，再借过渡件分两步迁移</figcaption>
</figure>

官方迁移指南的要点：

1. **先升到最新 3.5.x**，并检查对弃用方法的调用——Boot 3.x 中已弃用的类、方法与属性在 4.0 **已被删除**。
2. **核对依赖**：对比 3.5.x 与 4.0.x 的依赖管理清单；不受 Boot 管理的依赖（例如 Spring Cloud）自己写版本，需要先确认与 Boot 4 兼容的版本。
3. **配置属性迁移**：属性有改名或删除，加入 `spring-boot-properties-migrator`，它会在启动时打印诊断，并在运行期临时映射旧属性。**迁移完成后务必移除**。
4. **两步迁移**：`spring-boot-starter-classic` / `spring-boot-starter-test-classic` 提供“所有模块都在 classpath 上、但不带传递依赖”的状态，接近 Boot 3 的体验，先用它修 import、跑通应用；之后删掉 classic，再根据报错的 import 补上对应的细粒度 starter。

```xml
<!-- 升级期间的过渡依赖，迁移完成后删除 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-properties-migrator</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-classic</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test-classic</artifactId>
    <scope>test</scope>
</dependency>
```

## 模块化与 starter

<figure class="fig">
<svg viewBox="0 0 760 240" class="dg" role="img" aria-label="Boot 3 的自动配置集中在少数几个大 jar，Boot 4 按技术拆成小模块，每个技术有 starter、测试 starter、模块与测试模块">
<rect class="bg" x="20" y="20" width="240" height="200" rx="12"/>
<text class="th" x="36" y="44">Boot 3.x：少数几个大 jar</text>
<rect class="b4" x="40" y="60" width="200" height="70" rx="8"/>
<text class="tb" x="140" y="80" text-anchor="middle" dominant-baseline="middle">自动配置集中在大 jar</text>
<text class="ts" x="140" y="100" text-anchor="middle">spring-boot-autoconfigure</text>
<text class="ts" x="140" y="118" text-anchor="middle">含各种技术的自动配置类</text>
<text class="ts" x="36" y="164">加入某个库的依赖，</text>
<text class="ts" x="36" y="184">条件注解决定自动配置是否生效</text>
<line class="la" x1="260" y1="120" x2="290" y2="120" marker-end="url(#arr-a)"/>
<rect class="bg" x="290" y="20" width="450" height="200" rx="12"/>
<text class="th" x="306" y="44">Boot 4.0：按技术拆成小模块</text>
<rect class="b3" x="306" y="60" width="200" height="50" rx="8"/>
<text class="tb" x="406" y="76" text-anchor="middle" dominant-baseline="middle">starter（依赖入口）</text>
<text class="ts" x="406" y="96" text-anchor="middle">spring-boot-starter-&lt;技术&gt;</text>
<rect class="b2" x="524" y="60" width="200" height="50" rx="8"/>
<text class="tb" x="624" y="76" text-anchor="middle" dominant-baseline="middle">测试 starter</text>
<text class="ts" x="624" y="96" text-anchor="middle">spring-boot-starter-&lt;技术&gt;-test</text>
<line class="l" x1="406" y1="110" x2="406" y2="130" marker-end="url(#arr)"/>
<line class="l" x1="624" y1="110" x2="624" y2="130" marker-end="url(#arr)"/>
<rect class="b5" x="306" y="130" width="200" height="50" rx="8"/>
<text class="tb" x="406" y="146" text-anchor="middle" dominant-baseline="middle">模块（按技术拆分）</text>
<text class="ts" x="406" y="166" text-anchor="middle">spring-boot-&lt;技术&gt;</text>
<rect class="b1" x="524" y="130" width="200" height="50" rx="8"/>
<text class="tb" x="624" y="146" text-anchor="middle" dominant-baseline="middle">测试模块</text>
<text class="ts" x="624" y="166" text-anchor="middle">spring-boot-&lt;技术&gt;-test</text>
<text class="ts" x="306" y="204" text-anchor="start">根包：org.springframework.boot.&lt;技术&gt;（测试模块再加 .test）</text>
</svg>
<figcaption>图 2：模块化前后——命名有规律，starter、模块、根包都能按“技术名”推出来</figcaption>
</figure>

命名约定让“该加哪个依赖”变得可推断：GraphQL 对应 `spring-boot-graphql` 模块、`spring-boot-starter-graphql` starter、`org.springframework.boot.graphql` 根包。几个最常踩到的变化：

| 以前 | 现在 | 备注 |
| --- | --- | --- |
| `spring-boot-starter-web` | `spring-boot-starter-webmvc` | 旧名仍在但已弃用，将来移除 |
| `spring-boot-starter-aop` | `spring-boot-starter-aspectj` | 先确认是否真的用了 AspectJ 注解，没用就不必加 |
| `spring-boot-starter-oauth2-client` 等 | `spring-boot-starter-security-oauth2-client` 等 | 授权服务器、资源服务器同理 |
| `spring-boot-starter-web-services` | `spring-boot-starter-webservices` | |
| 只引 `flyway-core` / `liquibase-core` | `spring-boot-starter-flyway` / `-liquibase` | **只有第三方依赖、没有 starter 时，对应的自动配置不再保证生效** |
| `RestClient` / `RestTemplate` / `WebClient` | `spring-boot-starter-restclient` / `-webclient` | 测试侧另有 `-test` 配套 |
| `spring-boot-starter-test` | 各技术的 `-test` starter | 测试 starter 会传递带上 `spring-boot-starter-test`，不必重复声明 |

> [!WARNING] 不要用一个 artifact 同时兼容 Boot 3 和 Boot 4
> 模块化改动了包与自动配置的组织方式。自研 starter 的团队，官方明确不建议在同一个构件里同时支持两代 Boot；更稳妥的做法是按 Boot 大版本分别发版。

## 被移除与不再支持的功能

| 范围 | 变化 | 迁移方向 |
| --- | --- | --- |
| Undertow | Boot 与 Framework 都移除（Servlet 6.1 暂不兼容） | 换 Tomcat 或 Jetty |
| 可执行 jar 启动脚本 | “fully executable jar”的内嵌脚本被删除 | 用 `java -jar` 启动，或改用容器 / 服务管理器 |
| 经典 uber-jar loader | 删除，需去掉 `loaderImplementation=CLASSIC` 配置 | 使用默认 loader |
| Spring Session Hazelcast / MongoDB | 由各自团队维护，Boot 不再直接支持 | 改用对方的集成 |
| Pulsar Reactive | Boot 不再管理其客户端与自动配置 | 用命令式 Pulsar |
| Spock 集成 | 删除（Spock 暂不支持 Groovy 5） | 改用 JUnit |
| `javax.annotation` / `javax.inject` | Framework 7 不再识别 `@Resource`、`@PostConstruct`、`@Inject` 的 `javax` 版本 | 全部换 `jakarta.*` |
| `spring-jcl` | 删除，改为 Apache Commons Logging 1.3.0 | 对多数应用透明 |
| 路径匹配的后缀、尾斜杠选项 | `suffixPatternMatch`、`trailingSlashMatch`、`favorPathExtension` 等彻底删除 | 显式声明需要的路径 |
| 其他 API | `ListenableFuture`、OkHttp3 支持、主题（Theme）支持等 | 用 `CompletableFuture` 等替代 |
| Spring Retry / REST Assured 的依赖管理 | Boot 不再管理版本 | 自己写版本；重试迁移到 Framework 7 内置能力 |

## Jackson 3

Boot 4 以 Jackson 3 为首选。对应用代码影响最大的几点：

| 项 | 变化 |
| --- | --- |
| 包与坐标 | `com.fasterxml.jackson` → `tools.jackson`；**`jackson-annotations` 保持旧坐标与包名**（`@JsonView`、`@JsonTypeInfo` 等无需改） |
| 自动配置的 Bean | 按格式拆分：JSON 是 `JsonMapper`，XML 是 `XmlMapper`；**要替换它，定义 `JsonMapper`/`XmlMapper`，只定义 `ObjectMapper` 已不够** |
| 类改名 | `@JsonComponent` → `@JacksonComponent`、`@JsonMixin` → `@JacksonMixin`；`Jackson2ObjectMapperBuilderCustomizer` → `JsonMapperBuilderCustomizer` |
| 属性 | `spring.jackson.read.*` / `write.*` 迁到 `spring.jackson.json.read.*` / `json.write.*` |
| 模块注册 | **classpath 上的所有 Jackson 模块都会自动注册**（3.x 只注册“知名”模块）；可用 `spring.jackson.find-and-add-modules=false` 关掉 |
| 兼容开关 | `spring.jackson.use-jackson2-defaults=true` 让默认值尽量对齐 Boot 3 |
| 过渡模块 | `spring-boot-jackson2`（已弃用，将来移除），属性前缀为 `spring.jackson2` |

Framework 侧的计划（发行说明）：7.0 默认支持 Jackson 3 并回退到 2.x，2.x 支持已标记弃用；**计划在 7.1 关闭对 Jackson 2 的自动探测，7.2 彻底移除**。Jersey 4.0 暂不支持 Jackson 3，用 Jersey 时需要 `spring-boot-jackson2`。

```java
@Configuration(proxyBeanMethods = false)
class JsonConfig {

    // Boot 4：要覆盖自动配置的 JSON 映射器，需要定义 JsonMapper（包名 tools.jackson.*）
    @Bean
    JsonMapper jsonMapper() {
        return JsonMapper.builder().findAndAddModules().build();
    }
}
```

## 测试侧的破坏性变化

| 以前 | 现在 |
| --- | --- |
| `@MockBean` / `@SpyBean` | **已删除**，用 `@MockitoBean` / `@MockitoSpyBean`（来自 Framework） |
| `@SpringBootTest` 自带 MockMvc | 需要在测试类上加 `@AutoConfigureMockMvc` |
| `@SpringBootTest` 自带 `TestRestTemplate` / `WebClient` | 加 `@AutoConfigureTestRestTemplate`，并依赖 `spring-boot-resttestclient`、`spring-boot-restclient`；包名变为 `org.springframework.boot.resttestclient` |
| 对 `WebTestClient` 的非响应式替代 | Framework 7 新增 **`RestTestClient`**，可绑定真实服务器、MVC Controller 或应用上下文（Boot 提供 `@AutoConfigureRestTestClient`） |
| `MockitoTestExecutionListener` | 已删除；`@Mock`/`@Captor` 字段不生效时改用 Mockito 自带的 `MockitoExtension` |

```java
@SpringBootTest
@AutoConfigureMockMvc               // Boot 4：@SpringBootTest 不再自动提供 MockMvc
class OrderApiTests {

    @Autowired MockMvc mvc;

    @MockitoBean OrderService orderService;   // 取代已删除的 @MockBean

    @Test
    void returnsOk() throws Exception {
        mvc.perform(get("/orders/1")).andExpect(status().isOk());
    }
}
```

> [!NOTE] `@MockitoBean` 的一个限制
> `@MockitoBean` 可以放在测试类的字段上，**不能放在 `@Configuration` 类里**。原来靠 `@TestConfiguration` 里一堆 `@MockBean` 声明“共享 Mock”的写法，要改成在测试类上用 `@MockitoBean(types = …)`，或者封装成自定义组合注解。

## 默认行为变化

这些变化不会让编译失败，但会让线上行为悄悄不同：

| 变化 | 影响与处理 |
| --- | --- |
| Liveness / Readiness 探针**默认启用** | health 端点会多出 liveness、readiness 分组；不需要则 `management.endpoint.health.probes.enabled=false` |
| Spring Batch 默认走**内存模式** | `spring-boot-starter-batch` 不再把元数据写入已有数据库；要恢复以前的行为，换成 `spring-boot-starter-batch-jdbc` |
| Logback 默认字符集 | 日志文件默认 UTF-8；控制台用 `Console#charset()`，取不到再用 UTF-8 |
| DevTools Live Reload 默认关闭 | 需要则 `spring.devtools.livereload.enabled=true` |
| Maven 可选依赖 | 不再打进 uber jar；需要则 `<includeOptional>true</includeOptional>` |
| MongoDB | 连接属性从 `spring.data.mongodb.*` 迁到 `spring.mongodb.*`；**UUID、BigDecimal 的表示方式不再有默认值，必须显式配置** |
| Spring Session | `spring.session.redis.*` → `spring.session.data.redis.*`，MongoDB 同理 |
| Kafka 重试 | `spring.kafka.retry.topic.backoff.random` 删除，改用 `…backoff.jitter`；重试能力从 Spring Retry 迁到 Framework |
| `HttpMessageConverters` | Boot 侧类型弃用；以 Bean 方式贡献 `HttpMessageConverter` 不再支持，改用 `ClientHttpMessageConvertersCustomizer` / `ServerHttpMessageConvertersCustomizer` |
| `server.forward-headers-strategy` | 部署为 WAR 到外部容器时不再生效，需要自己注册 `ForwardedHeaderFilter` |
| 外部 Tomcat 部署 WAR | `spring-boot-starter-tomcat` 要换成 `spring-boot-starter-tomcat-runtime` |
| SpEL 运算上限 | Framework 7.0.8 起单次表达式求值默认最多 10,000 次运算，超出抛异常；可用 `spring.expression.maxOperations` 调整 |
| `SimpleEvaluationContext` | 7.0.9 起默认不再支持表达式编译，确需要时调用 `withCompilationSupported()` |
| CORS 预检 | CORS 配置为空时，预检请求不再被直接拒绝 |

## Framework 7 的主要新特性

- **JSpecify 空安全**：Framework 代码库已全面用 JSpecify 标注，泛型、数组与可变参数元素也能表达可空性，Spring 自家的空安全注解（JSR 305 语义）被弃用。启用了 NullAway 之类检查器的项目，升级后可能出现新的编译错误；Kotlin 项目也可能因类型可空性变化需要改代码。
- **内置韧性（Resilience）**：把 Spring Retry 精简后并入 `spring-core`（`RetryTemplate`、`RetryPolicy`），并提供 `@Retryable`、`@ConcurrencyLimit`，通过 `@EnableResilientMethods` 一次开启。`@Retryable` 对返回响应式类型的方法会自动套用 Reactor 的重试。
- **API 版本控制**：Spring MVC 与 WebFlux 原生支持按请求的 API 版本路由，可配置版本的解析、校验与弃用提示；`RestClient`、`WebClient`、HTTP 接口客户端、`MockMvc`、`WebTestClient` 都能设置版本。
- **HTTP 接口客户端配置**：用 `@ImportHttpServices` 按分组声明接口，框架生成代理 Bean 并支持按组定制客户端。
- **编程式 Bean 注册**：`BeanRegistrar` 契约，用于一个配置里需要按逻辑批量注册 Bean 的场景，避免在单个 `@Bean` 方法里“偷偷注册多个 Bean”。
- **`RestTemplate` 的去向**：7.0 起在参考文档中标记弃用，计划在 7.1 正式加 `@Deprecated`；新代码用 `RestClient`。
- **其他**：`JmsClient`、`JdbcClient` 增强；SpEL 对 `Optional` 的空安全与 Elvis 支持；`@Proxyable` 为单个 Bean 指定代理方式；Java 24+ 用 Class-File API 读取类元数据；测试上下文缓存中不用的上下文可暂停；协程的上下文传播。

```java
@Configuration(proxyBeanMethods = false)
@ImportHttpServices(group = "weather", types = {FreeWeather.class, CommercialWeather.class})
@ImportHttpServices(group = "user", types = {UserServiceInternal.class, UserServiceOfficial.class})
class HttpServicesConfiguration extends AbstractHttpServiceRegistrar {

    @Bean
    RestClientHttpServiceGroupConfigurer groupConfigurer() {
        return groups -> groups.filterByName("weather", "user")
                .forEachClient((group, builder) -> builder.defaultHeader("User-Agent", "My-Application"));
    }
}
```

> [!TIP] 韧性注解的属性请看官方文档
> `@Retryable`、`@ConcurrencyLimit` 的具体属性（重试次数、退避、并发上限等）以 Framework 7 参考文档的 resilience 章节为准；本页不抄属性名，避免与后续小版本不一致。

## 生产实践与踩坑

- **Batch 元数据“消失”**：升级后 `spring-boot-starter-batch` 默认不再把作业元数据写入原数据库，**原先依赖“按元数据重启失败作业”的场景会受影响**。需要持久化就换成 `spring-boot-starter-batch-jdbc`，升级前先确认哪些作业依赖重启能力。
- **功能悄悄失效**：只有第三方依赖（如 `flyway-core`）而没有对应 starter 时，自动配置可能不再生效。排查办法：先用 classic starter 跑通，再对着 import 与功能逐个补细粒度 starter，并在测试环境验证迁移脚本确实执行了。
- **JSON 行为变化**：除了包名，还有“自动注册所有 Jackson 模块”这种默认行为变化。对外接口的序列化格式（日期、枚举、空值）升级前后要做契约对比，必要时先用 `use-jackson2-defaults` 对齐，再逐项收敛。
- **探针与端点暴露**：探针默认开启后，health 响应结构会变化；依赖 health 详情做监控解析的脚本、K8s 探针路径与网关放行规则要一起检查。
- **第三方库的版本地图**：Spring Cloud、MyBatis Starter、各类 SDK 不由 Boot 管理，必须自己确认与 Boot 4 / Framework 7 的兼容版本，见 [微服务体系的演进：Boot 3、虚拟线程与云原生下的取舍](#/spring/cloud-evolution)。
- **外部容器与 Servlet 基线**：WAR 部署到老版本 Tomcat/Jetty 会直接不兼容，容器要升到 Tomcat 11+ / Jetty 12.1+；官方不建议把 Boot 4 部署到非 Servlet 6.1 兼容的容器。
- **复杂 SpEL**：从 7.0.8 起有 10,000 次运算的默认上限，规则引擎、动态表达式类功能要回归；上限只在确有必要时调大。
- **建议节奏**：先在 3.5.x 上清弃用并上线 → 单独一个迭代做 Boot 4 升级，不与 JDK 升级、业务需求混在一起 → 灰度发布并保留回滚版本，见 [发布策略：灰度、蓝绿、特性开关与数据库变更](#/infra/release)。

## 相关阅读

- [Spring Boot 自动配置与启动](#/spring/boot)：自动配置、`AutoConfiguration.imports` 与 Boot 3.x 的变化
- [微服务体系的演进：Boot 3、虚拟线程与云原生下的取舍](#/spring/cloud-evolution)：升级路线与依赖兼容
- [Spring MVC 请求链路](#/spring/mvc)：Servlet 基线与路径匹配
- 官方资料：[Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)、[Spring Framework 7.0 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)、[Spring Boot 4.0.0 发布博客](https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now/)、[Spring Framework 7.0 GA 博客](https://spring.io/blog/2025/11/13/spring-framework-7-0-general-availability/)

## 面试追问

> [!QUESTION] Spring Boot 4 相比 3.x 最大的结构性变化是什么？对依赖管理有什么影响？
> 是模块化。Boot 3 的自动配置集中在少数几个大 jar 里，Boot 4 按技术拆成 `spring-boot-<技术>` 模块，并为每个技术提供 `spring-boot-starter-<技术>` 与对应的 `-test` starter，根包也统一为 `org.springframework.boot.<技术>`。影响是：以前“引个第三方依赖就自动配置”的写法（如 Flyway、Liquibase）需要补对应 starter；不用 starter 的项目要改成直接依赖模块。官方为此提供了 classic starter 作为过渡。

> [!QUESTION] 把一个中型 Boot 3 项目升级到 Boot 4，你会怎么安排？
> 先升到最新 3.5.x 并清理所有弃用调用（弃用项在 4.0 已删除）；核对不受 Boot 管理的依赖（Spring Cloud 等）的兼容版本；加入 properties-migrator 与 classic starter 作为过渡，升到 4.0 后先修编译错误（包名、Jackson、测试注解）；跑通后再逐步换成细粒度 starter，并移除 migrator 与 classic。升级期间要重点做行为回归：探针默认开启、Batch 元数据默认不入库、Jackson 自动注册全部模块、日志字符集等。

> [!QUESTION] 升级后 `@SpringBootTest` 里的 `@MockBean` 和 `MockMvc` 都不能用了，为什么？怎么改？
> `@MockBean`/`@SpyBean` 在 Boot 4 删除，换成 Framework 提供的 `@MockitoBean`/`@MockitoSpyBean`，注意它们只能用在测试类字段上，不能放进 `@Configuration` 类，共享 Mock 要用类上的 `@MockitoBean(types=…)` 或自定义组合注解。`@SpringBootTest` 也不再自动提供 MockMvc、`TestRestTemplate`，需要显式加 `@AutoConfigureMockMvc`、`@AutoConfigureTestRestTemplate`（或新的 `RestTestClient` 方案）。

> [!QUESTION] Jackson 3 迁移要注意哪些点？
> 包名由 `com.fasterxml.jackson` 变 `tools.jackson`，但 `jackson-annotations` 保持不变；自动配置的是 `JsonMapper`/`XmlMapper`，只定义 `ObjectMapper` Bean 不能覆盖它；`@JsonComponent` 等改名为 `@JacksonComponent`；classpath 上所有 Jackson 模块都会自动注册，可能改变序列化结果。过渡手段是 `spring.jackson.use-jackson2-defaults` 与已弃用的 `spring-boot-jackson2` 模块；Framework 计划在 7.1 关闭 Jackson 2 的自动探测、7.2 移除，所以只是延后而不是免除。

> [!QUESTION] Framework 7 的 `@Retryable` 与原来的 Spring Retry 是什么关系？
> Spring 团队把 Spring Retry 精简后合并进 `spring-core`（`org.springframework.core.retry` 的 `RetryTemplate`、`RetryPolicy`），并在 `spring-context` 里提供 `@Retryable` 与 `@ConcurrencyLimit`，通过 `@EnableResilientMethods` 开启。Boot 4 因此移除了对 Spring Retry 的依赖管理，仍在用的项目需要显式写版本，并建议逐步迁到 Framework 内置能力；Spring Kafka、Spring AMQP 的重试也已迁到这一套。
