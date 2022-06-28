
```
@echo off
 
rem もし「file_replaced2.txt」ファイルが既に存在している場合、削除しておく
if exist mongon_replace.md del mongon_replace.md

chcp 932
rem 以下の「for」ループ内で変数を変化させるための宣言
setlocal enabledelayedexpansion
 
rem 変数「line」内の「woman」を「girls」に置換、
rem また「is」を「are」に置換し、
rem 「file_replaced2.txt」ファイルに書き込む
for /f "delims=" %%a in (mongon.md) do (
  set line=%%a
  set line=!line:__hito__=塩川!
  set line=!line:__zyoshi__=遠藤!
  set line=!line:__buka__=沖山!
  set line=!line:__mae__=品田!
  set line=!line:__yakusyoku__=福岡営業所所長!  
  set line=!line:__gyomu__=所長!
  
  set line=!line:__genzai__=8/1!
  set line=!line:__niti__=8/8!
  echo !line! >> mongon_replace.md
)
 
endlocal

```

