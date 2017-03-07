Welcome to the publish wiki!


 Package publish has two types: Application and View. The first
type configure the webpage, and contains a set of views that 
contain a give dataset layer.
```lua
import("publish")

Application{
    project = filePath("emas.tview", "publish"),
    clean = true,
    output = "EmasWebMap",
    order = {"limit", "river"},
    river = View{
        color = "blue"
    },
    firebreak = View{
        color = "black"
    },
    limit = View{
        border = "blue",
        color = "goldenrod",
        width = 2,
        visible = true
    },
    cells = View{
        title = "Emas National Park",
        select = "river",
        color = "PuBu",
        width = 0,
        value = {0, 1, 2}
    }
}
```

After running the script, you can upload the created webpage to Github in order to make it available in the Internet.