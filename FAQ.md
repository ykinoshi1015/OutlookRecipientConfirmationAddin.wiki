## 1. インストール中、「参照されたアセンブリはシステムにインストールされていません。」のエラーが発生した場合

### 【現象】

[GitHubのリポジトリ](https://github.com/ykinoshi1015/OutlookRecipientConfirmationAddin)から、.zipファイルをダウンロード後、アドインのインストール中に下記のエラーが発生する場合があります。  

-------------------------------------------------------------------------------------  
名前: OutlookRecipientConfirmationAddin  
インストール元: https://raw.githubusercontent.com/ykinoshi1015/OutlookRecipientConfirmationAddin/master/publish/OutlookRecipientConfirmationAddin.vsto

\************** 例外テキスト \**************  
System.Runtime.InteropServices.COMException (0x800736B3): 参照されたアセンブリはシステムにインストールされていません。 (HRESULT からの例外:0x800736B3)  
<span>　　</span>場所 Microsoft.VisualStudio.Tools.Applications.Deployment.ClickOnceAddInDeploymentManager.DownloadAddIn(TimeSpan timeout)  
<span>　　</span>場所 Microsoft.VisualStudio.Tools.Applications.Deployment.ClickOnceAddInDeploymentManager.InstallAddIn()  

-------------------------------------------------------------------------------------  


### 【対処法】

以下の対応を実施し、再度アドインのインストールを実施する。

* C:\Users\<ユーザ名>\AppData\Local\Apps\2.0 以下のフォルダを削除
（Windows7以前のバージョンは、C:\Documents and Settings\<ユーザ名>\Local Settings\Apps\2.0）

AppDataフォルダが表示されない場合は[こちら](http://www.jaskun.com/windows10/win10-appdata/)
