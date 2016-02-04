===Protocol Description===
Jotta is accessed with tls on port 443
Jotta uses a couple of server addresses:
 * www.jottacloud.com (most? apps uses this)
 * jfs.jottacloud.com (windows client uses this too)
 * cartman.jottacloud.com (windows client uses this)
 * websocket.jottacloud.com (for events, used by windows client)

The main parts of the api is accessed at /jfs, accessible on www and jfs addresses.

Each request is authenticated with Basic authentication




====Websocket====
The client can listen for events on websocket

The connection is initialized by requesting a token:
 https://jfs.jottacloud.com/rest/token/{username}/createToken
it looks like this:
 <token>
   <username>{username}</username>
   <authToken>{token}</authToken>
 </token>

Then using that on a plain version 13 websocket connection to
 https://websocket.jottacloud.com/ws/{username}/{authToken}

=====Event subscription=====
Get notified about events on the cloud storage.
 {"SUBSCRIBE":{"path":"ALL","UA":"Desktop_Jottacloud 3.1.45.377 Windows_7 6.1.7601 x86"}}
This will respond with
 {"SUBSCRIBE":{"PATH":"ALL","LAST_UUID":"eb1b1bbd-cb16-11e5-b530-002590c0b00c"}}
Where uuid is the last uuid changed

Example events:
 {
    "EVENT":{
        "U":"{username}",
        "A":"{username}",
        "T":"PATH",
        "ST":"DELETE",
        "TS":1454572949287,
        "D":{
            "FROM":"/{username}/Jotta/Sync/blabla",
            "actorDevice":"WEBAPP",
            "created":"2016-02-04-T07:56:43Z",
            "dfs":"04KZFaGU",
            "fileuuid":"da635047-34dd-46e2-99c3-091762fe20d0",
            "md5":"02588fb184ae4930cf998b8af2e613e7",
            "mimeType":"APPLICATION_OCTET_STREAM",
            "modified":"2016-02-04-T07:56:43Z",
            "revision":"1",
            "size":"17",
            "updated":"2016-02-04-T07:58:46Z",
            "uuid":"a2f5e550-cb15-11e5-b530-002590c0b00c"},
        "uuid":"a2f5e550-cb15-11e5-b530-002590c0b00c",
        "unixnano":1.454572949344392e+09},
    "Length":554} 


 {
    "EVENT":{
        "U":"{username}",
        "A":"{username}",
        "T":"PATH",
        "ST":"HARD_DELETE_FILE",
        "TS":1454573027139,
        "D":{
            "FROM":"/{username}/Jotta/Sync/blabla",
            "actorDevice":"WEBAPP",
            "uuid":"d154b3ae-cb15-11e5-b530-002590c0b00c"},
        "uuid":"d154b3ae-cb15-11e5-b530-002590c0b00c",
        "unixnano":1.454573027140907e+09},
    "Length":288}

 {
    "EVENT":{
        "U":"{username}",
        "A":"{username}",
        "T":"PATH",
        "ST":"DELETE_DEVICE",
        "TS":1454573359739,
        "D":{
            "FROM":"/{username}/my new device/null",
            "uuid":"97a81e0a-cb16-11e5-b530-002590c0b00c"},
        "uuid":"97a81e0a-cb16-11e5-b530-002590c0b00c",
        "unixnano":1.4545733598764553e+09},
    "Length":264}

 {
    "EVENT":{
        "U":"{username}",
        "A":"{username}",
        "T":"PATH",
        "ST":"CREATE_DEVICE",
        "TS":1454573497725,
        "D":{
            "FROM":"/{username}/test-device/null",
            "uuid":"e9daa162-cb16-11e5-b530-002590c0b00c"},
        "uuid":"e9daa162-cb16-11e5-b530-002590c0b00c",
        "unixnano":1.454573497780669e+09},
    "Length":262}

 {
    "EVENT":{
        "U":"{username}",
        "A":"{username}",
        "T":"PATH",
        "ST":"CREATE_MP",
        "TS":1454573497807,
        "D":{
            "FROM":"/{username}/test-device/Backup",
            "uuid":"e9ea68c5-cb16-11e5-b530-002590c0b00c"},
        "uuid":"e9ea68c5-cb16-11e5-b530-002590c0b00c",
        "unixnano":1.4545734978840773e+09},
    "Length":261}

 {
    "EVENT":{
        "U":"{username}",
        "A":"{username}",
        "T":"PATH",
        "ST":"NEW_UPLOAD",
        "TS":1454573499791,
        "D":{
            "FROM":"/{username}/test-device/Backup/afile",
            "actorDevice":"Jotta",
            "created":"2016-02-04-T08:11:38Z",
            "dfs":"dfs-037",
            "fileuuid":"c420443d-3274-4b46-a983-cb404a8eee18",
            "md5":"2d8de87d49bee72214b98664dc58f06e",
            "mimeType":"APPLICATION_OCTET_STREAM",
            "modified":"2016-02-04-T08:11:38Z",
            "revision":"1",
            "size":"2346960",
            "updated":"2016-02-04-T08:11:39Z",
            "uuid":"eb1b1bbd-cb16-11e5-b530-002590c0b00c"},
        "uuid":"eb1b1bbd-cb16-11e5-b530-002590c0b00c",
        "unixnano":1.4545734998809533e+09},
    "Length":657}

next subscribe will give uuid of that last file:
 {"SUBSCRIBE":{"PATH":"ALL","LAST_UUID":"eb1b1bbd-cb16-11e5-b530-002590c0b00c"}}

