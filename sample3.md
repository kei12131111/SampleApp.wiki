

```

  |   |   |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | --
項番 | プロジェクト名 | 分類 | 部品名 | 対象クラス | 詳細 | 対応要否 |   |  
1 | terasoluna-gfw-common | 例外ハンドリング | 例外クラス | org.terasoluna.gfw.common.exception.BusinessException | ビジネス例外 |   |   |  
  |   |   |   | org.terasoluna.gfw.common.exception.ResourceNotFoundException |   |   |   |  
  |   |   |   | org.terasoluna.gfw.common.exception.SystemException | システム例外 |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
8 | terasoluna-gfw-common | 例外ハンドリング | 例外ロガー | org.terasoluna.gfw.common.exception.ExceptionLogger | 例外のログ出力を行うロガークラス |   |   |  
  |   |   |   | org.terasoluna.gfw.common.exception.ExceptionLogger.Monitoring | 監視用ロガー |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
16 | terasoluna-gfw-common | 例外ハンドリング | 例外コード | org.terasoluna.gfw.common.exception.SimpleMappingExceptionCodeResolver |   |   |   |  
  |   |   |   | org.terasoluna.gfw.common.message.ResultMessages | ControllerでResultMessagesを生成して画面に渡し、結果メッセージを表示するために使う。 |   |   |  
  |   |   |   | org.terasoluna.gfw.common.message.ResultMessageType | ControllerでResultMessagesを生成して画面に渡し、結果メッセージを表示するために使う。 |   |   |  
  |   |   |   |   |   |   |   |  
20 | terasoluna-gfw-common | 例外ハンドリング | 例外ログ出力インターセプタ | org.terasoluna.gfw.common.exception.ResultMessagesLoggingInterceptor | 結果メッセージを保持している例外が発生したことを記録するインタセプタ。ResultMessagesNotificationExceptionのサブ例外(BusinessException/ResourceNotFoundException)が発生した場合のみ、ログを出力するクラス |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
23 | terasoluna-gfw-common | システム時刻 | システム時刻ファクトリ |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
27 | terasoluna-gfw-common | コードリスト | コードリスト | org.terasoluna.gfw.common.codelist.ExistInCodeList | 値がコードリストに含まれているかどうかを検証する。 |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
30 | terasoluna-gfw-common | データベースアクセス（共通編） | クエリエスケープ | org.terasoluna.gfw.common.query.QueryEscapeUtils |   |   |   |  
  |   |   |   | org.terasoluna.gfw.common.query.LikeConditionEscape |   |   |   |  
  |   |   |   |   |   |   |   |  
33 | terasoluna-gfw-common | データベースアクセス（共通編） | シーケンサ | org.terasoluna.gfw.common.sequencer.Sequencer | 次のシーケンス値を取得するメソッド(getNext)とシーケンスの現在値を返却するメソッド(getCurrent)を定義しているインタフェース。 |   |   |  
  |   |   |   | org.terasoluna.gfw.common.sequencer.JdbcSequencer | Sequencer   インタフェースのJDBC用の実装クラス。 |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
37 | terasoluna-gfw-string | 文字列処理 | 半角全角変換 |   |   |   |   |  
38 | terasoluna-gfw-codepoints | 文字列処理 | コードポイントチェック |   |   |   |   |  
39 | terasoluna-gfw-codepoints | 入力チェック | コードポイントチェック用Bean   Validation制約アノテーション | org.terasoluna.gfw.common.codepoints.ConsistOf | チェック対象の文字列が指定したコードポイント集合に全て含まれるかどうかを検証する。 |   |   |  
40 | terasoluna-gfw-validator | 入力チェック | バイト長チェック用Bean   Validation制約アノテーション | org.terasoluna.gfw.common.validator.constraints.ByteMin | 値のバイト長が最小値以上であることを検証する。 |   |   |  
  | terasoluna-gfw-validator | 入力チェック | バイト長チェック用Bean   Validation制約アノテーション | org.terasoluna.gfw.common.validator.constraints.ByteMax | 値のバイト長が最大値以下であることを検証する。 |   |   |  
  | terasoluna-gfw-validator | 入力チェック | バイト長チェック用Bean   Validation制約アノテーション | org.terasoluna.gfw.common.validator.constraints.ByteSize | 値のバイト長が最小値と最大値の範囲内であることを検証する。 |   |   |  
43 | terasoluna-gfw-validator | 入力チェック | プロパティ値比較チェック用Bean   Validation制約アノテーション | org.terasoluna.gfw.common.validator.constraints.Compare | 指定したプロパティの値の比較結果が正しいことを検証する。 |   |   |  
  | terasoluna-gfw-validator | 入力チェック | プロパティ値比較チェック用Bean   Validation制約アノテーション | org.terasoluna.gfw.common.validator.constraints.Compare.Operator |   |   |   |  
  |   |   |   | org.terasoluna.gfw.common.validator.constraints.Compare.Node |   |   |   |  
46 | terasoluna-gfw-jodatime | システム時刻 | Joda   Time用システム時刻ファクトリ |   |   |   |   |  
47 | terasoluna-gfw-web | 二重送信防止 | トランザクショントークンチェック | org.terasoluna.gfw.web.token.transaction.TransactionTokenInterceptor | トランザクショントークンのネームスペース化     トランザクションの開始     トランザクション内のトークン値チェック     トランザクションの終了 | 要 |   |  
  |   |   |   | org.terasoluna.gfw.web.token.transaction.TransactionTokenRequestDataValueProcessor | トランザクショントークンのネームスペース化     トランザクションの開始     トランザクション内のトークン値チェック     トランザクションの終了 |   |   |  
49 | terasoluna-gfw-web | 例外ハンドリング | 例外ハンドラ | org.terasoluna.gfw.web.exception.SystemExceptionResolver | サーブレット単位でハンドリングする場合 |   |   |  
  | terasoluna-gfw-web | 例外ハンドリング | 例外ハンドラ | org.terasoluna.gfw.web.exception.ExceptionLoggingFilter | ハンドリングされていない例外が発生したことを記録するサーブレットフィルタ |   |   |  
51 | terasoluna-gfw-web | 例外ハンドリング | 例外ログ出力インターセプタ | org.terasoluna.gfw.web.exception.HandlerExceptionResolverLoggingInterceptor | 例外ハンドリングすることを記録するインタセプタ。ユースケースごとの例外ハンドリングする際に使う |   |   |  
52 | terasoluna-gfw-web | コードリスト | コードリスト埋込インターセプタ | org.terasoluna.gfw.web.codelist.CodeListInterceptor | コードリストのBeanをリクエスト属性として登録する |   |   |  
53 | terasoluna-gfw-web | ファイルダウンロード | 汎用ダウンロードView | org.terasoluna.gfw.web.download.AbstractFileDownloadView | 任意のファイルをダウンロードするために使用する抽象クラスである。     PDFやExcel形式以外のファイルをレンダリングする際に、本クラスをサブクラスに定義する。 |   |   |  
54 | terasoluna-gfw-web | ロギング | トラッキングID格納用サーブレットフィルタ | org.terasoluna.gfw.web.logging.TraceLoggingInterceptor | Spring   MVCのControllerのハンドラメソッドの処理時間を、Controllerのハンドラメソッド実行後に、TRACEログで出力する |   |   |  
55 | terasoluna-gfw-web | ロギング | 汎用MDC格納用サーブレットフィルタ | org.terasoluna.gfw.web.logging.mdc.XTrackMDCPutFilter | リクエスト毎のユニークキーを生成し、MDCに追加する |   |   |  
56 | terasoluna-gfw-web | ロギング | MDCクリア用サーブレットフィルタ |   |   |   |   |  
57 | terasoluna-gfw-web-jsp | 二重送信防止 | トランザクショントークン出力用のJSPタグ |   |   |   |   |  
58 | terasoluna-gfw-web-jsp | ページネーション | ページネーションリンク表示用のJSPタグ |   |   |   |   |  
59 | terasoluna-gfw-web-jsp | メッセージ管理 | 結果メッセージ表示用のJSPタグ | <t:messagesPanel> |   |   |   |  
60 | terasoluna-gfw-web-jsp | EL   Functions | XSS対策用EL関数 |   |   |   |   |  
61 | terasoluna-gfw-web-jsp | EL   Functions | URL用EL関数 |   |   |   |   |  
62 | terasoluna-gfw-web-jsp | EL   Functions | DOM変換用EL関数 |   |   |   |   |  
63 | terasoluna-gfw-web-jsp | EL   Functions | ユーティリティEL関数 |   |   |   |   |  
64 | terasoluna-gfw-security-web | ロギング | 認証ユーザ名格納用サーブレットフィルタ |   |   |   |   |  
  |   |   |   | org.terasoluna.gfw.web.mvc.support.CompositeRequestDataValueProcessor |   |   |   |  
  |   |   |   | org.terasoluna.gfw.web.logging.HttpSessionEventLoggingListener | 共通ライブラリでは、HTTPセッションの生成・破棄・属性追加のタイミングで、DEBUGログを出力するリスナー |   |   |  



</body>

</html>








```