```c#
[HttpGet]
public IActionResult Detalhe(int? id)
{
    if (id == null)
    {
        return NotFound();
    }

    var album = _context.Albuns.FirstOrDefault(m => m.AlbumId == id);
    if (album == null)
    {
        return NotFound();
    }

    return View(album);
}
```