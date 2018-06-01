    //图片稍后上传  
    之前做单元测试，使用很多mock框架，都觉得不好用，所以自己开发了一个框架叫pmock，无侵入，零学习成本，且能和已有的单元测试基本无缝集成。分为起承转合四个篇幅介绍这个框架，起的篇幅讲讲单元测试，承的篇幅将各种已有的mock框架对比，转合篇幅讲新框架的使用、配置、原理。对mock测试和单元测试掌握比较深入的童鞋，可以直接跳到转合篇幅看。
或者直接看源码，内网:http://source.jd.com/app/pmock.git
看单元测试类PmockTest.java就好了。

      一、起
      工作多年，经历了很多bug，大部分bug都是逻辑不严密或者粗心导致的。经常因为一个bug，打开程序断点调试debug几个小时，到最后却发现是个小bug，解决了bug也没成就感，因为时间都花在了伪工作上。更要命的是，如果系统简单，花在debug上启动时间不多，如果复杂，就成了集成debug，所以大部分时间花在环境启动集成连通上。最要命的是，bug已经造成线上问题，工单、客诉扑面而来，善后处理耗费几天，造成了严重的挫折感，可能就是一个顺手可以修葺的bug。如同老鼠拖扫把，大头在后面。
       如果你没有经历过，说明你有好的开发方法、开发流程或者天赋异禀。
       有没有方法或者流程，让bug无处遁形，让需求变更不会恶化系统质量？让天生逻辑不严密者，有信心前行；让粗心大意者，有勇气码复杂代码。
       这个开发流程，我觉得最重要的就是单元测试。实际工作中，基本没有单元测试；即使有，也没有多大覆盖率，而且写的很随意。开发流程中也没有单元测试流程，因为持续集成里没有强制要求。
       大部分开发完毕，都是交给测试同事，直接进行集成和连通性测试；或者等着依赖的模块完成，进行自测。我们的系统都非常复杂，如果这样测试，辛苦的让人心疼。
       单元测试是什么?单元测试是指对软件中的最小可测试单元进行检查和验证，准确、快速地保证程序基本模块的正确性，主要是开发人员或者测试研发发起的。在java系统中，最小指一个方法。
       需求确定，系统设计完毕后。在自己负责模块开发完成后，单元测试，让人可以快速测试。
      单元测试好处多多。比如为了单元测试的易测性，可以倒逼对程序的抽象、重构，可以做到"心中无码，眼中有码"。所以没有一定的单元测试积累，不足理解TDD(测试驱动开发)、BDD(行为驱动开发)。通过先测试开发，能最大保证系统质量(当然如果确定的上层需求完全变了，这些单元测试case就作废了)。
      积累一定的单元测试训练，即使不写测试，直接开发代码，也能做到"眼中无码、心中有码"，能很好做到代码的提炼、抽象、整洁。单元测试，让代码丑陋者，写出行云流水的华丽篇章。
     另外：单元测试，完善的case，也可以作为软件系统之外的公司独立核算资产。
    二、承
     我们先看看单元测试的示例。以及单元测试的问题。然后对比几款mock框架的问题。
我们先看看要进行单元测试的类PersonBusinessServiceImpl和方法queryStudents。queryStudents是从不同性别的人员中，挑选出学生，返回去。
下图大红框里是逻辑(虽然就几个if else，不要担心：不多测试，上线就出现bug^_^)，是我们要覆盖测试的；小框里，就是我们测试的queryStudents依赖的数据和对象，是personBusinessDao的queryPersonList，也是我们重点要做的。（这个方法的逻辑和依赖比较简单）

1、下图单元测试，从男性人员列表中，筛选出学生列表。即对PersonBusinessServiceImpl的queryStudents方法进行单元测试。setUp里对queryStudents方法里依赖的对象dao进行赋值。

   问题：网上的单元测试都是类似这样的示例，所以都停留在理论方面。里面的问题：setUp创建的dao，可能它里面依赖的东西路径很多很深，需要层层进行new对象赋值。那么setUp可能要很大一块，实际上里面，依赖personBusinessDao的queryPersonList返回的数据，程序运行时才知道。
    2、再看看我们这边自测的单元测试(我用的testNG代替junit)。下图，使用spring的依赖注入，代码简单。

   问题：实际上这个不是单元测试了，披着单元测试的皮，实际是集成测试、连通测试。queryStudents方法里最终可能调用外部很多系统，比如数据库。且这种配置直接将整个spring容器启动，很耗时，有些很复杂的系统更耗时(我开发了一个插件，可以只加载特定的bean，快速启动spring容器)。
    3、能不能queryStudents方法里依赖的对象，进行简单赋值？可以使用mock框架测试，前面的单元测试鸡汤终于给勺子了。mock测试定义：对于某些不容易构造或者不容易获取的对象，用一个虚拟的对象来创建以便测试的测试方法。实际在我们分布式系统里，不容易获取的对象不是某些，是全部。
      下图是mockito框架的示例。图中红框里，通过mockito框架，mock了一个PersonBusinessDao对象和对象方法queryPersonList的返回数据(设定queryPersonList的输入参数比较麻烦)。

       mock的关键代码：有when、thenReturn。还有其他的一些函数

mockito已经算比较好用的mock框架，我们再看一个更好用的。
    4、groovy语言的spock框架，在jvm上运行，where的参数设定甩了其他框架几条街。这个框架充分利用了groovy的动态语言特性，书写很方便，也兼容java的书写风格，通过不同block块让代码简单清晰。可以BDD开发。有given、and、when、then、where。


通过以上，总结下mock框架的优点：
①模拟资源
②隔离系统或模块
③并行开发
④TDD模式开发
⑤快速演示
⑥覆盖度广
总结下mock缺点：
①需要很多硬编码。硬编码很多不同的case数据，因为测试覆盖度广
②侵入性强。好用的spock框架，很难和spring风格的单元测试结合起来。
③应对需求不足。需求变化时，单元测试和case难以维护。
④学习成本高

三、起
在我心目中，mock测试应该无侵入式，0学习成本，单纯保存case的输入参数和输出参数就好了。
所以，我按照这个产品思路，制作了一个mock框架，先取名spock。
举例：按照我们习惯用spring集成unit进行测试的风格，只要在vm参数添加
-javaagent:realpathpmock-agent.jar即可无侵入进行mock测试(后面有示例设置javaagent)。


具体怎么实现的，先讲讲上面提到的产品思路：单纯保存case的输入参数和输出参数。
如下图示意，只关心mock对象(可以是内部或者第三方的接口)的方法queryPersonList，在不同的输入参数，响应不同的返回参数。

以下示例图是更直观的影响，图中是针对不同入参的返回，可以随意编写cese。

具体如何使用，以下是配置介绍。再后面，有简单的技术原理介绍和技术栈列表。
需要依赖pmock-agent.jar包和case配置
1首先需要本地配置case和初始化
①在自己工程下的测试(test)目录下资源(resources)目录，添加pmock文件夹。

②pmock文件下有initConfig.properties文件，里面的属性loadSource=local，表示告诉pmock从本地硬盘也就是caseConfig目录下读取case文件；如果loadSource=net，表示告诉pmock从pmockserver中心服务器，拉取case配置。
③caseConfig下，每个被mock的类，可以由你创建一个groovy脚本文件，并且根据测试需要，创建mock方法，方法内是不同的case数据，也就是一堆if else。以下是详细示意图。如果拿不准自己脚本写的是否有问题，可以在main函数里进行编写测试。

2那么mock是如何执行这些case？
①首先是无侵入式的mock，通过-javaagent:realpath\pmock-agent.jar进行配置。主要适用于被mock的对象是类，不是接口。
idea里的配置示意图。至于eclipse、tomcat如何设置javaagent可以自行解决。




前面提过spring的单元测试，可以无缝使用pmock。但我们做真正的单元测试，是不会启动非常耗时的spring容器的。以下图示意，这时注销头两行的spring启动，测试类=null需要制造测试类对象，这时加上javaagent就可以正常运行了(文章最后，我会演示如何不用注销也不会启动spring容器的)

②接口的mock创建。
如果被mock的对象是接口，是不能javaagent的，需要硬编码(但算不上侵入，比如上图那样显式声明对象而已)。很简洁，最大兼容了其他mock框架的函数式编程风格，且非常灵活。

mockTarget、mockOject、mockField、target让mock一目了然，可以连续mock多个对象。注意：mockTarget和mockOject位置可以互换，但mockOject和mockField最好成对出现，且每对里的mockOject在mockField前面；或者可以类似这样：

另外：当然如果觉得javaagent麻烦，也可以对类进行mock。
mockObject(PersonBusinessDao.class)换成
mockObject(PersonBusinessDaoImpl.class)就好。
注意：mock接口对象，就要创建接口名的groovy文件case，mock类对象，就要创建类名的groovy文件case。
③继续看不同的mock创建风格(这个示例可以直接看代码)。
红框里极简式mock风格，完毕后，被测试类的实例可以继续使用。

如果不想使用函数式风格，可以继续用传统严肃的风格，图中两种。

注意：直接使用方法，是因为类被静态引入
import static com.jd.jr.pmock.agent.Pmock.*; 

四、合
更多示例可以参考源码。
这章讲讲产品实现的技术栈和原理。
里面主要用到了javassist、fastjson、groovy。查看源码的pmock-agent工程，只依赖这3个。
1、接口mock对象的产生，主要原理就是进行代理。javassist进行接口或者类的代理。另外完全无侵入式通过javaagent实现，里面主要对需要mock的类(接口不行)进行方法植入代码。javaagent的思路主要参考了京东金融apm产品sgm的实现思路。
2、fastjson方便快速序列化成对象，比gsoon好用。
3、groovy用来做case编写。使用groovy是因为白条第一版风控规则就是动态执行groovy脚本，也因为对spock框架的惊艳，groovy脚本学些成本非常低。注意:如果执行groovy脚本里main测试好使，执行mock却不好使，记得按照java风格加标点符号就可以了。
遇到的坑：
使用4天时间开发，一半时间花在了javassist的代理实现上；javassist下的类，进行代理操作，会擦掉泛型，没法使用，不断试版本也不行。最后逛官网文档，发现javassist.util.proxy下的ProxyObject很好使，操作简单，比jdkproxy代理接口更简洁。可以看源码JavassistHelper实现了多种代理。一开始就应该对接口进行jdkproxy代理，对类使用javassist植入方法代码的代理方式，可能速度更快点。对类使用javassist植入方法代码的代理方式，已经实现，但是破坏了加载器的双亲委托机制，怕有潜在风险。也可以使用别的如cglib进行代理，可以更方便点。
javassist文档:
http://jboss-javassist.github.io/javassist/html/overview-summary.html

遗留问题:
从网络读取脚本case没有实现，但预留了扩展接口。需要开发一个pmockserver。这样测试同学也可以方便介入。

五、番外
1、上面说的如何将spring和pmock很好的结合起来。
如图，在setUp里，进行开关配置判断，如果走spring测试，通过编码启动spring容器，不是注解方式。

2、为了真实验证rpc接口，类似http请求，做了PlayRpc接口示例，并使用了jdkproxy进行代理，并且可以通过spring配置注入。可以看看jdkproxy的接口代理实现，和javassist的ProxyObject对比下，确实麻烦些。
3、前文提到，经常有同学直接加载整个spring容器，非常耗时，如果真要启动spring容器，可以精简启动的xml配置。ScanDependencyBeanUtil.java这是我之前写插件，扫描被测试类要依赖的注入对象，将依赖的注入单独配置xml，通过上图ClassPathXmlApplicationContext进行变动启动spring容器。这个插件也可以用来检测被测试类的简洁性，如果依赖东西太多，可以考虑重构。
