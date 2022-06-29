
```
mvn archetype:generate -B^
 -DarchetypeGroupId=com.github.macchinetta.blank^
 -DarchetypeArtifactId=macchinetta-web-blank-noorm-thymeleaf-archetype^
 -DarchetypeVersion=1.5.2.RELEASE^
 -DgroupId=com.example.todo152log^
 -DartifactId=todo152log^
 -Dversion=1.0.0-SNAPSHOT

commons-logging-1.2.jar
　commons-beanutilsに依存

jcl-over-slf4j-1.7.32.jar
　Commons LoggingのAPIを実装したブリッジライブラリ
　dozer-coreに依存

logback-classic-1.2.7.jar

logback-core-1.2.7.jar
　logback-classicの推移的な依存関係の解決
　
slf4j-api-1.7.32.jar
　logback-classicの推移的な依存関係の解決
　spring-data-commonsに依存
　dozer-coreに依存
　thymeleafに依存

spring-jcl-5.3.18.jar
　Commons LoggingのAPIを実装したブリッジライブラリ
　Spring5系
　
　
　

1.8.1-----------------------------------------
logback-classic-1.2.7.jar
　logback-core-1.2.7.jar
　slf4j-api-1.7.32.jar

commons-beanutils-1.9.4.jar
　commons-logging-1.2.jar
　

dozer-core-6.5.2.jar
　jcl-over-slf4j-1.7.32.jar

spring-jcl-5.3.18.jar

--------------------------------------------


1.5.2-----------------------------------------
logback-classic-1.1.11.jar
　logback-core-1.1.11.jar
　slf4j-api-1.7.26.jar

log4jdbc-remix-0.2.7.jar

commons-beanutils-1.9.4.jar
　commons-logging-1.2.jar
　

dozer-5.5.1.jar
　jcl-over-slf4j-1.7.26.jar

--------------------------------------------







■(spring-jcl)org.apache.commons.logging.LogFactoryについて
この実装は、Commons Logging の元のプロバイダー検出をサポートしていません。
むしろ、Spring Framework クラスパスに Log4j 2.x API と SLF4J 1.7 API が存在するかどうかをチェックするだけで、
どちらも使用できない場合は java.util.logging にフォールバックします。その意味で、Log4j 2Commons Logging ブリッジと 
JCL-over-SLF4J ブリッジの代わりとして機能します。
どちらも、結果として Spring ベースのセットアップとは無関係になります（標準の Commons Logging を手動で除外する必要はありません）
この Commons Logging バリアントは、コアフレームワークおよび拡張機能でインフラストラクチャロギングの目的でのみ
使用されることを意図していることに注意してください。


アプリケーションコードでログを記録する必要がある場合は、Log4j 2.x または SLF4J または java.util.logging を直接使用することをお勧めします。
余分なブリッジなしで、Log4j 2.x または Logback（または別の SLF4J プロバイダー）をクラスパスに配置するだけで、フレームワークが選択に自動的に適応します。

https://spring.pleiades.io/spring-framework/docs/current/javadoc-api/org/apache/commons/logging/LogFactory.html





commons-loggingに依存するオプションの依存関係として
    Apache HttpClient
    Castor XML
    HtmlUnit
があり、クリーンなクラスパスに到達するために明示的な除外が必要

https://github.com/spring-projects/spring-framework/issues/19081#issuecomment-453442640




私たちの組み込みブリッジの最も重要な制限は、JCL-over-SLF4J と JCL-over-Log4J ブリッジのように、カスタム LogFactory 実装をサポートしないことです。つまり、 commons-logging.properties ファイルと META-INF/services/org.apache.commons.logging.LogFactory マニフェストがないのです。これが問題であることが判明した場合（2017年以上では可能性は極めて低いですが）、いくつかの方法があります。

    標準の commons-logging jar をクラスパスに最初に置く（コンテナ環境で強制するのは信頼性に欠けるかもしれません）。
    アプリケーションのカスタムLogFactory実装をカスタムSLF4Jバインディングに切り替える（そのようなアプリケーションは、他のライブラリのSLF4Jロギングをリダイレクトするためにすでに持っていると思われますが、その場合、いずれにしてもデフォルトでそれをピックアップし、同じランタイム結果をもたらします）。
    埋め込みブリッジでcommons-logging.propertiesとMETA-INF/services/org.apache.commons.logging.LogFactoryをサポートするように要求されています。これは十分に簡単なことですが、それが必要になる可能性は非常に低いので、私はむしろ具体的なシナリオのためにこれが提起されるのを待ちたいと思います。


https://github.com/spring-projects/spring-framework/issues/19081#issuecomment-453442665




 LogFactoryService.java
標準の Apache Commons Logging の {@code LogFactory} クラスの最小のサブクラスで、抽象的な {@code getInstance} ルックアップ・メソッドをオーバーライドします。
これは、標準の{@code commons-logging} jarが誤ってクラスパス上に存在し、標準の{@code LogFactory}クラスがそのMETA-INFサービスを発見してしまう場合に適用されます。
 この実装は単にSpringの共通の{@link Log}ファクトリーメソッドにデリゲートしています。
 https://github.com/spring-projects/spring-framework/blob/main/spring-jcl/src/main/java/org/apache/commons/logging/LogFactoryService.java

```
