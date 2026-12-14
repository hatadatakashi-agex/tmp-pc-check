# PC確認用コマンド（一時ページ）

管理者のPowerShellで、1つずつ実行します。コードの右上のコピーボタンで貼り付けできます。

## 1. Edge：登録バージョンと実バージョン
登録されているバージョン（pv）

```bat
reg query "HKLM\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\{56EB18F8-B008-4CBD-B6D2-8C97FE7E9062}" /v pv
```

実際のバージョン

```powershell
(Get-Item "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe").VersionInfo.ProductVersion
```

## 1b. Edgeの登録が見つからなかったとき（切り分け）

Edgeの更新に登録されているキーと pv の一覧（32ビット側）

```powershell
Get-ChildItem "HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients" -ErrorAction SilentlyContinue | ForEach-Object { $_.PSChildName + "  pv=" + (Get-ItemProperty $_.PSPath).pv }
```

同じ確認（64ビット側）

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\EdgeUpdate\Clients" -ErrorAction SilentlyContinue | ForEach-Object { $_.PSChildName + "  pv=" + (Get-ItemProperty $_.PSPath).pv }
```

「インストールされているアプリ」側のEdgeの登録

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft Edge" -ErrorAction SilentlyContinue | Select-Object DisplayName,DisplayVersion
```

Edge更新のタスクの状態

```powershell
Get-ScheduledTask -TaskName "MicrosoftEdgeUpdate*" -ErrorAction SilentlyContinue | Select-Object TaskName,State
```

## 2. Chrome：登録バージョンと実バージョン
登録されているバージョン（pv）

```bat
reg query "HKLM\SOFTWARE\WOW6432Node\Google\Update\Clients\{8A69D345-D564-463C-AFF1-A69D9E530F96}" /v pv
```

実際のバージョン

```powershell
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
```

## 3. 更新サービスの状態とCドライブの空き
サービス

```powershell
Get-Service gupdate,gupdatem,GoogleUpdater*,edgeupdate,edgeupdatem -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType
```

Cドライブの空き（GB）

```powershell
[math]::Round((Get-PSDrive C).Free/1GB,1)
```

## 4. ログの場所を探す（手動インストールの前に）
更新まわりのログ候補（新しい順に20件）

```powershell
Get-ChildItem -Path "C:\Program Files (x86)\Google","C:\Program Files\Google","$env:WINDIR\SystemTemp","C:\ProgramData\Microsoft\EdgeUpdate" -Recurse -Include *.log -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 20 LastWriteTime,FullName | Format-Table -AutoSize -Wrap
```

見つかったログを、デスクトップの logs フォルダにコピー

```powershell
$d="$env:USERPROFILE\Desktop\logs"; New-Item -ItemType Directory -Force $d | Out-Null; Get-ChildItem -Path "C:\Program Files (x86)\Google","C:\Program Files\Google","$env:WINDIR\SystemTemp","C:\ProgramData\Microsoft\EdgeUpdate" -Recurse -Include *.log -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 20 | ForEach-Object { Copy-Item $_.FullName (Join-Path $d ($_.Directory.Name + "_" + $_.Name)) -ErrorAction SilentlyContinue }; Get-ChildItem $d | Select-Object Name,Length
```

## 5. 最新版MSIの手動インストール（1〜4の記録が済んでから）

MSIファイルは、ダウンロードフォルダに置いてある前提です。ファイル名が違う場合は、名前の部分を直してください。

Edge

```powershell
$p=Start-Process msiexec -ArgumentList "/i `"$env:USERPROFILE\Downloads\MicrosoftEdgeEnterpriseX64.msi`" /qn /l*v `"$env:USERPROFILE\Desktop\logs\edge_msi.log`"" -Wait -PassThru; "ExitCode: " + $p.ExitCode
```

Chrome

```powershell
$p=Start-Process msiexec -ArgumentList "/i `"$env:USERPROFILE\Downloads\googlechromestandaloneenterprise64.msi`" /qn /l*v `"$env:USERPROFILE\Desktop\logs\chrome_msi.log`"" -Wait -PassThru; "ExitCode: " + $p.ExitCode
```

ExitCode が 0 なら成功です。3010 は成功で、再起動が必要です。その後、1と2をもう一度実行して、番号が変わったかを確認します。

## 6. Edge：ExitCode 1619 になったとき（MSIが見つからない）

ダウンロードフォルダのMSIを一覧する（名前・サイズ・更新日時）

```powershell
Get-ChildItem "$env:USERPROFILE\Downloads\*.msi" | Select-Object Name,Length,LastWriteTime | Format-Table -AutoSize
```

Edgeと名前に付くMSIのうち一番新しいものを自動で選び、ブロックを解除してインストールする

```powershell
$f=(Get-ChildItem "$env:USERPROFILE\Downloads\*Edge*.msi" | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName; $f; Unblock-File $f; $p=Start-Process msiexec -ArgumentList "/i `"$f`" /qn /l*v `"$env:USERPROFILE\Desktop\logs\edge_msi2.log`"" -Wait -PassThru; "ExitCode: " + $p.ExitCode
```

$f の1行目に表示されるパスが、Edgeのファイルかを確認してください。ExitCode が 0 か 3010 なら成功です。1619 のままなら、MSIのダウンロードをやり直します。

Chromeの更新後の確認（Chromeを開いていた場合は、閉じて開き直してから）

```powershell
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
```

## 7. Chrome：MSIが成功（0）でも番号が変わらないとき

Chromeのアプリフォルダにある、バージョン名のフォルダを一覧する（新しい番号のフォルダがあるか）

```powershell
Get-ChildItem "C:\Program Files\Google\Chrome\Application" -Directory | Select-Object Name,LastWriteTime
```

「インストールされているアプリ」側のChromeのバージョン

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome" -ErrorAction SilentlyContinue | Select-Object DisplayName,DisplayVersion
```

今回使ったMSIのバージョンと結果（MSIのログから）

```powershell
Select-String -Path "$env:USERPROFILE\Desktop\logs\chrome_msi.log" -Pattern "ProductVersion =|Installation (completed|failed)|Return value 3" | Select-Object -First 8 | ForEach-Object { $_.Line.Trim() }
```

Chromeが起動中か（0なら起動していない）

```powershell
(Get-Process chrome -ErrorAction SilentlyContinue | Measure-Object).Count
```

Chromeの登録バージョン（pv）

```powershell
reg query "HKLM\SOFTWARE\WOW6432Node\Google\Update\Clients\{8A69D345-D564-463C-AFF1-A69D9E530F96}" /v pv
```

## 8. 最新版MSIの用意

今ダウンロードフォルダにあるChromeのMSIは 2026/11/17 の古いものです。Edgeは入っていません。

このPCのブラウザで、公式サイトから最新の企業向けMSI（64ビット）をダウンロードしてください。

- Chrome：Google Chrome の「Chrome Enterprise」ダウンロードページ
- Edge：Microsoft Edge for Business のダウンロードページ（Windows 64ビット、MSI）

ダウンロードしたら、6のコマンドの `*Edge*` の部分を、ファイル名に合わせて使います。Chromeも、同じ要領で名前を合わせてください。

## 9. Chrome：MSIが成功なのに何も入らない原因を見る

MSIのログの終わり15行（最後の「終了ステータス」などを見る）

```powershell
Get-Content "$env:USERPROFILE\Desktop\logs\chrome_msi.log" -Tail 15
```

Chromeのインストーラー自身のログが、MSIの実行時に更新されたか（更新日時を見る）

```powershell
Get-Item "$env:WINDIR\SystemTemp\chrome_installer.log","$env:WINDIR\SystemTemp\msedge_installer.log" | Select-Object Name,LastWriteTime,Length | Format-Table -AutoSize
```

Chromeのインストーラーのログの終わり25行

```powershell
Get-Content "$env:WINDIR\SystemTemp\chrome_installer.log" -Tail 25
```

MSIのログから、エラーや拒否を示す行を探す（英語と日本語）

```powershell
Select-String -Path "$env:USERPROFILE\Desktop\logs\chrome_msi.log" -Pattern "Return value 3|エラー|失敗|Error|DowngradeError|newer|既に|新しい|ポリシー|policy" | Select-Object -First 15 | ForEach-Object { $_.Line.Trim() }
```
