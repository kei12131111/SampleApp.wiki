

```
								
								
項番	プロジェクト名	分類	部品名	対象クラス	詳細	対応要否		
1	terasoluna-gfw-common	例外ハンドリング	例外クラス	org.terasoluna.gfw.common.exception.BusinessException	ビジネス例外			
				org.terasoluna.gfw.common.exception.ResourceNotFoundException				
				org.terasoluna.gfw.common.exception.SystemException	システム例外			
								
								
								
								
8	terasoluna-gfw-common	例外ハンドリング	例外ロガー	org.terasoluna.gfw.common.exception.ExceptionLogger	例外のログ出力を行うロガークラス			
				org.terasoluna.gfw.common.exception.ExceptionLogger.Monitoring	監視用ロガー			
								
								
								
								
								
								
16	terasoluna-gfw-common	例外ハンドリング	例外コード	org.terasoluna.gfw.common.exception.SimpleMappingExceptionCodeResolver				
				org.terasoluna.gfw.common.message.ResultMessages	ControllerでResultMessagesを生成して画面に渡し、結果メッセージを表示するために使う。			
				org.terasoluna.gfw.common.message.ResultMessageType	ControllerでResultMessagesを生成して画面に渡し、結果メッセージを表示するために使う。			
								
20	terasoluna-gfw-common	例外ハンドリング	例外ログ出力インターセプタ	org.terasoluna.gfw.common.exception.ResultMessagesLoggingInterceptor	結果メッセージを保持している例外が発生したことを記録するインタセプタ。ResultMessagesNotificationExceptionのサブ例外(BusinessException/ResourceNotFoundException)が発生した場合のみ、ログを出力するクラス			
								
								
23	terasoluna-gfw-common	システム時刻	システム時刻ファクトリ	org.terasoluna.gfw.common.date.ClassicDateFactory	Javaから提供されている以下のクラスのインスタンスをシステム時刻として取得するためのインタフェース			
				org.terasoluna.gfw.common.date.jodatime.JodaTimeDateTimeFactory	Joda Timeから提供されている以下のクラスのインスタンスをシステム時刻として取得するためのインタフェース			
				org.terasoluna.gfw.common.date.jodatime.JodaTimeDateFactory	ClassicDateFactoryと JodaTimeDateTimeFactoryを継承したインタフェース			
				org.terasoluna.gfw.common.date.DateFactory	JodaTimeDateFactoryを継承したインタフェース(非推奨)			
				org.terasoluna.gfw.common.date.DefaultDateFactory	非推奨			
				org.terasoluna.gfw.common.date.JdbcFixedDateFactory	非推奨			
				org.terasoluna.gfw.common.date.JdbcAdjustedDateFactory	非推奨			
				org.terasoluna.gfw.common.date.DefaultClassicDateFactory	ClassicDateFactoryの実装クラス			
				org.terasoluna.gfw.common.date.jodatime.DefaultJodaTimeDateFactory	アプリケーションサーバーのシステム時刻を返却する。			
				org.terasoluna.gfw.common.date.jodatime.JdbcFixedJodaTimeDateFactory	DBに登録した固定の時刻を返却する。			
				org.terasoluna.gfw.common.date.jodatime.JdbcAdjustedJodaTimeDateFactory	アプリケーションサーバーのシステム時刻にDBに登録した差分(ミリ秒)を加算した時刻を返却する。			
34	terasoluna-gfw-common	コードリスト	コードリスト	org.terasoluna.gfw.common.codelist.ExistInCodeList	値がコードリストに含まれているかどうかを検証する。			
								
								
37	terasoluna-gfw-common	データベースアクセス（共通編）	クエリエスケープ	org.terasoluna.gfw.common.query.QueryEscapeUtils				
				org.terasoluna.gfw.common.query.LikeConditionEscape				
								
40	terasoluna-gfw-common	データベースアクセス（共通編）	シーケンサ	org.terasoluna.gfw.common.sequencer.Sequencer	次のシーケンス値を取得するメソッド(getNext)とシーケンスの現在値を返却するメソッド(getCurrent)を定義しているインタフェース。			
				org.terasoluna.gfw.common.sequencer.JdbcSequencer	Sequencer インタフェースのJDBC用の実装クラス。			
								
								
44	terasoluna-gfw-string	文字列処理	半角全角変換	org.terasoluna.gfw.common.fullhalf.FullHalfConverter	全角文字と半角文字の変換			
				org.terasoluna.gfw.common.fullhalf.FullHalfPair	変換対象にしたい全角文字と半角文字のペア定義			
				org.terasoluna.gfw.common.fullhalf.DefaultFullHalf				
				org.terasoluna.gfw.common.fullhalf.FullHalfPairsBuilder	FullHalfPairsのBuilder			
				org.terasoluna.gfw.common.fullhalf.FullHalfPairs	全角文字と半角文字のペア定義のセットを表現			
49	terasoluna-gfw-codepoints	文字列処理	コードポイントチェック	org.terasoluna.gfw.common.codepoints.CodePoints	コードポイント集合を表現するクラス			
				org.terasoluna.gfw.common.codepoints.catalog.ASCIIPrintableChars	Ascii印字可能文字のコードポイント集合クラス			
				org.terasoluna.gfw.common.codepoints.catalog.ASCIIControlChars	Ascii制御文字の集合。			
				org.terasoluna.gfw.common.codepoints.catalog.CRLF	改行コードの集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0201_Katakana	JIS X 0201 のカタカナの集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0201_LatinLetters	JIS X 0201 のLatin文字の集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_SpecialChars	JIS X 0208 の1-2区：特殊文字の集合			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_LatinLetters	JIS X 0208 の3区：英数字の集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_Hiragana	JIS X 0208 の4区：ひらがなの集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_Katakana	JIS X 0208 の5区：カタカナの集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_GreekLetters	JIS X 0208 の6区：ギリシア文字の集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_CyrillicLetters	JIS X 0208 の7区：キリル文字の集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_BoxDrawingChars	JIS X 0208 の8区：罫線素片の集合。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0208_Kanji	JIS X 208で規定される漢字6355字。			
				org.terasoluna.gfw.common.codepoints.catalog.JIS_X_0213_Kanji	JIS X 0213:2004で規定される漢字10050字。			
64	terasoluna-gfw-codepoints	入力チェック	コードポイントチェック用Bean Validation制約アノテーション	org.terasoluna.gfw.common.codepoints.ConsistOf	チェック対象の文字列が指定したコードポイント集合に全て含まれるかどうかを検証する。			
65	terasoluna-gfw-validator	入力チェック	バイト長チェック用Bean Validation制約アノテーション	org.terasoluna.gfw.common.validator.constraints.ByteMin	値のバイト長が最小値以上であることを検証する。			
	terasoluna-gfw-validator	入力チェック	バイト長チェック用Bean Validation制約アノテーション	org.terasoluna.gfw.common.validator.constraints.ByteMax	値のバイト長が最大値以下であることを検証する。			
	terasoluna-gfw-validator	入力チェック	バイト長チェック用Bean Validation制約アノテーション	org.terasoluna.gfw.common.validator.constraints.ByteSize	値のバイト長が最小値と最大値の範囲内であることを検証する。			
68	terasoluna-gfw-validator	入力チェック	プロパティ値比較チェック用Bean Validation制約アノテーション	org.terasoluna.gfw.common.validator.constraints.Compare	指定したプロパティの値の比較結果が正しいことを検証する。			
	terasoluna-gfw-validator	入力チェック	プロパティ値比較チェック用Bean Validation制約アノテーション	org.terasoluna.gfw.common.validator.constraints.Compare.Operator				
				org.terasoluna.gfw.common.validator.constraints.Compare.Node				
71	terasoluna-gfw-jodatime	システム時刻	Joda Time用システム時刻ファクトリ					
72	terasoluna-gfw-web	二重送信防止	トランザクショントークンチェック	org.terasoluna.gfw.web.token.transaction.TransactionTokenInterceptor	"トランザクショントークンのネームスペース化
トランザクションの開始
トランザクション内のトークン値チェック
トランザクションの終了"	要		
				org.terasoluna.gfw.web.token.transaction.TransactionTokenRequestDataValueProcessor	"トランザクショントークンのネームスペース化
トランザクションの開始
トランザクション内のトークン値チェック
トランザクションの終了"			
74	terasoluna-gfw-web	例外ハンドリング	例外ハンドラ	org.terasoluna.gfw.web.exception.SystemExceptionResolver	サーブレット単位でハンドリングする場合			
	terasoluna-gfw-web	例外ハンドリング	例外ハンドラ	org.terasoluna.gfw.web.exception.ExceptionLoggingFilter	ハンドリングされていない例外が発生したことを記録するサーブレットフィルタ			
76	terasoluna-gfw-web	例外ハンドリング	例外ログ出力インターセプタ	org.terasoluna.gfw.web.exception.HandlerExceptionResolverLoggingInterceptor	例外ハンドリングすることを記録するインタセプタ。ユースケースごとの例外ハンドリングする際に使う			
77	terasoluna-gfw-web	コードリスト	コードリスト埋込インターセプタ	org.terasoluna.gfw.web.codelist.CodeListInterceptor	コードリストのBeanをリクエスト属性として登録する			
78	terasoluna-gfw-web	ファイルダウンロード	汎用ダウンロードView	org.terasoluna.gfw.web.download.AbstractFileDownloadView	"任意のファイルをダウンロードするために使用する抽象クラスである。
PDFやExcel形式以外のファイルをレンダリングする際に、本クラスをサブクラスに定義する。"			
79	terasoluna-gfw-web	ロギング	トラッキングID格納用サーブレットフィルタ	org.terasoluna.gfw.web.logging.TraceLoggingInterceptor	Spring MVCのControllerのハンドラメソッドの処理時間を、Controllerのハンドラメソッド実行後に、TRACEログで出力する			
80	terasoluna-gfw-web	ロギング	汎用MDC格納用サーブレットフィルタ	org.terasoluna.gfw.web.logging.mdc.XTrackMDCPutFilter	リクエスト毎のユニークキーを生成し、MDCに追加する			
				org.terasoluna.gfw.web.logging.mdc.AbstractMDCPutFilter	FilterでMDCへ値の追加・削除するためのベースクラス			
								
83	terasoluna-gfw-web	ロギング	MDCクリア用サーブレットフィルタ	org.terasoluna.gfw.web.logging.mdc.MDCClearFilter	MDCの内容をクリアする			
84	terasoluna-gfw-web-jsp	二重送信防止	トランザクショントークン出力用のJSPタグ					
85	terasoluna-gfw-web-jsp	ページネーション	ページネーションリンク表示用のJSPタグ					
86	terasoluna-gfw-web-jsp	メッセージ管理	結果メッセージ表示用のJSPタグ	<t:messagesPanel>				
87	terasoluna-gfw-web-jsp	EL Functions	XSS対策用EL関数					
88	terasoluna-gfw-web-jsp	EL Functions	URL用EL関数					
89	terasoluna-gfw-web-jsp	EL Functions	DOM変換用EL関数					
90	terasoluna-gfw-web-jsp	EL Functions	ユーティリティEL関数					
91	terasoluna-gfw-security-web	ロギング	認証ユーザ名格納用サーブレットフィルタ	org.terasoluna.gfw.security.web.logging.UserIdMDCPutFilter	Spring Securityの認証ユーザ名をMDCに設定する			
				org.terasoluna.gfw.web.mvc.support.CompositeRequestDataValueProcessor	CSRFトークン			
				org.springframework.web.servlet.support.RequestDataValueProcessor	CSRFトークン			
				org.terasoluna.gfw.web.logging.HttpSessionEventLoggingListener	共通ライブラリでは、HTTPセッションの生成・破棄・属性追加のタイミングで、DEBUGログを出力するリスナー			
								
								


```