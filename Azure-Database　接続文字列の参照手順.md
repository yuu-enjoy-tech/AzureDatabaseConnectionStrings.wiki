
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

**読み込むjsonファイル**<br/>
"ConnectionStrings": {<br/>
　　"Database": "Database='XXXXX'; Data Source='XXXXXX'; User Id='XXXX'; Password='XXXX';"<br/>
}<br/>

<br/>

**作成するモデルデータ**<br/>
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


