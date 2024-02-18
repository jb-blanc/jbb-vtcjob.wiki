# Generate new ped_hashes.lua
If you add new model to the `ped_model` config, you'll have to regenerate the file `client/ped_hashes.lua`.
Everything is available in the source code, just not activated.

**DO NOT DO THIS ON PRODUCTION ENVIRONNEMENT**

## FxManifest
```lua
server_script {
    '@oxmysql/lib/MySQL.lua',
    'server/main.lua',
    -- enable only if you need to generate hashes
    --'server/genhashes.lua',
}

client_scripts {
    'client/peds_hashes.lua',
    'client/main.lua',
    'client/uicontrol.lua',
    -- enable only if you need to generate hashes
    --'client/genhashes.lua',
}
```
Uncomment the two genhashes.lua lines to activate the function.

Restart the `jbb-vtcjob` resource if your server has already started or just start the server.

## In Game
If everything is good, you should have the command `/jbb-genhashes` available.
Use it and wait until you received a notification telling you it has been done.

## File
At the root folder of your server (next to the resources folder) you'll find a file named `ped_hashes.txt`
Copy the content of the file into `client/ped_hashes.lua` in the `Config.VTC.hashes` like this : 
```lua
Config = Config or {}

Config.VTC.hashes = {
    [-1332260293] = "a_f_m_skidrow_01",
    ...
    [1640504453] = "a_f_o_genstreet_01",
}
```

**REMEMBER TO COMMENT BACK THE LINES IN FXMANIFEST FILE**
