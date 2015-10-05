**First** you need to have the `firebase.lua` file in your project. Then require it with something like `local firebase = require("firebase")`. Now you're ready to go.

Call `firebase:init("https://random_url.firebaseio.com/")` with the URL to **your** Firebase application.

You can get data in via 2 modes. With and without decode.

`firebase:get("/example",true)` returns data in a table format while `firebase:get("/example",false)` gives you a JSON string.

By the way, this **/example** is a child of your **root URL**. It basically gets you the data on `https://random_url.firebaseio.com/example.json`

If you'd like to get the whole thing just do `firebase:get("",true)`.

You can also **download** stuff to a **JSON** file with `firebase:download("/mushroom","my_file.json")`. `/mushroom` is the path, `my_file.json` is the filename.

**Upload** exists too: `firebase:upload("/shroom", "shroom.json")`.

`firebase:delete("/example")` deletes the data on the example path. firebase:remove("/example") does the same thing.

`firebase:push("/example", {x=4})` and `firebase:post("/example", {x=4})` post your value/table under a random child key. Try it for yourself if you do not understand what I mean.

`firebase:put("/example", "Im random.")` and `firebase:set("/example", "Sti11 pr3tty r4nd0m.")` **add/swap** the data on your path. No random child key is used.