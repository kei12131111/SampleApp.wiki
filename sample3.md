

```


Invoke-WebRequest -OutFile openapi-generator-cli.jar https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/5.1.0/openapi-generator-cli-5.1.0.jar


4.4.3.2

生成物の確認

下記、誤記の修正をお願いします。

誤)
jmeter_petstoreディレクトリ配下にJMmeterのソースコードが生成される。

正)

jmeterディレクトリ配下にJMeterのソースコードが生成される。


4.4.3.3

コマンド実行

定義ファイルとしてUser-3.0.yamlを指定していますが
petstore.yamlではないでしょうか。



4.4.3.3

生成物の確認

「java_petstoreディレクトリ配下にSpringのソースコードが生成される。」
・bashディレクトリ配下に作成されると思われます。
・Springのソースコードではなく、bashのシェルスクリプトのソースコードだと思われます。


4.5.3 

curl http://127.0.0.1:3102/4010

ポートは4010を利用していると想定しますが、
上記コマンドでは3102を利用しています。
本内容が正しいかを今一度確認をお願いします。


4.6.3

「(4) ブラウザをリロードして再アクセスすると、格納した任意のOpenAPI定義ファイルが表示される。」ですが
Swagger UI上で/spec/openapi.yamlを指定する旨を記載した方が良いと思いました。
```
