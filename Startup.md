```c#
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();
    }

    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        app.UseDeveloperExceptionPage();
        app.UseMvcWithDefaultRoute();
        app.UseStaticFiles();
    }
}
```

```c#
app.UseDeveloperExceptionPage();
app.UseMvcWithDefaultRoute();
app.UseStaticFiles();
app.UseMvc(options => {
    options.MapRoute(name: "default", template:"{controller=Album}/{action=Index}/{id?}");
});
```

```c#
services.AddMvc();
app.UseDeveloperExceptionPage();
app.UseMvcWithDefaultRoute();
app.UseStaticFiles();
```

```c#
services.AddEntityFrameworkNpgsql()
             .AddDbContext<AppContexto>(options => options.UseNpgsql(Configuration.GetConnectionString("AppConnection")));
```

```c#
public IConfiguration Configuration { get; }

public Startup(IConfiguration configuration)
{
    Configuration = configuration;
}
```