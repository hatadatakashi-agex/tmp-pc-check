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

## 10. ファイル展開の途中で止まる原因を調べる（セキュリティソフト・空き容量）

Cドライブの空き（GB）と、Chromeの一時フォルダの中身

```powershell
[math]::Round((Get-PSDrive C).Free/1GB,1); Get-ChildItem "C:\Program Files\Google\Chrome\Temp" -Force -ErrorAction SilentlyContinue | Select-Object Name,LastWriteTime
```

入っているセキュリティ製品（Windowsに登録されているもの）

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName AntivirusProduct -ErrorAction SilentlyContinue | Select-Object displayName,productState
```

セキュリティ関連のサービス（動いているもの）

```powershell
Get-Service | Where-Object { $_.Status -eq "Running" -and ($_.DisplayName -match "EDR|Trellix|FireEye|xagt|Trend|ウイルスバスター|LANSCOPE|Cato|Defender|セキュリティ|Security|Agent") } | Select-Object Name,DisplayName | Format-Table -AutoSize -Wrap
```

Windows Defenderの動作状態（他社製品がある場合は passive になる）

```powershell
Get-MpComputerStatus -ErrorAction SilentlyContinue | Select-Object AMRunningMode,AntivirusEnabled,RealTimeProtectionEnabled
```

Defenderが「ブロック・隔離」した記録（直近20件）

```powershell
Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Windows Defender/Operational"; Id=1116,1117,1121,1122,5007} -MaxEvents 20 -ErrorAction SilentlyContinue | Select-Object TimeCreated,Id,@{n="Msg";e={$_.Message.Substring(0,[Math]::Min(100,$_.Message.Length))}} | Format-Table -AutoSize -Wrap
```

直近2時間のアプリケーションのエラー（インストーラーの異常終了があれば出る）

```powershell
Get-WinEvent -FilterHashtable @{LogName="Application"; Level=2; StartTime=(Get-Date).AddHours(-2)} -MaxEvents 20 -ErrorAction SilentlyContinue | Select-Object TimeCreated,ProviderName,Id,@{n="Msg";e={$_.Message.Substring(0,[Math]::Min(100,$_.Message.Length))}} | Format-Table -AutoSize -Wrap
```

結果は、画面の写真を撮るか、読める範囲で控えてください。出力が長い場合は、上から順に1つずつ実行し、それぞれ撮影してください。

セキュリティソフトの設定は、この段階では変更しません（原因の確認だけです）。


## 11. 回線の確認（従量制課金・テザリング）
PowerShell（管理者）で、1行ずつ実行します。

### 11-1. 接続の種類と従量制課金の判定
```powershell
Get-NetConnectionProfile | Select-Object InterfaceAlias,NetworkCategory,IPv4Connectivity
```

```powershell
[void][Windows.Networking.Connectivity.NetworkInformation,Windows.Networking.Connectivity,ContentType=WindowsRuntime]; $c=[Windows.Networking.Connectivity.NetworkInformation]::GetInternetConnectionProfile().GetConnectionCost(); $c | Select-Object NetworkCostType,Roaming,OverDataLimit,ApproachingDataLimit
```
NetworkCostType が Fixed または Variable なら従量制課金です（Unrestricted なら通常）。

### 11-2. 現在のIPアドレス
```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.IPAddress -notlike '169.*' -and $_.IPAddress -ne '127.0.0.1'} | Select-Object InterfaceAlias,IPAddress
```

### 11-3. 更新サービスの接続確認
```powershell
Test-NetConnection dl.google.com -Port 443 | Select-Object ComputerName,TcpTestSucceeded
```

```powershell
Test-NetConnection msedge.sf.dl.delivery.mp.microsoft.com -Port 443 | Select-Object ComputerName,TcpTestSucceeded
```


## 12. 最新版MSIをコマンドでダウンロードして入れる（1行ずつ実行）
回線確認（§11）の結果：従量制課金ではなく、Google・Microsoftの配信サーバーにも接続できています。

### 12-1. Chrome：ダウンロード
```powershell
$d="$env:USERPROFILE\Downloads"; Invoke-WebRequest "https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi" -OutFile "$d\chrome_latest.msi"; "サイズ: " + (Get-Item "$d\chrome_latest.msi").Length
```

### 12-2. Chrome：インストール
```powershell
$d="$env:USERPROFILE\Downloads"; New-Item -ItemType Directory -Force "$env:USERPROFILE\Desktop\logs" | Out-Null; $p=Start-Process msiexec -ArgumentList "/i `"$d\chrome_latest.msi`" /qn /l*v `"$env:USERPROFILE\Desktop\logs\chrome_msi_latest.log`"" -Wait -PassThru; "ExitCode: " + $p.ExitCode
```

### 12-3. Chrome：バージョン確認
```powershell
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
```

### 12-4. Edge：ダウンロード
```powershell
$d="$env:USERPROFILE\Downloads"; Invoke-WebRequest "https://go.microsoft.com/fwlink/?linkid=2093437" -OutFile "$d\edge_latest.msi"; "サイズ: " + (Get-Item "$d\edge_latest.msi").Length
```

### 12-5. Edge：インストール
```powershell
$d="$env:USERPROFILE\Downloads"; $p=Start-Process msiexec -ArgumentList "/i `"$d\edge_latest.msi`" /qn /l*v `"$env:USERPROFILE\Desktop\logs\edge_msi_latest.log`"" -Wait -PassThru; "ExitCode: " + $p.ExitCode
```

### 12-6. Edge：バージョン確認
```powershell
(Get-Item "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe").VersionInfo.ProductVersion
```


## 13. Chrome MSIが成功（ExitCode 0）なのにバージョンが変わらないときの確認（1行ずつ実行）

### 13-1. Applicationフォルダの中身（159などの新しいフォルダがあるか）
```powershell
Get-ChildItem "C:\Program Files\Google\Chrome\Application" | Select-Object Name,LastWriteTime
```

### 13-2. MSIログの要点
```powershell
Select-String -Path "$env:USERPROFILE\Desktop\logs\chrome_msi_latest.log" -Pattern 'Installation completed|Installation failed|Product: Google Chrome|Rollback|Skipping|newer version|Return value 3|Error 1' | Select-Object -Last 20 | ForEach-Object { $_.Line.Trim() }
```

### 13-3. 登録されているバージョン
```powershell
(Get-ItemProperty "HKLM:\SOFTWARE\WOW6432Node\Google\Update\Clients\{8A69D345-D564-463C-AFF1-A69D9E530F96}").pv
```

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*","HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue | Where-Object {$_.DisplayName -eq 'Google Chrome'} | Select-Object DisplayName,DisplayVersion
```

### 13-4. 書き込みが止められていないかの確認（テスト用のフォルダを作って消す）
```powershell
New-Item -ItemType Directory "C:\Program Files\Google\Chrome\Application\zz_test" | Select-Object Name; Set-Content "C:\Program Files\Google\Chrome\Application\zz_test\a.exe" "test"; Get-ChildItem "C:\Program Files\Google\Chrome\Application\zz_test" | Select-Object Name,Length; Remove-Item "C:\Program Files\Google\Chrome\Application\zz_test" -Recurse -Force
```


## 14. Chromeの展開（Temp\source…）が止まる場所の確認（1行ずつ実行）

### 14-1. 直近のTemp\sourceフォルダの中身（ファイル数とサイズ）
```powershell
Get-ChildItem "C:\Program Files\Google\Chrome\Temp" -Directory | Sort-Object LastWriteTime -Descending | Select-Object -First 3 | ForEach-Object { $s=(Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum); $_.Name + " | " + $_.LastWriteTime + " | files=" + $s.Count + " | bytes=" + $s.Sum }
```

### 14-2. インストーラーのログの末尾
```powershell
Get-Content "$env:WINDIR\SystemTemp\chrome_installer.log" -Tail 25
```

### 14-3. いちばん新しいsourceフォルダの中のファイル名
```powershell
Get-ChildItem ((Get-ChildItem "C:\Program Files\Google\Chrome\Temp" -Directory | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName) -Recurse | Select-Object -First 20 FullName,Length
```


## 15. セキュリティ製品のフィルタドライバと動作中プロセスの確認（1行ずつ実行・管理者PowerShell）

### 15-1. ファイル操作を監視するフィルタドライバの一覧
```powershell
fltmc filters
```

### 15-2. 動作中のセキュリティ関連プロセス
```powershell
Get-Process | Where-Object { $_.Name -match '^(xagt|ntrt|tm|pcc|dsa|ds_agent|lan)' } | Select-Object Name,Id | Sort-Object Name
```

### 15-3. コード整合性（実行のブロック）のログ（直近10件）
```powershell
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -MaxEvents 10 -ErrorAction SilentlyContinue | Select-Object TimeCreated,Id,@{n="Msg";e={$_.Message.Substring(0,[Math]::Min(120,$_.Message.Length))}}
```

### 15-4. 今日のインストーラー（setup.exe）の終了・異常の記録（アプリケーションログ、直近2時間）
```powershell
Get-WinEvent -FilterHashtable @{LogName="Application";StartTime=(Get-Date).AddHours(-2)} -ErrorAction SilentlyContinue | Where-Object { $_.Message -match 'setup.exe|chrome|MsiInstaller' } | Select-Object -First 10 TimeCreated,Id,ProviderName
```


## 16. Chromeをクリーンに入れなおす（退避つき）

管理者のPowerShellで、1ブロックずつ実行してください。変数は同じ画面の中で引き継がれます。失敗したときは、16-7で元のChromeに戻せます。ユーザーのデータ（ブックマーク・履歴など）は削除しません。

### 16-1 退避（必ず最初に）

```powershell
$b="$env:USERPROFILE\Desktop\chrome_backup"; New-Item -ItemType Directory -Force $b | Out-Null
New-Item -ItemType Directory -Force "$env:USERPROFILE\Desktop\logs" | Out-Null
Copy-Item "C:\Program Files\Google\Chrome" "$b\Chrome_Program" -Recurse -Force
Copy-Item "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Bookmarks" "$b\Bookmarks" -ErrorAction SilentlyContinue
reg export "HKLM\SOFTWARE\WOW6432Node\Google" "$b\hklm_wow_google.reg" /y
reg export "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall" "$b\uninstall64.reg" /y
reg export "HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall" "$b\uninstall32.reg" /y
Get-ChildItem $b | Select-Object Name,Length
```

### 16-1b 退避が遅いとき（5分以上終わらない場合）

Chromeのフォルダの中の Temp に、失敗した展開の残骸が溜まっていて、コピーに時間がかかることがあります。Temp は復元に不要です。動いているコピーを Ctrl+C で止めて、次を実行してください（途中までのコピーは上書きされます）。

```powershell
$b="$env:USERPROFILE\Desktop\chrome_backup"
robocopy "C:\Program Files\Google\Chrome" "$b\Chrome_Program" /E /XD Temp /R:1 /W:1 /NFL /NDL /NP
```

終わったら、16-1の残りの行（Bookmarks のコピーと、reg export の3行、最後の一覧）だけ実行してください。

Temp のサイズを知りたいときは、次を実行してください（任意）。

```powershell
"{0:N0} MB" -f ((Get-ChildItem "C:\Program Files\Google\Chrome\Temp" -Recurse -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum/1MB)
```

**目安：** 退避（16-1・16-1b）が20分以内に終わらないときは、16-3以降に進まず、今回の検証を見送ってください。

### 16-2 Chromeの登録を確認（写真をください）

```powershell
$k="HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall","HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall"
Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" } | Select-Object PSChildName,DisplayVersion,WindowsInstaller
```

### 16-3 アンインストール（Chromeをすべて閉じてから）

16-2の結果で、MSIの登録（{...}）と、setup.exe方式の「Google Chrome」の2種類が出ます。2段階で実行してください。ExitCodeは、0・3010・1605（登録だけで実体なし）のどれかなら問題ありません。

**16-3a：MSIの登録のアンインストール**

```powershell
$g = Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" -and $_.PSChildName -match '^\{' }
foreach ($x in $g) { $p=Start-Process msiexec -ArgumentList @('/x',$x.PSChildName,'/qn','/l*v',"$env:USERPROFILE\Desktop\logs\chrome_uninst_$($x.DisplayVersion).log") -Wait -PassThru; $x.DisplayVersion + " ExitCode: " + $p.ExitCode }
```

**16-3b：setup.exe方式のChromeのアンインストール**

```powershell
$u = Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" -and $_.PSChildName -notmatch '^\{' }
foreach ($x in $u) { if ($x.UninstallString -match '^"([^"]+)"\s*(.*)$') { $p=Start-Process $Matches[1] -ArgumentList ($Matches[2] + ' --force-uninstall') -Wait -PassThru; $x.DisplayVersion + " ExitCode: " + $p.ExitCode } else { "形式が違います: " + $x.UninstallString } }
```

### 16-4 残りを削除（Chromeのフォルダ、Google Updateの登録、Chromeのアンインストール情報）

Chromeのフォルダ（Temp に残骸が溜まっていることがあります）の削除は、Remove-Item だと数分以上かかることがあるため、1行目は rmdir を使います。「アクセスが拒否されました」と出たファイルが残っても、再インストールで上書きされるので、そのままで構いません。複数行は、まとめて貼り付けて構いません（最後の行が止まっていたら、Enterを1回押してください）。途中で Ctrl+C で止めたときは、残りの行をあらためて貼り付けてください。

```powershell
cmd /c rmdir /s /q "C:\Program Files\Google\Chrome"
Remove-Item "HKLM:\SOFTWARE\WOW6432Node\Google\Update\Clients\{8A69D345-D564-463C-AFF1-A69D9E530F96}" -Recurse -ErrorAction SilentlyContinue
Remove-Item "HKLM:\SOFTWARE\WOW6432Node\Google\Update\ClientState\{8A69D345-D564-463C-AFF1-A69D9E530F96}" -Recurse -ErrorAction SilentlyContinue
Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" } | ForEach-Object { Remove-Item $_.PSPath -Recurse }
"--- 残り確認 ---"
Test-Path "C:\Program Files\Google\Chrome"
Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" } | Select-Object PSChildName,DisplayVersion
```

### 16-5 再起動

```powershell
Restart-Computer
```

再起動したら、管理者のPowerShellを開き直してください。

### 16-6 インストール（再起動のあと）

```powershell
$d="$env:USERPROFILE\Downloads"; New-Item -ItemType Directory -Force "$env:USERPROFILE\Desktop\logs" | Out-Null
$p=Start-Process msiexec -ArgumentList @('/i',"$d\chrome_latest.msi",'/qn','/l*v',"$env:USERPROFILE\Desktop\logs\chrome_msi_clean.log") -Wait -PassThru; "ExitCode: " + $p.ExitCode
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
Get-ChildItem "C:\Program Files\Google\Chrome" | Select-Object Name
Get-Content "C:\WINDOWS\SystemTemp\chrome_installer.log" -Tail 8
```

### 16-7 失敗したときに元のChromeへ戻す

```powershell
$b="$env:USERPROFILE\Desktop\chrome_backup"
New-Item -ItemType Directory -Force "C:\Program Files\Google\Chrome" | Out-Null
Copy-Item "$b\Chrome_Program\*" "C:\Program Files\Google\Chrome" -Recurse -Force
reg import "$b\hklm_wow_google.reg"
reg import "$b\uninstall32.reg"
reg import "$b\uninstall64.reg"
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
```

戻したあと、Chromeを開いて起動できることを確認してください（137.0.7151.104）。

### 16-8 失敗した理由を、MSIのログから取り出す（16-6が失敗したとき）

16-6でExitCodeが1603などで失敗したときは、先に16-7で元のChromeに戻してから、ログを調べます。次のコマンドの結果（失敗した箇所の前後）を、写真で送ってください。

```powershell
Select-String -Path "$env:USERPROFILE\Desktop\logs\chrome_msi_clean.log" -Pattern "Return value 3" -Context 6,1 | Select-Object -First 3
```

「Return value 3」が見つからないときは、次を実行してください（エラーらしい行を、最大15件出します）。

```powershell
Select-String -Path "$env:USERPROFILE\Desktop\logs\chrome_msi_clean.log" -Pattern "Error \d+|failed|エラー|1603" | Select-Object -First 15 | ForEach-Object { $_.Line.Trim() }
```


## 17. クリーンなインストールが失敗した理由の調査（16-8の続き）

16-8のログで、MSIの中のGoogleのsetup（C:\WINDOWS\Installer\MSI....tmp）が、正常に終わらず、エラー1722で失敗していました。そのときの時刻（16:12ごろ）の記録を調べます。管理者のPowerShellで、1ブロックずつ実行して、写真を送ってください。何も変更しません。

### 17-1 Googleのsetupのログ（SYSTEM側）

```powershell
Get-Item "C:\WINDOWS\SystemTemp\chrome_installer.log" | Select-Object LastWriteTime,Length
Get-Content "C:\WINDOWS\SystemTemp\chrome_installer.log" -Tail 20
```

### 17-2 コード整合性（実行・読み込みのブロック）の記録（16:11〜16:14）

```powershell
$t=(Get-Date).Date
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-CodeIntegrity/Operational'; StartTime=$t.AddHours(16).AddMinutes(11); EndTime=$t.AddHours(16).AddMinutes(14)} -ErrorAction SilentlyContinue | ForEach-Object { $m=($_.Message -replace '\s+',' '); $_.TimeCreated.ToString('HH:mm:ss')+' ID'+$_.Id+' '+$m.Substring(0,[Math]::Min(400,$m.Length)) }
```

### 17-3 アプリケーションログ（16:11〜16:14）

```powershell
$t=(Get-Date).Date
Get-WinEvent -FilterHashtable @{LogName='Application'; StartTime=$t.AddHours(16).AddMinutes(11); EndTime=$t.AddHours(16).AddMinutes(14)} -ErrorAction SilentlyContinue | Select-Object @{n='Time';e={$_.TimeCreated.ToString('HH:mm:ss')}},Id,ProviderName | Format-Table -AutoSize
```

### 17-4 アプリの実行制限（AppLocker、ソフトウェア制限ポリシー）の有無

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Policies\Microsoft\Windows\SrpV2" -ErrorAction SilentlyContinue | Select-Object Name
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Safer\CodeIdentifiers" -ErrorAction SilentlyContinue | Select-Object DefaultLevel,TransparentEnabled
"--- AppLocker ---"
(Get-AppLockerPolicy -Effective -ErrorAction SilentlyContinue).RuleCollections | Select-Object -First 5 | ForEach-Object { $_.GetType().Name }
```

