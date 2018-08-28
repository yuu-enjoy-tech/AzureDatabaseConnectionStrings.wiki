Startup.csに読み込むJsonファイルについて設定を行う。

**Startup.cs**<br/>
public Startup(IHostingEnvironment env)<br/>
{<br/>
　var builder = new ConfigurationBuilder()<br/>
　　　　　　　　　　　.SetBasePath(env.ContentRootPath)<br/>
　　　　　　　　　　　.AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)<br/>
　　　　　　　　　　　.AddJsonFile($"appsettings.{env.EnvironmentName}.json",<br/>
　　　　　　　　　　　　　　　　　　　optional: true).AddEnvironmentVariables();<br/>
<br/>
　Configuration = builder.Build();<br/>
}<br/>