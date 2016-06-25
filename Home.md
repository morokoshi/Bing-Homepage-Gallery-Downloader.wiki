### 使い方
1. MainScript.ps1 をPowerShellで実行します。
2. 保存先を訪ねられますので、新しいフォルダーを作成して待ちます。環境にもよりますが、20分くらいはかかるのでしょうか?

![image](https://cloud.githubusercontent.com/assets/760251/16358244/f5729154-3b48-11e6-841b-4303448d2432.png)

### プログラムの実行に必要なファイル
MainScript.ps1です。
https://github.com/morokoshi/Bing-Homepage-Gallery-Downloader/blob/master/Bing%20Homepage%20Gallery%20Downloader/MainScript.ps1

"RAW"ボタンを右クリックしてから"対象をファイルに保存"などを押して、拡張子がtxtになってしまった場合はps1に変更してからダウンロードしてください。

### PowerShell実行ポリシーについて
Set-ExecutionPolicy RemoteSigned に変更をしてください。
https://technet.microsoft.com/ja-jp/library/ee176961.aspx

そうすると、ps1ファイルを右クリックで"PowerShellで実行"が選択できるようになります。

### セキュリティの理由などからポリシーを変更できない場合
PowerShellに貼りつけてから実行できます。
![image](https://cloud.githubusercontent.com/assets/760251/16358344/6fa084ac-3b4b-11e6-9091-a6fa11725058.png)