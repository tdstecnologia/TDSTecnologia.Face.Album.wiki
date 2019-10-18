```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-controller="Album" asp-action="Novo">Novo Álbum</a>
</li>
```

```c#
@{
    string AppNome = "Face Album";
}

@AppNome
```