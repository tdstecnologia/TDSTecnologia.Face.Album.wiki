```c#
[Table("tb01_album")]
public class Album
{
    [Key]
    [Column("id")]
    public int AlbumId { get; set; }

    [Column("titulo")]
    public string Titulo { get; set; }

    [Column("descricao")]
    public string Descricao { get; set; }

    [Column("capa")]
    public string Capa { get; set; }

    [Column("dt_inicio")]
    public DateTime DataInicio { get; set; }
}
```

```c#
public class Album
{
    public int AlbumId { get; set; }
    public string Titulo { get; set; }
    public string Descricao { get; set; }
    public string Capa { get; set; }
    public DateTime DataFoto { get; set; }
}
```

```c#
[Table("tb01_album")]
public class Album
{
    [Key]
    [Column("id")]
    public int AlbumId { get; set; }

    [Required(ErrorMessage = "Campo obrigatório")]
    [StringLength(50, ErrorMessage = "Limite de 50 caracteres")]
    [Column("destino")]
    public string Destino { get; set; }

    [Column("fototopo")]
    public string FotoTopo { get; set; }

    [DataType(DataType.Date)]
    [DisplayFormat(ApplyFormatInEditMode = true, DataFormatString = "{0:dd/MM/yyyy}")]
    [Required(ErrorMessage = "Campo obrigatório")]
    [Column("dt_inicio")]
    public DateTime Inicio { get; set; }

    [DataType(DataType.Date)]
    [DisplayFormat(ApplyFormatInEditMode = true, DataFormatString = "{0:dd/MM/yyyy}")]
    [Required(ErrorMessage = "Campo obrigatório")]
    [Column("dt_fim")]
    public DateTime Fim { get; set; }

    //public ICollection<Imagem> Imagens { get; set; }
}
```