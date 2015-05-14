# 依赖修复在应用服务器上的集成

## Jboss5.1.0调试环境搭建

### 环境

* Linux操作系统
* java version "1.6.0_24"
* Eclipse IDE for Java EE Developers  [下载地址](http://eclipse.org/downloads/?osType=linux)
* Jboss可执行版本5.1.0  [下载地址](http://www.jboss.org/jbossas/downloads)

### 源代码获取
从Eclipse的SVN中获取Jboss5.1.0的源代码：[方法链接](http://blog.csdn.net/sunguangran/article/details/6707650)
获得的源代码是不完整的，并且是通过POM文件组织的。需要在命令行中用Maven工具进行构建——"mvn install"，但是源代码中的pom.xml文件缺少一些依赖，执行会报错，需要找到这些缺少的依赖所在的库，并在pom.xml中添加。[链接](http://www.mkyong.com/maven/how-to-add-remote-repository-in-maven-pom-xml/)
还一有一种直接运行源代码中build文件夹下build.sh的方法，同样需要在顶层的pom.xml文件中的<pluginRepositories>下添加插件库：
`
<pluginRepository>
      <id>repo.grails.org</id>
      <name>JBoss Plugin Repo</name>
      <url>http://repo.grails.org/grails/libs-releases</url>
      <releases>
        <enabled>true</enabled>
      </releases>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
</pluginRepository>
`
即可运行build.sh，并且这个build过程包含了maven过程，会在相应子项目中生成target文件夹及output文件夹，build文件夹下的output中的jboss-5.1.0.GA就是由源代码生成的可执行版本的Jboss5.1.0。同时在主目录会生成.m的隐藏文件夹（Ctrl+H显示），里面都是构建的工程时发现所缺失的源代码，并从远程库中下载下来，存放在.m2中。至此，所有的源代码均已经找到。

### 调试环境搭建

建立Java Project,将可执行版本的jboss-5.1.0放入项目中，并将其bin,lib,common->lib,server->all下的所有JAR包设置为Java Project的build path，项目启动的入口是bin下run.jar中Main方法。此时可以通过设置为build path的JAR包中的.class文件进行断点运行察看，并不能修改源代码。这一过程需要将/home/happy/JBOSS/jboss-5.1.0.GA-src/build/output/jboss-5.1.0.GA/server/all/deployers/jbossweb.deployer/web.xml放入src文件夹，否则会报错。修改源代码的时候将找到的代码包解压，并设置为代码文件夹，放在Java Project下即可。运行时，新的.java文件或编译成.class文件放入bin中，重新将bin中的.class对应打包成JAR文件，替换原版本的Jboss的JAR文件即可。

### 数据库相关配置

实体Bean需要安装数据库，选用MySql5.5;
在写实体Bean所需要的配置文件、驱动Jar包已经上传。详细说明参见教程中[第六章](http://wenku.baidu.com/view/af87f8c50c22590102029d88.html)
安装的数据库需要有个名为aejb_test的数据库，用户名为root，密码为123456。


*2.SessionBean->EntityBean反向依赖重部署功能的实现*
2.1总体概述
* 需要修改的源码
    jboss-deployers-impl.jar中org.jboss.deployers.plugins.deployers下的DeployersImpl.java
    jboss-ejb3-core.jar中的org.jboss.injection下的PcEncInjector.java
* 部署流程
    DeployersImpl.java中是部署的主要流程。每个Bean部署时都会多次执行这部分的代码，因为部署的时候有多个阶段(stageName)，每个阶段都会执行一次install方法。其中install方法中的deploymentContext变量中记录了部署所需要的信息，随着部署阶段一步步的执行下去，它的内容会不断扩充。最后一个Installed阶段执行后，可以认为这个Bean已经部署完成。
* 依赖关系
    PcEncInjector.java中的inject方法注入了SessionBean依赖EntityBean的关系，我们在这部分通过JNDI加入关系的映射表aejbConMap，key为SessionBean的路径，value为所依赖的单元名称的集合。
* 反向查找
    在deployersImpl.java的install方法中，部署的最后一个Installed阶段,通过deploymentContext中的component字段来找在aejbConMap中是否有对应的value所含元素，反向查到被依赖的SessionBean的路径。
* 重新部署
   调用外部的命令行touch命令，对sessionBean进行重新部署。

2.2细节描述
2.2.1DeployersImpl.java
    public void install(ControllerContext context, ControllerState fromState, ControllerState toState) throws Throwable中，context中包含了部署所需要的信息，fromState和toState是部署所经过的阶段。
    两个重要的局部变量：阶段名和部署环境。
<pre>
    String stageName = toState.getStateString();    
    DeploymentContext deploymentContext = deploymentControllerContext.getDeploymentContext();
</pre>
对应阶段一系列的部署器：
<pre>
    List<Deployer> theDeployers = getDeployersList(stageName);
</pre>
    源码中核心部署部分：
<pre>
    while (i < theDeployers.size())
    {
        Deployer deployer = theDeployers.get(i);
        if (deployer.isParentFirst())
            doInstallParentFirst(deployer, deploymentContext);
        else
            doInstallParentLast(deployer, deploymentContext);
        ++i;
     }
</pre> 
    最终都会执行到finally语句块的部分，在这一部分插入查找反向依赖的代码。
    通过if (stageName.equals("Installed"))判断部署的最后阶段，执行查找（PcEncInjector.java建立的JNDI映射）
    执行touch重部署反向依赖的SessionBean：
<pre>
    String cmd = k.substring(7).substring(0,k.length()-8);
    Runtime.getRuntime().exec("touch "+cmd);
</pre>  
    （目前存在的BUG：首次部署的时候，也会执行touch命令，SessionBean会部署两次，但实际上只有一个打印信息，重新touch的那一个被忽略了，一些SessionBean如果依赖于没有修改EntityBean，但EntityBean所在的JAR包被重部署，也会执行touch命令）
2.2.2PcEncInjector.java
    public void inject(InjectionContainer container)方法中，最后会执行Util.rebind(container.getEnc(), encName, entityManager);此时依赖注入已经完成，依赖信息均可以获得。在这条语句后添加映射表的建立。
<pre>
    SessionBean的路径：String routeName = ((EJBContainer)container).getDeploymentUnit().getUrl().toString();
    SessionBean所依赖的UnitName：String unitName = factory.getKernelName();
</pre>  
    建立JNDI来存这个映射：
<pre>
    DeployersImpl.jndiProperties = new Hashtable<String, String>();
    DeployersImpl.jndiProperties.put(Context.INITIAL_CONTEXT_FACTORY, "org.jnp.interfaces.NamingContextFactory");
    DeployersImpl.jndiProperties.put(Context.PROVIDER_URL,"jnp://localhost");
    DeployersImpl.context = new InitialContext(DeployersImpl.jndiProperties);
</pre>
    通过context的bind、rebind、lookup等方法实现，如：
<pre>
    DeployersImpl.context.bind("AEJBConUrlUnitNameSetMap", aejbConMap);
</pre>  
    其中aejbConMap的类型为HashMap<String, HashSet<String>>，分别存的是SessionBean的路径和SessionBean所依赖的所有UnitName的集合。
2.3测试例子
    测试例子的相关资料请参照samples，[[http://artemisprojects.org/projects/aejb-samples/wiki]]
*3.SessionBean->SessionBean反向依赖重部署功能的实现*
3.1总体概述
* 需要修改的源码
    jboss-ejb3-core.jar中的org.jboss.ejb下的EJBContainer.java
    jboss-ejb3-core.jar中的org.jboss.injection下的EjbEncInjector.java
* 部署流程
    同SessionBean->EntityBean。
* 依赖关系
    EjbEncInjector.java中的inject方法注入了SessionBean依赖SessionBean的关系，我们在这部分通过JNDI加入关系的映射表aejbConMap，key为SessionBean的路径，value为所依赖的接口名称的集合。
* 反向查找
    在EJBContainer.java的start方法中的最后阶段，通过容器中的getBusinessInterfaces()查找在aejbConMap中是否有对应的value所含元素，反向查到被依赖的SessionBean的路径。（与SessionBean->EntityBean不同的是，接口信息只能在Container中找到，所以无法在DeployersImpl中进行）
* 重新部署
   调用外部的命令行touch命令，对sessionBean进行重新部署。

3.2细节描述
与SessionBean->EntityBean类似，EjbEncInjector.java中获取所依赖的接口名代码：
<pre>
    ArrayList<String> interfaceNameList = new ArrayList<String>();
    for(Injector injector: container.getInjectors()){
        if (injector instanceof JndiFieldInjector){
            String interfaceName = ((JndiFieldInjector)injector).property.getType().getName();
            interfaceNameList.add(interfaceName);
        }      	 
    }
</pre>

*4.生成新的可执行版本* 
参照所要修改的Jar文件，将这个Jar包按原来的文件组织重新打包，并替换，即可执行。

*5.测试例子*
    测试例子的相关资料请参照samples，[[http://artemisprojects.org/projects/aejb-samples/wiki]]

*6.JBoss部署流程*
    org.jboss.deployment.scanner.URLDeploymentScanner负责热部署的执行。它作为一个MBean，在JBoss启动时被创建。JBoss启动时，会调用它的createService方法。该方法又会其父类AbstractDeploymentScanner的createService方法。其父亲的createService方法会创建一个ScannerThread线程，这个线程每隔一段时间就会调用URLDeploymentScanner的scan方法。scan方法的工作就是检查deploy目录下的变化，并调用MainDeployer的相应方法来进行重新部署、销毁等操作。

    MainDeployer将为部署单元查找能够部署它的SubDeployer。例如，MainDeployer会为EJB组件找到EJBDeployer。所有的SubDeployer同MainDeployer一样，都是在JBoss启动时创建的。而且，每个SubDeployer都被注册到MainDeployer中，这样MainDeloyer就能找到它们。

    接着，MainDeployer将部署单元添加到部署等待队列中。这个队列的作用是，如果某个部署单元因为依赖关系不满足，而不能被部署，则将它暂存起来。但依赖关系满足时，MainDeployer就可以从等待队列中将它取出，并重新部署。再接着，MainDeployer将调用部署单元的SubDeployer的init方法，进行特定于组件类型的初始化工作。然后MainDeployer为部署单元创建一个统一类加载器UCL，这个与JBoss的类加载器架构有关。

    详细部署流程参见：[[http://www.myexception.cn/operating-system/770304.html]]

*7.JBoss类加载机制*
    Jboss实现了自己的类装载器UnifiedClassLoader3，它继承了标准的java.net.URLClassLoader，覆盖了标准的parent delegation模型以使用共享class和资源仓库（respository）org.jboss.mx.loading.UnifiedLoaderRepository3。一般来说，一个顶层的deployment就有一个UnifiedClassLoader3实例为之工作。一个deployment所装载的类，其他deployment是可见的，全局唯一的UnifiedLoaderRepository3实例用于管理这些类，以及装载它们的UnifieClassLoader3实例。UnifiedLoaderRepository3实例和UnifieClassLoader3实例是一对多的关系。

    追溯Jboss5.1.0的源码，jboss-classloader.jar、boss-classloading-spi.jar、jboss-classloading-vfs.jar和jboss-classloading.jar中就有Jboss中自定义的类加载器。EJB包中用到的类都是由jboss的org.jboss.mx.loading.UnifiedClassLoader3来加载的。而具体的继承关系如图所示：
!{text-align: center}classloadextend.png(JBoss类加载器)!