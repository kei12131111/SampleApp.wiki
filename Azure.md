# Azure

## VM構築

* JDK
  * https://docs.microsoft.com/ja-jp/java/openjdk/download

```
sudo rpm -Uvh https://packages.microsoft.com/config/centos/7/packages-microsoft-prod.rpm
sudo yum install msopenjdk-11
```

* Tomcat
  * https://qiita.com/taumax/items/11a3e67c265b6ba71838

```
useradd -s /sbin/nologin tomcat
curl -O http://ftp.riken.jp/net/apache/tomcat/tomcat-9/v9.0.55/bin/apache-tomcat-9.0.55.tar.gz
```

## Citus

### メリット
* 従来のデータベースよりも多くのデータを保持することができる
* ワーカー CPU を並列で使用してクエリを実行できる場合も多くある


* Hyperscale（Citus）では、分散テーブルのシャード間でデータ定義の変更も自動的に適用される
  * つまり、alter tableのようなコマンドも並列で実行される
* 同じIDでシャード化したものは同じデータベースノードに配置される
* ワーカー ノード間の一意性制約または参照整合性を相互参照しない
* 類似した列の値による分散→コロケーションという

* テーブル
  * 分散またはシャード化されたテーブル (パフォーマンスと並列処理のための拡張を支援する目的で分散されます)
    * 必ず必要というわけではないが、作っておいたほうよい？？
  * 参照テーブル (すべてのノードにレプリケートされます。分散テーブルとの結合を可能にする。一般的に、国や製品カテゴリのような小さなテーブルに使用される。)
  * ローカル テーブル (コーディネータ・ノードに存在するテーブル。多くの場合、内部管理テーブルとして使用)

* ノード
  * コーディネータノード
    * メタデータテーブルでワーカや分散データを追跡
  * ワーカノード

### シャード
* 各行を分ける論理グループのこと
* 分散テーブルを作成することで。32個のシャードができる
* シャードは、ストレージの特定のワーカノードに割り当てられる→シャード配置という


* Tierによる違い
  * Standard Tier
    * テーブルシャードはワーカー上に作成
  * Basic Tier
    * シャードはすべてコーディネータノードに格納