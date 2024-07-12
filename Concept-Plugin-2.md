# 概述

提供可插拔的插件能力

通过监听指定目录中文件的变化触发插件文件加载卸载流程

目前已实现基础的内容读取以及加载外部`Class`

# 2.x.x 新特性

注意事项：2.x.x版本与1.x.x版本不兼容

1. 集成`Spring`并提供`Spring`相关能力

2. 支持插件嵌套（jar中嵌套作为依赖的jar）和插件打包（多个jar作为通用依赖打包成zip，打包后被视为一个插件）

3. 提供可视化操作页面

# 最新版本

未发布

# 集成

```gradle
implementation 'com.github.linyuzai:concept-plugin-spring-boot-starter:${version}'
```

```xml
<dependency>
  <groupId>com.github.linyuzai</groupId>
  <artifactId>concept-plugin-spring-boot-starter</artifactId>
  <version>${version}</version>
</dependency>
```

# 使用

1. 在启动类上添加注解`@EnablePluginConcept`启用功能

```java
@EnablePluginConcept
@SpringBootApplication
public class PluginApplication {

    public static void main(String[] args) {
        SpringApplication.run(PluginApplication, args);
    }
}
```

2. 配置提取器或使用方法回调（两种方式选择一种即可，示例如下）

### 提取器（方式一）

- 类提取器

>泛型可指定
>
>Class<? extends CustomPlugin>
>
>Class<? extends CustomPlugin>[]
>
>Collection<Class<? extends CustomPlugin>>
>
>List<Class<? extends CustomPlugin>>
>
>Set<Class<? extends CustomPlugin>>
>
>Map<Object, Class<? extends CustomPlugin>>
>

```java
public class SampleClassExtractor extends ClassExtractor<List<Class<? extends CustomPlugin>>> {

    @Override
    public void onExtract(List<Class<? extends CustomPlugin>> plugins, PluginContext context) {
        
    }
}
```

- 实例提取器

>泛型可指定
>
>CustomPlugin
>
>CustomPlugin[]
>
>Collection<(? extends )CustomPlugin>
>
>List<(? extends )CustomPlugin>
>
>Set<(? extends )CustomPlugin>
>
>Map<Object, (? extends )CustomPlugin>
>

```java
@Component
public class SampleBeanExtractor extends BeanExtractor<List<? extends CustomPlugin>> {

    @Override
    public void onExtract(List<? extends CustomPlugin> plugins, PluginContext context) {
        
    }
}
```

- 配置文件提取器

>泛型可指定
>
>Properties
>
>Properties[]
>
>Collection<(? extends )Properties>
>
>List<(? extends )Properties>
>
>Set<(? extends )Properties>
>
>Map<Object, (? extends )Properties>
>

```java
@Component
public class SamplePropertiesExtractor extends PropertiesExtractor<List<Properties>> {

    @Override
    public void onExtract(List<Properties> plugins, PluginContext context) {
        
    }
}
```

- 内容提取器

>泛型可指定
>
>String，InputStream，byte[]，ByteBuffer
>
>String[]，InputStream[]，byte[][]，ByteBuffer[]
>
>Collection<(? extends )String>，Collection<(? extends )InputStream>，Collection<byte[]>，Collection<(? extends )ByteBuffer>
>
>List<(? extends )String>，List<(? extends )InputStream>，List<byte[]>，List<(? extends )ByteBuffer>
>
>Set<(? extends )String>，Set<(? extends )InputStream>，Set<byte[]>，Set<(? extends )ByteBuffer>
>
>Map<Object, (? extends )String>，Map<Object, (? extends )InputStream>，Map<Object, byte[]>，Map<Object, (? extends )ByteBuffer>
>

```java
@Component
public class SampleContentExtractor extends ContentExtractor<List<String>> {

    @Override
    public void onExtract(List<String> plugins, PluginContext context) {
        
    }
}
```

### 方法回调（方式二）

> 定义需要提取的插件内容作为参数
>
> 需要能被 Spring 扫描到
>
> 任意一个参数不会 null 都会触发回调
>
> 可选 Plugin、PluginContext

```java
@Component
public class SampleDynamicExtractor {

    @OnPluginExtract
    public void sampleExtract(List<Class<? extends CustomPlugin>> classes,
                              Set<? extends CustomPlugin> beans,
                              Properties properties,
                              Plugin plugin, PluginContext context) {
    }
}
```

# 配置属性

```yaml
concept:
  plugin:
    metadata:
      standard-type: #标准配置类型
    autoload:
      enabled: #自动加载
      location:
        base-path: #自动加载目录
    jar:
      mode: #加载模式
    management:
      authorization:
        password: #管理页面解锁密码
      github-corner:
        display: #Github角
      header:
        display: #头部
        title:
          display: #标题
          text: #标题内容
      footer:
        display: #底部
```

# 过滤器

### 全局过滤（解析时过滤）

- 路径名称过滤（Ant匹配）

```java
@Configuration
public class PluginConfig {

    @Bean
    public PluginFilter pluginFilter() {
        return new EntryFilter("**/**.properties");
    }
}
```

- 类名过滤（Ant匹配）

```java
@Configuration
public class PluginConfig {

    @Bean
    public PluginFilter pluginFilter() {
        return new ClassNameFilter("com.example.**");
    }
}
```

- 类过滤

```java
@Configuration
public class PluginConfig {

    @Bean
    public PluginFilter pluginFilter() {
        return ClassFilter.create(CustomPlugin.class);
    }
}
```

- 类注解过滤

```java
@Configuration
public class PluginConfig {

    @Bean
    public PluginFilter pluginFilter() {
        return ClassFilter.annotation(CustomPluginAnnotation.class);
    }
}
```

- Modifier过滤

```java
@Configuration
public class PluginConfig {

    @Bean
    public PluginFilter pluginFilter() {
        return ClassFilter.modifier(Modifier::isFinal);
    }
}
```

可以通过`PluginFilter#negate()`进行取反

### 注解过滤（提取时过滤）

提取时可添加注解进行过滤

|注解|说明|
|-|-|
|`@PluginEntry`|路径名称匹配|
|`@PluginText`|String的编码|
|`@PluginClassName`|类名匹配|
|`@PluginClass`|类匹配|
|`@PluginClassAnnotation`|类上注解匹配|

```java
@Component
public class CustomExtractor extends ClassExtractor<Class<?>> {

    @Override
    public void onExtract(@PluginClassName("com.example.**") Class<?> plugin, PluginContext context) {
        
    }
}

@Component
public class SampleDynamicExtractor {

    @OnPluginExtract
    public void sampleExtract(@PluginClassName("com.example.**") Class<?> plugin) {
    }
}
```

其中`@PluginEntry`除了可以标记在参数上，也可以标记在方法上过滤方法中的所有参数

# 插件配置

可在插件包的根目录添加`plugin.properties`作为插件的配置文件

java项目在resources目录下添加即可

```properties
concept.plugin.name= #名称
concept.plugin.handler.enabled= #是否解析提取插件
concept.plugin.dependency.names= #依赖的插件
concept.plugin.jar.mode= #加载模式
#也可添加自定义配置
custom.app=${spring.application.name} #支持Spring占位符
custom.value=custom
```

### 读取配置

可以直接绑定对象或通过名称读取

```java
@Component
public class CustomExtractor extends ClassExtractor<Class<?>> {

    @Override
    public void onExtract(@PluginClassName("com.example.**") Class<?> plugin, PluginContext context) {
        PluginMetadata metadata = context.getPlugin().getMetadata();

        CustomData data = metadata.bind("custom", CustomData.class);
        
        String app = metadata.get("custom.app");
        String value = metadata.get("custom.value");
    }
}

@Component
public class SampleDynamicExtractor {

    @OnPluginExtract
    public void sampleExtract(Class<?> plugin, Plugin plugin) {
        PluginMetadata metadata = plugin.getMetadata();

        CustomData data = metadata.bind("custom", CustomData.class);

        String app = metadata.get("custom.app");
        String value = metadata.get("custom.value");
    }
}

@Data
public static class CustomData {

    private String app;

    private String value;
}
```

# 插件自动加载

支持通过监听本地文件目录变化来自动加载插件

默认使用`WatchService`来监听文件目录，提供了`JarNotifier`来自动触发加载卸载

```java
@Slf4j
public class ConceptPluginSample {

    //自动加载器
    private final PluginAutoLoader loader = new WatchServicePluginAutoLoader.Builder()
            .locations(new PluginLocation.Builder()
                    //监听目录
                    .path("/Users/concept/plugin")
                    //所有jar
                    .filter(it -> it.endsWith(".jar"))
                    .build())
            //指定线程池
            .executor(Executors.newSingleThreadExecutor())
            //增删改时触发自动加载，自动重新加载，自动卸载
            .onNotify(new JarNotifier(concept))
            //异常回调
            .onError(e -> log.error("Plugin auto load error", e))
            .build();

    /**
     * 开始监听
     */
    @PostConstruct
    private void start() {
        loader.start();
    }

    /**
     * 结束监听
     */
    @PreDestroy
    private void stop() {
        loader.stop();
    }
}
```

# 插件

作为插件的统一抽象`Plugin`

针对`jar`实现了`JarPlugin`

### 插件工厂

插件工厂`PluginFactory`用于将各种对象适配成插件对象

可以通过`JarPluginConcept.Builder#addFactory`添加自定义插件工厂

|工厂|说明|
|-|-|
|`JarPathPluginFactory`|支持文件路径|
|`JarFilePluginFactory`|支持`File`对象|
|`JarURLPluginFactory`|支持`jar`协议的`URL`（jar:file:/xxx!/）|

# 插件上下文

插件上下文`PluginContext`用于缓存插件加载期间的中间数据

### 插件上下文工厂

插件上下文工厂`PluginContextFactory`用来创建插件上下文

可以通过`JarPluginConcept.Builder#contextFactory`添加自定义上下文工厂

# 插件提取器

插件提取器`PluginExtractor`用于回调提取到的插件

通过`JarPluginConcept.Builder#addExtractor`添加

|提取器|说明|数据结构|
|-|-|-|
|`ClassExtractor`|支持提取`Class`|`Map<String, Class<CustomPlugin>>`<br>`List<Class<CustomPlugin>>`<br>`Set<Class<CustomPlugin>>`<br>`Collection<Class<CustomPlugin>>`<br>`Class<CustomPlugin>[]`<br>`Class<CustomPlugin>`|
|`InstanceExtractor`|支持提取实例，支持能够使用无参构造器实例化的类|`Map<String, CustomPlugin>`<br>`List<CustomPlugin>`<br>`Set<CustomPlugin>`<br>`Collection<CustomPlugin>`<br>`CustomPlugin`<br>`CustomPlugin[]`|
|`PropertiesExtractor`|支持提取后缀为`.properties`的文件|`Map<String, Properties>`<br>`List<Properties>`<br>`Set<Properties>`<br>`Collection<Properties>`<br>`Properties[]`<br>`Properties`<br>`Map<String, Map<String, String>>`<br>`List<Map<String, String>>`<br>`Set<Map<String, String>>`<br>`Collection<Map<String, String>>`<br>`Map<String, String>[]`<br>`Map<String, String>`|
|`ContentExtractor`|支持提取任意的文件内容（`jar`中会排除`.class`和`.properties`）|`Map<String, byte[]>`<br>`List<byte[]>`<br>`Set<byte[]>`<br>`Collection<byte[]>`<br>`byte[][]`<br>`byte[]`<br>`Map<String, InputStream>`<br>`List<InputStream>`<br>`Set<InputStream>`<br>`Collection<InputStream>`<br>`InputStream[]`<br>`InputStream`<br>`Map<String, String>`<br>`List<String>`<br>`Set<String>`<br>`Collection<String>`<br>`String[]`<br>`String`<br>|
|`PluginObjectExtractor`|可以获得类加载器，`URL`等数据|`Plugin`<br>`JarPlugin`|
|`PluginContextExtractor`|插件加载时的中间数据等|`PluginContext`|
|`DynamicExtractor`<br>`JarDynamicExtractor`|动态插件加载||

当使用`Map`时，对应的`key`将返回文件的路径和名称，如`com/github/linyuzai/concept/sample/plugin/CustomPluginImpl.class`

支持泛型写法

- `List<Class<? extends CustomPlugin>>`
- `Set<? extends CustomPlugin>`
- ...

# 插件过滤器

插件过滤器`PluginFilter`用于过滤插件，减少解析的内容

通过`JarPluginConcept.Builder#addFilter`添加

|过滤器|说明|
|-|-|
|`ClassFilter`|通过类过滤|
|`ClassNameFilter`|通过全限定类名过滤|
|`PackageFilter`|通过包名过滤|
|`AnnotationFilter`|通过类上标注的注解过滤|
|`ModifierFilter`|通过访问修饰符过滤|
|`PathFilter`|通过路径过滤|
|`NameFilter`|通过名称过滤|

其中`ModifierFilter`用法

```java
//是接口或是抽象类
new ModifierFilter(Modifier::isInterface, Modifier::isAbstract);
```

可以通过`PluginFilter#negate()`进行取反

```java
//不是接口并且不是抽象类
new ModifierFilter(Modifier::isInterface, Modifier::isAbstract).negate();
```

# 插件解析器

插件解析器`PluginResolver`用于解析插件内容

通过`JarPluginConcept.Builder#addResolver`添加

|解析器|说明|
|-|-|
|`JarEntryResolver`|用于获得`JarEntry`集合|
|`JarPathNameResolver`|用于获得路径名称集合|
|`JarClassNameResolver`|将路径名称解析为全限定类名|
|`JarClassResolver`|根据全限定类名加载类|
|`JarInstanceResolver`|通过类实例化成对象|
|`PropertiesNameResolver `|获得`.properties`后缀的路径名称|
|`JarPropertiesResolver `|将`.properties`后缀的路径名称加载到`Properties`|
|`JarByteArrayResolver`|读取路径名称对应的内容加载到内存|

### 动态解析

根据添加的插件提取器动态添加插件处理器

比如，当我们只添加了类提取器，那么`properties`相关的解析器就不会被添加，对应的解析逻辑也不会执行

可以近似的理解为`Gradle`或`Maven`的依赖传递

# 插件匹配器

插件匹配器`PluginMatcher`用于在插件解析出来的内容中根据插件提取器中定义的类型来匹配对应的内容

|匹配器|说明|
|-|-|
|`ClassMatcher`|用于匹配类|
|`InstanceMatcher`|用于匹配实例|
|`PropertiesMatcher`|用于匹配`.properties`文件对象，如果`Properties`或`Map<String, String>`|
|`ContentMatcher`|用于匹配文件内容对象，如`byte[]`或`InputStream`或`String`|
|`PluginObjectMatcher`|用于匹配插件对象|
|`PluginContextMatcher `|用于匹配上下文|

# 插件转换器

插件转换器`PluginConvertor`用于将插件匹配器匹配到的内容根据插件提取器中定义的类型来进行转换

如将我们获取的`Properties`对象转换为`Map<String, String>`

|转换器|说明|
|-|-|
|`ByteArrayToInputStreamMapConvertor`|用于将`Map<?, byte[]>`转换为`Map<Object, InputStream>`|
|`ByteArrayToStringMapConvertor`|用于将`Map<?, byte[]>`转换为`Map<Object, String>`|
|`PropertiesToMapMapConvertor`|用于将`Map<?, Properties>`转换为`Map<Object, Map<String, String>>`|

# 插件格式器

插件格式器`PluginFormatter`用于将插件转换器转换后的内容根据插件提取器中定义的类型来格式化

如将我们解析之后的`Map<String, Class<?>>`格式化为`List<Class<?>>`

|格式器|说明|
|-|-|
|`MapToMapFormatter`|用于将`Map<?, ?>`转换为`Map<Object, Object>`|
|`MapToListFormatter`|用于将`Map<?, ?>`转换为`List<Object>`|
|`MapToSetFormatter`|用于将`Map<?, ?>`转换为`Set<Object>`|
|`MapToArrayFormatter`|用于将`Map<?, ?>`转换为`E[]`，对应类型的数组|
|`MapToObjectFormatter`|用于将`Map<?, ?>`转换为`Object`，获取唯一一个元素|

# 插件事件

在插件加载的过程中会发布一系列的事件`PluginEvent`

通过`JarPluginConcept.Builder#addEventListener`添加监听

|事件|说明|
|-|-|
|`PluginCreatedEvent`|插件创建事件|
|`PluginPreparedEvent`|插件准备事件|
|`PluginReleasedEvent`|插件资源释放事件|
|`PluginLoadedEvent`|插件加载事件|
|`PluginUnloadedEvent`|插件卸载事件|
|`PluginResolvedEvent`|插件解析事件|
|`PluginFilteredEvent`|插件过滤事件|
|`PluginMatchedEvent`|插件匹配事件|
|`PluginConvertedEvent`|插件转换事件|
|`PluginFormattedEvent`|插件格式化事件|
|`PluginExtractedEvent`|插件提取事件|
|`PluginAutoLoadEvent`|插件自动加载（监听文件新增）|
|`PluginAutoReloadEvent`|插件自动重新加载事件（监听文件修改）|
|`PluginAutoUnloadEvent`|插件自动卸载事件（监听文件删除）|

### 事件发布者

事件发布者`PluginEventPublisher`用于发布事件

可以通过`JarPluginConcept.Builder#eventPublisher`自定义

# 插件加载日志

基于事件实现的简单的日志输出类`PluginLoadLogger`

```java
@Slf4j
public class ConceptPluginSample {

    private final JarPluginConcept concept = new JarPluginConcept.Builder()
            .extractTo(this)
            //插件加载日志
            .addEventListener(new PluginLoadLogger(log::info))
            .build();

    //省略其他代码。。。
}
```

# 插件类加载器

`jar`中的类通过`JarPluginClassLoader`加载

当`findClass`方法无法加载到对应的类时，会遍历其他的插件类加载器尝试加载

### 插件类加载器工厂

插件类加载器工厂`PluginClassLoaderFactory`用于提供插件类加载器

可以通过`JarPluginConcept.Builder#pluginClassLoaderFactory`自定义

# 插件需要依赖其他`jar`时的注意事项

当我们的`A.jar`需要依赖`B.jar`时，将两个`jar`都进行一次加载即可

但是需要注意，要在`A.jar`中的插件触发`B.jar`中类的类加载之前加载`B.jar`

简单来说就是先加载`B.jar`再加载`A.jar`

或是等所有的`jar`都加载完成后，再调用插件中的方法

如果已经发生无法加载`B.jar`中的类的情况，可以重新加载一遍`A.jar`并替换之前实例化的插件即可重新触发类加载

# 版本

### 列表

##### 1.0.1

- `AbstractPluginConcept`添加`extractTo`方法
- 修复`Windows`环境下`JarPathNameResolver`出现的`PatternSyntaxException`的问题