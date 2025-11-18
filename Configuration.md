A number of **DbNetSuiteCore** features can be controlled by values in the **appSettings.json** configuration file

```json
},
"DbNetSuiteCore": {
  "AllowConnectionString": "false",
  "UpdateDisabled": "false",
  "StateManagement": "Client",
  "UseDistributedServerCache": "false",
  "AesPassword" : ""
}
```

## AllowConnectionString
For connections to relational databases the **AllowConnectionString** setting allows you to assign a connection string directly to the Connection argument in the model constructor instead of using a connection alias. Unless you specifically need to dynamically create a connection string when you create a component model it is recommended that this value be set to **false**

## UpdateDisabled
If set to true then any attempt to apply changes to a database will be prevented by any instances of the component running on the server.

## StateManagement
Model state can be preserved either on the client or the server. Saving model state on the server reduces the size of the messages sent between the browser and the server but will consumer memory on the server. If you are in a load balanced environment and want to use a separate server (such as a Redis server) to store the state on you can use the [UseDistributedServerCache](#UseDistributedServerCache) setting to assign the server name.

## UseDistributedServerCache
If you want to use server state management and want to offload the storage of the model state onto a separate server or are in a load balanced environment you can set the value **UseDistributedServerCache** to "true" to let **DbNetSuiteCore** you are using a distributed cache service which **DbNetSuiteCore** will detect and use. 

```json
"ConnectionStrings": {
   "RedisServer": "localhost:6379"
},
"DbNetSuiteCore": {
  "UseDistributedServerCache": "true"
}
```
In your **program.cs** startup file you will then have something code like this
```cs
...
string redisServer = builder.Configuration.GetConnectionString("RedisServer");

if (string.IsNullOrEmpty(redisServer) == false)
{
    builder.Services.AddStackExchangeRedisCache(options =>
    {
        options.Configuration = redisServer;
        options.InstanceName = "DbNetSuiteCore";
    });
}
...
```
## AesPassword
By default Model state is encrypted by the built-in [data protection service](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/using-data-protection). In some cases such as applications running in a load balanced container environment the data protection service requires you to configure a [key storage provider](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-storage-providers) to persist the key across servers. If this is not available to your application you can switch to an alternate AES encryption service by specifying the password used for encryption/decryption in the configuration setting

