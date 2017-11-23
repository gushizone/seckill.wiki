# SSM框架开发

- 框架易于使用和轻量级
- 低代码侵入性
- 成熟的社区和用户群


## 1. 新建项目和依赖管理

- 使用IDEA新建Maven项目，参考[开发环境部署](https://github.com/gushizone/MyNotes/raw/master/%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2.docx)
  - [修改web.xml](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/webapp/WEB-INF/web.xml#L2-L6)，替换文件头，web-app2.3版本默认将EL关闭，所以替换为2.4版本以上。
  - 完善项目目录
- 依赖管理
  - 配置pom.xml，[SSM依赖解析](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/pom.xml#L17-L136)

## 2. 数据库设计和编码

- 设计表与表结构

## 3. DAO设计编码

- Entity(实体)和DAO接口(只写接口不写实现)编码。

- 基于Mybatis实现DAO编程

  - [mybatis全局配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/resources/mybatis-config.xml#L1-L21)
  - [mapper配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/resources/mapper/SeckillDao.xml#L1-L46)

- 将Mybatis与Spring整合

  - [@param 注解](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/java/org/seckill/dao/SeckillDao.java#L32-L39)

  - [spring-dao配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/resources/spring/spring-dao.xml#L1-L62)

    > 3)配置sqlSessionFactory对象
    >
    > 4)利用mapper动态实现dao接口，注入到spring容器中

  - [jdbc属性文件](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/resources/jdbc.properties#L1-L4)

## 4. Service设计编码

- **Service及其相关类的实现**

  - Service，使用者角度设计业务接口和实现

    > 1)方法定义粒性	2)参数	3)返回类型（return entity/dto/异常/...）

  - DTO，数据传输对象

    > entity封装业务，dto关注web和service之间数据传递

  - Exception，存放业务允许的异常。

    > 运行期异常不用手动try/catch
    >
    > spring声明式事务直接收运行期异常（自动回滚）

  - Eunms，存放常量数据字典

- **Spring托管Service依赖**

  > 依赖关系：Service->DAO->SqlSessionFactory->DataSource

  [serviceImpl注解配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/java/org/seckill/service/impl/SeckillServiceImpl.java#L32-L142)

  - > 1)DI: @Service注解,@Autowired(Dao)
    >
    > 2)声明式事务: @Transactional

  - [spring-service配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/resources/spring/spring-service.xml#L1-L27)

    > 1)注解扫描: @Service，@Autowired
    >
    > 2)配置事务管理器
    >
    > 3)配置基于注解的声明式事务扫描:@Transactional

## 5. Web设计编码

- Restful接口设计

  - Restful规范

    > GET: 查询；POST: 添加和修改；PUT: 修改；DELETE: 删除。

  - URL设计

    > /模块/资源/{标示}/集合/...

- **整合配置Spring MVC**

  - [DispatcherServlet配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/webapp/WEB-INF/web.xml#L11-L31) ,  `web.xml`

  - [spring-web配置](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/resources/spring/spring-web.xml#L13-L39)

    > 1)开启SpringMVC注解模式
    >
    > 2)静态资源默认servlet配置
    >
    > 3)ViewResolver配置
    >
    > 4)注解扫描: @Controller

  - [Controller编写](https://github.com/gushizone/seckill/blob/3380c359147ca8b39f0c1f4e47fe7e66bace4cff/src/main/java/org/seckill/web/SeckillController.java#L24-L119)

    > 1)DI: @Controller注解,@Autowired(Service)
    >
    > 2)@RequestMapping(实现Restful接口)
    >
    > 3)请求方式限制
    >
    > 4)参数绑定
    >
    > - 路径参数
    >   - cookie：@CookieValue(value = "killPhone", required = false) Long phone
    > - @ResponseBody    produces = {"application/json;charset=UTF-8"}
    >
    > 5)返回json数据
    >
    > 6)ModelAndView=model+view
    >
    > 7)请求重定向（redirect）和转发（forward）

  - Bootstrap

    > 1)[HTML模板](http://www.runoob.com/bootstrap/bootstrap-environment-setup.html)

  - [jQuery](https://github.com/gushizone/seckill/blob/master/src/main/webapp/resources/script/seckill.js)

    > 1)countdown倒计时插件
    >
    > 2)cookie操作插件
    >
    > 3)Ajax