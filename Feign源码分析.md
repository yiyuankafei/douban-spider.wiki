项目引入Feign，一般需要在启动类上加个注解@EnableFeignClients，我们就从这个注解为起点，分析Feign的源码
```java
@SpringBootApplication
@EnableFeignClients
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application .class, args);
    }
}
```
首先进入这个注解的实现
```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE})
@Documented
@Import({FeignClientsRegistrar.class})
public @interface EnableFeignClients {
    String[] value() default {};

    String[] basePackages() default {};

    Class<?>[] basePackageClasses() default {};

    Class<?>[] defaultConfiguration() default {};

    Class<?>[] clients() default {};
}

```
basePackages和value属性是等效的，可以指定扫描的路径

basePackageClasses和clients可以指定一组class，这些class所在的包也可以成为扫描的路径

defaultConfiguration允许我们自己定制Feign的相关配置

这些属性我们后续都会看到，除此以外，它组合了一个@Import注解，导入了一个类FeignClientsRegistrar，这个类实现了接口ImportBeanDefinitionRegistrar

![图片](https://user-images.githubusercontent.com/30995054/196882925-3c833df9-7446-40bb-a9c1-0a3995aa8ab3.png)

实现这个接口的类，Spring在refresh的过程中，会回调它的registerBeanDefinitions方法，这个属于是Srping源码的范畴，这里不做详细解释，只大概说下具体执行时机，在Spring容器refresh方法的invokeBeanFactoryPostProcessors里，会处理容器中的BeanDefinitionRegistryPostProcessor，最先找到的类是ConfigurationClassPostProcessor，在其中完成了配置类的解析，找到了@Import导入的ImportBeanDefinitionRegistrar，并在最后调用了其registerBeanDefinitions方法

对Spring源码不熟悉的朋友可以简单理解为Spring会在恰当的时机调用其registerBeanDefinitions方法，所以我们要看下FeignClientsRegistrar对该方法的实现
```java
    public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        this.registerDefaultConfiguration(metadata, registry);
        this.registerFeignClients(metadata, registry);
    }
```
传进来的第一个参数是对我们启动类Application的抽象，其中包含了启动类的注解信息，第二个参数就是我们的Spring容器

先进入第一个方法
```java
    private void registerDefaultConfiguration(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        Map<String, Object> defaultAttrs = metadata.getAnnotationAttributes(EnableFeignClients.class.getName(), true);
        if (defaultAttrs != null && defaultAttrs.containsKey("defaultConfiguration")) {
            String name;
            if (metadata.hasEnclosingClass()) {
                name = "default." + metadata.getEnclosingClassName();
            } else {
                name = "default." + metadata.getClassName();
            }

            this.registerClientConfiguration(registry, name, defaultAttrs.get("defaultConfiguration"));
        }
    }
```
获取@EnableFeignClients的所有属性，也就是我们上面看到的basePackages等等，然后查看是否包含defaultConfiguration，从注解的定义来看是存在的，所以这个if肯定会进去，然后生成一个name，默认是"default."+ 启动类的全路径名，这里就是"default.com.yiyuankafei.Application"，接下来调用registerClientConfiguration，传入我们在@EnableFeignClients属性中配置的defaultConfiguration，默认是个空数组
```java
    private void registerClientConfiguration(BeanDefinitionRegistry registry, Object name, Object configuration) {
        BeanDefinitionBuilder builder = BeanDefinitionBuilder.genericBeanDefinition(FeignClientSpecification.class);
        builder.addConstructorArgValue(name);
        builder.addConstructorArgValue(configuration);
        registry.registerBeanDefinition(name + "." + FeignClientSpecification.class.getSimpleName(), builder.getBeanDefinition());
    }
```
构造了一个FeignClientSpecification的BeanDefinition，并设置了构造器参数，后续创建bean的时候，就会用这两个参数调用其有参构造方法
```java
class FeignClientSpecification implements Specification {
    private String name;
    private Class<?>[] configuration;

    FeignClientSpecification() {
    }

    FeignClientSpecification(String name, Class<?>[] configuration) {
        this.name = name;
        this.configuration = configuration;
    }
    ......
    ......
}
```
最终将构造的BeanDefinition注册到容器中，也就是添加到了容器的BeanDefinitionMap，key为"default." + 启动类全路径名 + ".FeignClientSpecification"，这里就是"default.com.yiyuankafei.Application.FeignClientSpecification"，后续我们扫描到@FeignClient后也会做类似处理

接下来再看第二个方法
```java
    public void registerFeignClients(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        ClassPathScanningCandidateComponentProvider scanner = this.getScanner();
        scanner.setResourceLoader(this.resourceLoader);
        Map<String, Object> attrs = metadata.getAnnotationAttributes(EnableFeignClients.class.getName());
        AnnotationTypeFilter annotationTypeFilter = new AnnotationTypeFilter(FeignClient.class);
        Class<?>[] clients = attrs == null ? null : (Class[])((Class[])attrs.get("clients"));
        Object basePackages;
        if (clients != null && clients.length != 0) {
            final Set<String> clientClasses = new HashSet();
            basePackages = new HashSet();
            Class[] var9 = clients;
            int var10 = clients.length;

            for(int var11 = 0; var11 < var10; ++var11) {
                Class<?> clazz = var9[var11];
                ((Set)basePackages).add(ClassUtils.getPackageName(clazz));
                clientClasses.add(clazz.getCanonicalName());
            }

            AbstractClassTestingTypeFilter filter = new AbstractClassTestingTypeFilter() {
                protected boolean match(ClassMetadata metadata) {
                    String cleaned = metadata.getClassName().replaceAll("\\$", ".");
                    return clientClasses.contains(cleaned);
                }
            };
            scanner.addIncludeFilter(new FeignClientsRegistrar.AllTypeFilter(Arrays.asList(filter, annotationTypeFilter)));
        } else {
            scanner.addIncludeFilter(annotationTypeFilter);
            basePackages = this.getBasePackages(metadata);
        }

        Iterator var17 = ((Set)basePackages).iterator();

        while(var17.hasNext()) {
            String basePackage = (String)var17.next();
            Set<BeanDefinition> candidateComponents = scanner.findCandidateComponents(basePackage);
            Iterator var21 = candidateComponents.iterator();

            while(var21.hasNext()) {
                BeanDefinition candidateComponent = (BeanDefinition)var21.next();
                if (candidateComponent instanceof AnnotatedBeanDefinition) {
                    AnnotatedBeanDefinition beanDefinition = (AnnotatedBeanDefinition)candidateComponent;
                    AnnotationMetadata annotationMetadata = beanDefinition.getMetadata();
                    Assert.isTrue(annotationMetadata.isInterface(), "@FeignClient can only be specified on an interface");
                    Map<String, Object> attributes = annotationMetadata.getAnnotationAttributes(FeignClient.class.getCanonicalName());
                    String name = this.getClientName(attributes);
                    this.registerClientConfiguration(registry, name, attributes.get("configuration"));
                    this.registerFeignClient(registry, annotationMetadata, attributes);
                }
            }
        }

    }
```
这个方法主要是围绕扫描@FeignClient，定义了一个扫描器后，首先要确定扫描的路径

如果我们在@EnableFeignClients注解中指定了clients属性，就取这些class所在的包作为扫描路径，同时向扫描器添加两个Filter，后续扫描的时候，第一个Filter会将扫描到的类名里的“$”（比如一些代理类）替换为“.”，然后判断替换后的类名是否存在于我们指定的clients，第二个Filter判断找到的类是否有@FeignClient注解，同时满足两个条件才符合要求

在实际使用中，我们很少会指定clients属性，因为它要求把所有的目标类全部配置起来，所以我们重点看另一种情况，也就是else分支的代码

先向扫描器添加一个Filter，后续扫描的时候会过滤添加了@FeignClient注解的类，然后调用getBasePackages确定扫描路径
```java
    protected Set<String> getBasePackages(AnnotationMetadata importingClassMetadata) {
        Map<String, Object> attributes = importingClassMetadata.getAnnotationAttributes(EnableFeignClients.class.getCanonicalName());
        Set<String> basePackages = new HashSet();
        String[] var4 = (String[])((String[])attributes.get("value"));
        int var5 = var4.length;

        int var6;
        String pkg;
        for(var6 = 0; var6 < var5; ++var6) {
            pkg = var4[var6];
            if (StringUtils.hasText(pkg)) {
                basePackages.add(pkg);
            }
        }

        var4 = (String[])((String[])attributes.get("basePackages"));
        var5 = var4.length;

        for(var6 = 0; var6 < var5; ++var6) {
            pkg = var4[var6];
            if (StringUtils.hasText(pkg)) {
                basePackages.add(pkg);
            }
        }

        Class[] var8 = (Class[])((Class[])attributes.get("basePackageClasses"));
        var5 = var8.length;

        for(var6 = 0; var6 < var5; ++var6) {
            Class<?> clazz = var8[var6];
            basePackages.add(ClassUtils.getPackageName(clazz));
        }

        if (basePackages.isEmpty()) {
            basePackages.add(ClassUtils.getPackageName(importingClassMetadata.getClassName()));
        }

        return basePackages;
    }
```
这个方法先获取@EnableFeignClients的value属性和basePackages属性，如果设置了，就添加到扫描路径中

再看有没有配置basePackageClasses属性，如果配置了，就将这些类所在的包添加到扫描路径中

如果以上都没有配置，就取启动类，也就是我们的Application所在的包作为扫描路径

确认好扫描路径后，回到registerFeignClients方法，接下来就让scanner去根据设置的Filter进行扫描了，找到目标类后，循环处理，先判断其必须是接口类型，否则抛出异常，然后再注册配置，这个过程跟我们上面看到的处理启动类上@EnableFeignClients注解的defaultConfiguration属性一样，因为@FeignClient也包含一个configuration属性，默认是空数组，它的配置类注册到容器中时，key为@FeignClient里指定的属性，按照优先级contextId -> value-> name -> serviceId的顺序选取

然后调用registerFeignClient方法，将找到的@FeignClient作为FactoryBean注册到容器中，重点看下这个过程
```java
    private void registerFeignClient(BeanDefinitionRegistry registry, AnnotationMetadata annotationMetadata, Map<String, Object> attributes) {
        String className = annotationMetadata.getClassName();
        BeanDefinitionBuilder definition = BeanDefinitionBuilder.genericBeanDefinition(FeignClientFactoryBean.class);
        this.validate(attributes);
        definition.addPropertyValue("url", this.getUrl(attributes));
        definition.addPropertyValue("path", this.getPath(attributes));
        String name = this.getName(attributes);
        definition.addPropertyValue("name", name);
        String contextId = this.getContextId(attributes);
        definition.addPropertyValue("contextId", contextId);
        definition.addPropertyValue("type", className);
        definition.addPropertyValue("decode404", attributes.get("decode404"));
        definition.addPropertyValue("fallback", attributes.get("fallback"));
        definition.addPropertyValue("fallbackFactory", attributes.get("fallbackFactory"));
        definition.setAutowireMode(2);
        String alias = contextId + "FeignClient";
        AbstractBeanDefinition beanDefinition = definition.getBeanDefinition();
        boolean primary = (Boolean)attributes.get("primary");
        beanDefinition.setPrimary(primary);
        String qualifier = this.getQualifier(attributes);
        if (StringUtils.hasText(qualifier)) {
            alias = qualifier;
        }

        BeanDefinitionHolder holder = new BeanDefinitionHolder(beanDefinition, className, new String[]{alias});
        BeanDefinitionReaderUtils.registerBeanDefinition(holder, registry);
    }
```
针对每一个找到的@FeignClient标注的接口，生成一个FactoryBean，并存储接口的类名，以及@FeignClient中的属性，比如直连地址，请求前缀，降级处理类等等，然后注册到容器中，并指定了注入类型为2（按照类型注入）

这里需要读者朋友对FactoryBean有一定了解，普通的类放到容器的时候，调用getBean方法会返回bean本身，而针对FactoryBean调用getBean的时候，并不会返回当前类，而是调用其getObject方法生成一个类，FactoryBean在很多框架中都有应用，比如Myabtis扫描Mapper接口生成代理类，也是通过FactoryBean来完成的

那么这里使用到FactoryBean，我们就可以大胆猜想，后续大概会通过这些FactoryBean来为添加了@FeignClient注解的接口生成代理

所以后续容器启动的时候，就会调用这些FactoryBean的getObject方法，看下FeignClientFactoryBean以及其getObejct方法的定义
```java
class FeignClientFactoryBean implements FactoryBean<Object>, InitializingBean, ApplicationContextAware {
    private Class<?> type;
    private String name;
    private String url;
    private String contextId;
    private String path;
    private boolean decode404;
    private ApplicationContext applicationContext;
    private Class<?> fallback;
    private Class<?> fallbackFactory;

    public Object getObject() throws Exception {
        return this.getTarget();
    }

    <T> T getTarget() {
        FeignContext context = (FeignContext)this.applicationContext.getBean(FeignContext.class);
        Builder builder = this.feign(context);
        if (!StringUtils.hasText(this.url)) {
            if (!this.name.startsWith("http")) {
                this.url = "http://" + this.name;
            } else {
                this.url = this.name;
            }

            this.url = this.url + this.cleanPath();
            return this.loadBalance(builder, context, new HardCodedTarget(this.type, this.name, this.url));
        } else {
            if (StringUtils.hasText(this.url) && !this.url.startsWith("http")) {
                this.url = "http://" + this.url;
            }

            String url = this.url + this.cleanPath();
            Client client = (Client)this.getOptional(context, Client.class);
            if (client != null) {
                if (client instanceof LoadBalancerFeignClient) {
                    client = ((LoadBalancerFeignClient)client).getDelegate();
                }

                if (client instanceof FeignBlockingLoadBalancerClient) {
                    client = ((FeignBlockingLoadBalancerClient)client).getDelegate();
                }

                builder.client(client);
            }

            Targeter targeter = (Targeter)this.get(context, Targeter.class);
            return targeter.target(this, builder, context, new HardCodedTarget(this.type, this.name, url));
        }
    }
```

getObject调用了this.getTarget方法，其中第一步从容器中获取了一个类型为FeignContext的bean，这个bean是什么时候导入进去的呢，极有可能是feign的依赖包里有一个名为spring.factories的文件，这是SpringBoot自动装配的规范，这里就不再详述了，不太熟悉的朋友可以看下笔者的SpringBoot源码系列的文章，有比较详细的剖析

![图片](https://user-images.githubusercontent.com/30995054/198436627-774d5c11-e1a1-42d2-a326-404a16736096.png)

其中导入了几个类
```
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.cloud.openfeign.ribbon.FeignRibbonClientAutoConfiguration,\
org.springframework.cloud.openfeign.hateoas.FeignHalAutoConfiguration,\
org.springframework.cloud.openfeign.FeignAutoConfiguration,\
org.springframework.cloud.openfeign.encoding.FeignAcceptGzipEncodingAutoConfiguration,\
org.springframework.cloud.openfeign.encoding.FeignContentGzipEncodingAutoConfiguration,\
org.springframework.cloud.openfeign.loadbalancer.FeignLoadBalancerAutoConfiguration
```
其中FeignContext的导入在FeignAutoConfiguration中
```
@Configuration(
    proxyBeanMethods = false
)
@ConditionalOnClass({Feign.class})
@EnableConfigurationProperties({FeignClientProperties.class, FeignHttpClientProperties.class})
@Import({DefaultGzipDecoderConfiguration.class})
public class FeignAutoConfiguration {
    ......
    ......
    @Bean
    public FeignContext feignContext() {
        FeignContext context = new FeignContext();
        context.setConfigurations(this.configurations);
        return context;
    }
    ......
    ......
```
那么spring.factories导入的这几个类就很重要了，我们先重点看三个类
![图片](https://user-images.githubusercontent.com/30995054/198440552-47fadf34-82aa-4aae-a48e-b054319b4916.png)

点进去后，可以发现他们之间是有前后的依赖关系的，比如FeignRibbonClientAutoConfiguration，他添加了注解@AutoConfigureBefore
```
@AutoConfigureBefore({FeignAutoConfiguration.class})
@EnableConfigurationProperties({FeignHttpClientProperties.class})
@Import({HttpClientFeignLoadBalancedConfiguration.class, OkHttpFeignLoadBalancedConfiguration.class, DefaultFeignLoadBalancedConfiguration.class})
public class FeignRibbonClientAutoConfiguration {
```
那么总体看下来，最先被加载的应该是FeignRibbonClientAutoConfiguration，然后是FeignLoadBalancerAutoConfiguration，最后才是FeignAutoConfiguration
