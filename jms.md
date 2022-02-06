# JMS

## MacchinettaでActiveMQを使う方法

* ダウンロード
  * https://activemq.apache.org/components/classic/
  * Artemisが一応最新版っぽい
* ActiveMQ使い方
  * https://activemq.apache.org/getting-started

* JDBIの設定方法(試していない)

```
    <Resource
            name="jms/ConnectionFactory"
            auth="Container"
            type="org.apache.activemq.ActiveMQConnectionFactory"
            description="JMS Connection Factory"
            factory="org.apache.activemq.jndi.JNDIReferenceFactory"
            brokerURL="tcp://localhost:61616"
            brokerName="LocalActiveMQBroker"
            />
```

* macchietta　atrsでの使い方
  * atrs-env.xml

```

<!-- tomcatのactivemqを使う設定？を削除。これをしないと、ActiveMQが立っているときにポートかぶりでエラー -->
  <!-- 
  <bean id="brokerService" class="org.apache.activemq.broker.BrokerService" init-method="start" destroy-method="stop">
    <property name="brokerName" value="broker" />
    <property name="useJmx" value="false" />
    <property name="persistent" value="false" />
    <property name="transportConnectorURIs">
      <list>
        <value>tcp://${jms.mq.host}:${jms.mq.port}</value>
      </list>
    </property>
  </bean>
--> 

<!-- この設定変える必要ある？？ -->
  <bean id="atrsJmsConnectionFactory" class="org.apache.activemq.ActiveMQConnectionFactory">
  <!-- 
    <property name="brokerURL" value="tcp://${jms.mq.host}:${jms.mq.port}?jms.blobTransferPolicy.uploadUrl=file:/tmp" />
-->  
    <property name="brokerURL" value="tcp://${jms.mq.host}:${jms.mq.port}" />
  </bean>


```
