### Encoding / decoding
1. function Firebase:encode(data)
2. function Firebase:decode(data)

> Shortcuts to `cjson.encode(tab)` and `cjson.decode(json_str)`

### Initialisation
1. function Firebase:init(data)
2. function Firebase:init_manual(data)

> Either `fb:init('name')` or `fb:init_manual('https://name.firebaseio.com/')`

### Put
1. function Firebase:set(path, data)
2. function Firebase:put(path, data)
3. function Firebase:putraw(path, rawstring)

### Post
1. function Firebase:push(path, data)
2. function Firebase:post(path, data)
3. function Firebase:pushraw(path, rawstring)

### Delete
1. function Firebase:remove(path)
2. function Firebase:delete(path)

### Get
1. function Firebase:get(path, do_decoding)

> `get` returns two values. First one is either a table or a string and the second one is a string mentioning the type of the first return value. If `do_decoding` is `true` then it is a table, else a JSON string.