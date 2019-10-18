```c#


public IConfiguration Configuration { get; }

public Startup(IConfiguration configuration)
{
    Configuration = configuration;
}


public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
    services.AddEntityFrameworkNpgsql()
     .AddDbContext<AppContexto>(options => options.UseNpgsql(Configuration.GetConnectionString("AppConnection")));
}

services.AddEntityFrameworkNpgsql()
     .AddDbContext<AppContexto>(options => options.UseNpgsql(Configuration.GetConnectionString("AppConnection")));

public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    app.UseDeveloperExceptionPage();
    app.UseMvcWithDefaultRoute();
    app.UseStaticFiles();
}

public class AppContexto : DbContext
{
    public AppContexto(DbContextOptions<AppContexto> opcoes) : base(opcoes)
    {
    }
public DbSet<Album> Albuns { get; set; }
}


public class AppContexto : DbContext
{
    public AppContexto(DbContextOptions<AppContexto> opcoes) : base(opcoes)
    {
    }
    public DbSet<Album> Albuns { get; set; }

    public DbSet<Imagem> Imagens { get; set; }
}
```