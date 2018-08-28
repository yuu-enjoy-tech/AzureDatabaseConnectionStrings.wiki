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
