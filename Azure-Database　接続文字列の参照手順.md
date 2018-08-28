
# 参照するJSONファイルの変更方法

Startup.csに読み込むJsonファイルについて設定を行う。

**Startup.cs**<br/>
public Startup(IHostingEnvironment env)<br/>
{<br/>
　var builder = new ConfigurationBuilder()<br/>
　　　　　　　　　　.SetBasePath(env.ContentRootPath)<br/>
　　　　　　　　　　.AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)<br/>
　　　　　　　　　　.AddJsonFile($"appsettings.{env.EnvironmentName}.json",optional: true)<br/>
　　　　　　　　　　.AddEnvironmentVariables();<br/>
<br/>
　Configuration = builder.Build();<br/>
}<br/>
<br/>
上記のコードを書くことで、実行環境に応じたファイルを読み込む。<br/>
上記であれば、<br/>

* ローカル・・・appsettings.json or appsettings.環境名.jsonのファイル
* WebApp・・・AppSettings(この項目は環境変数になるらしい)

を読み込む。


# 接続文字列の取得方法(appsettings.jsonを読み込む場合)
## Modelを作成する
appsettings.jsonの構造に合わせたモデルを作成する。

**読み込むjsonファイル例**<br/>
"ConnectionStrings": {<br/>
　　"Database": "Database='XXXXX'; Data Source='XXXXXX'; User Id='XXXX'; Password='XXXX';"<br/>
}<br/>

<br/>

**作成するモデルデータ例**<br/>
namespace TestProject.Models<br/>
{<br/>
　　public class AppSettingsModel<br/>
　　{<br/>
　　　public ConnectionStrings ConnectionStrings { get; set; }<br/>
　　}<br/>
<br/>
　　public class ConnectionStrings<br/>
　　{<br/>
　　　public string Database { get; set; }<br/>
　　}<br/>
}<br/>

<br/>

## serviceに設定
下記のようにserviceに設定する。

public void ConfigureServices(IServiceCollection services)<br/>
{<br/>
　　services.AddMvc();<br/>
　　services.Configure<Models.AppSettingsModel>(Configuration);<br/>
}<br/>


## Controllerで設定
利用したいControllerにオプション設定を行う。

private readonly Models.AppSettingsModel appSettings;<br/>
public TestController(Microsoft.Extensions.Options.IOptions<Models.AppSettingsModel> optionAccessor)<br/>
{<br/>
　　this.appSettings = optionAccessor.Value;<br/>
}<br/>

## 利用する

上記のController内の利用したいメソッドで下記のように呼び出せば、接続文字列を取得できる。<br/>

<br/>
string constr = this.appSettings.ConnectionStrings.Database;<br/>
<br/>

<br/>
Azureへ発行している場合、<br/>
<br/>
<b>Microsoft Azure ホーム>App Servive > 発行先のApp －アプリケーション設定</b><br/>
<br/>
内にある<b>接続文字列</b>の値を参照できる。

接続文字列は、、、<br/>
接続文字列名・・・接続文字列として参照する値。今回の例で言えば、appsettings.jsonのConnectionStrings以下にある「Database」を記載する<br/>
値・・・接続文字列<br/>
種類・・・扱うデータベースの種類<br/>
<br/>
、、、を設定する。





