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
它组合了一个@Import注解，导入了一个类FeignClientsRegistrar

这个类实现了接口ImportBeanDefinitionRegistrar

![图片](https://user-images.githubusercontent.com/30995054/196882925-3c833df9-7446-40bb-a9c1-0a3995aa8ab3.png)

实现这个接口的类，Spring在refresh的过程中，会回调它的registerBeanDefinitions方法，这个属于是Srping源码的范畴，这里不做详细解释，只大概说下具体执行时机，在Spring容器refresh方法的invokeBeanFactoryPostProcessors里，会处理容器中的BeanDefinitionRegistryPostProcessor，最先找到的类是ConfigurationClassPostProcessor，在其中完成了配置类的解析，找到了@Import导入的ImportBeanDefinitionRegistrar，并在最后调用了其registerBeanDefinitions方法

这里通过@Import导入的类是FeignClientsRegistrar，所以我们要看下它对该方法的实现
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
获取@EnableFeignClients的所有属性，也就是我们上面看到的basePackages等等，然后查看是否包含defaultConfiguration，从注解的定义来看是存在的，所以这个if肯定会进去，然后生成一个name，默认是"default."+ 启动类的全路径名，调用registerClientConfiguration，传入我们在@EnableFeignClients属性中配置的defaultConfiguration类名class，这个属性允许我们自己定制Feign的相关配置，不指定的话默认是个空数组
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
最终将其注册到容器中，也就是添加到了容器的BeanDefinitionMap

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

如果我们在@EnableFeignClients注解中指定了clients属性，就取这些class所在的包作为扫描路径，同时添加两个Filter，分别过滤代理类和添加@FeignClient注解的类

如果没有指定clients,就进入else分支,调用getBasePackages获取扫描路径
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
