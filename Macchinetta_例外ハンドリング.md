# Macchinetta_例外ハンドリング

### ビジネス例外
#### ユースケースの一部
* BusinessExceptionを継承する
* try-catch

##### ログ出力
* Serviceで発生したBusinessException/ResourceNotFoundExceptionをResultMessagesLoggingInterceptorが補足してログ出力

#### ユースケースの最初から
* optimisticlockingfailureexception等
* @ExceptionHandlerを利用する。サーブレット単位でやりたい場合は@ControllerAdvice？



##### ログ出力
* HandlerExceptionResolverによって、例外ハンドリングすることを記録するインタセプタ(org.terasoluna.gfw.web.exception.HandlerExceptionResolverLoggingInterceptor)を使用して、出力する。

### 正常稼働時に発生するライブラリ例外
* @ExceptionHandler
* 排他ロックとか
* ユースケースの最初からやり直しさせるっぽい

### システム例外
* SystemExceptionを継承。IOExceptionとかも。Serviceクラスでthrowしないといけないっぽい。
* ユーザにはどうしようもないようなエラー
  * 外部システム閉塞中
  * DBのマスタ情報なし
  * ファイル操作エラー(IOException)
* ~~try-catchもしくは@ExceptionHandler~~ 、 HandlerExceptionResolver

#### ログ出力
HandlerExceptionResolverLoggingInterceptor


### 予期しないシステム例外
* ヌルぽやDBサーバダウン
* try-catchしない。おそらくはHandlerExceptionResolver ~~とerror-page~~ で対応

### 致命的なエラー
* java.lang.Error及びそのサブクラスや、java.lang.Throwable
* おそらくはerror-pageで対応

#### ログ出力
* org.terasoluna.gfw.web.exception.ExceptionLoggingFilterを使用して出力

### リクエスト不正時に発生するフレームワーク例外
* POSTしか許容していないのにGET
* @PathVariable アノテーションを使ってURIから値を抽出する際に、URIから値を抽出できなかった
* ~~おそらくはHandlerExceptionResolverで対応。~~ error-pageで対応
* Controllerの内部処理まで動いていない(前段のDispatcher servletで対応)ことにより、error-pageで対応するはず。
* DefaultHandlerExceptionResolvergはhttp statusで判断するので、error-page→error-codeで対応するっぽい

### プレゼンテーション層(JSPなど)で、例外が発生したことを通知する場合
error-pageで対応

## HandlerExceptionResolverの役割
* @ExceptionHandlerを使えるようにする？
* @ResponseStatusが付与されている例外をハンドリングできる？
* Spring MVC内で発生するフレームワーク例外を、ハンドリングできる？
* SystemExceptionResolverも使えるのか？HandlerExceptionResolverでハンドリングされない例外をハンドリングするやつっぽいが