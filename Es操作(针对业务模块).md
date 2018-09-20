1.  {+业务结构一定要预先定义好，注意、注意+}

2.  业务模块POM中添加如下dependency

    ```pom
	<dependency>
            <groupId>org.springframework.data</groupId>
            <artifactId>spring-data-elasticsearch</artifactId>
            <version>2.1.1.RELEASE</version>
        </dependency>
    ```
 
3.  业务结构
   *  建议为存到ES中的每种数据类型，建立不同的结构

4. 使用示例
  *  实现的功能为列表、分页
  *  接口继承

    ```java

    	package com.bizvane.controlplatserviceimpl.es;

		import com.bizvane.controlplatservice.models.CtrlAccountModel;
		import com.bizvane.controlplatservice.models.UserInfo;
		import com.bizvane.utils.esutils.EsTemplateService;
		import com.bizvane.utils.mongoutils.MongoTemplateService;

		/**
		* @author Micro
		* @Title: 账号操作
		* @Package com.bizvane.controlplatserviceimpl.es
		* @Description: 用户信息在ES中的操作
		* @date 2018/7/23 16:20
		*/
		public interface CtrlAccountESRepository extends EsTemplateService<CtrlAccountModel, Long> {
		}
    ```
  *  业务使用

	``` java

	     @Autowired
             private CtrlAccountESRepository ctrlAccountESRepository;
	```

      ```java
	   
              CtrlAccountModel ctrlAccountModel = null;
              ctrlAccountModel = ctrlAccountESRepository.findById(ctrlaccountid).orElse(new CtrlAccountModel());
              return new ResponseData<CtrlAccountModel>("提示消息", ctrlAccountModel);
      ```
5. 说明
  * 目前ES针对会员模块，其它模块如果涉及到ES，需要先沟通下，因为涉及到存储、索引，甚至同步