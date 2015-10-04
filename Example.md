**First** you need to have the `firebase.lua` file in your project. Then require it with something like `local firebase = require("firebase")`. Now you're ready to go.

Call `firebase:init("https://random_url.firebaseio.com/")` with the URL to **your** Firebase application.

You can get data in via 2 modes. With and without decode.

`firebase:get("/example",true)` returns data in a table format while `firebase:get("/example",false)` gives you a JSON string.

By the way, this **/example** is a child of your **root URL**. It basically gets you the data on `https://random_url.firebaseio.com/example.json`

If you'd like to get the whole thing just do `firebase:get("",true)`.

You can also **download** stuff to a **JSON** file with `firebase:download("/mushroom","my_file.json")`. `/mushroom` is the path, `my_file.json` is the filename.

