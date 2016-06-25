`local fb = require 'firebase'`

Initialize it without the full URL.

`fb:init('the_name')`

If you need it with the full URL then there is the `init_manual` method.

Usage of other methods is pretty straight forward.

`push` and `post` put the content under a randomly generated key in the specified path.

`put` and `set` put the content under the specified path, without a random parent.

`remove` and `delete` purge the passed path.

`putraw` and `pushraw` expect a JSON string instead a Lua table/value as the second argument.

`get` accepts a boolean as the second argument. If `true`, the response is decoded to a Lua table, else it remains in JSON format(`string`).

In case the path you put into the method is empty (`""`) the whole tree will be affected.