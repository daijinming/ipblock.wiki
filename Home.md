
IP屏蔽参考文章：
https://www.codeproject.com/Articles/842559/IP-address-blocking-in-ASP-NET


``````````
127.0.0.1
192.168.10.*
0000:0000:0000:0000:0000:0000:0000:0001 
``````````

在NancyModule 中对IP进行过滤主要参考：
 https://github.com/NancyFx/Nancy/wiki/The-before-and-after-module-hooks

`````
public HomeModule()
        {
           Before += ctx => {

               var ip = ctx.Request.UserHostAddress;

               WhiteListIpHandler ipHandler = new WhiteListIpHandler();
               var isAllow = ipHandler.IsIpAllow(ip);
               if (!isAllow)
               {   
                   Nancy.Response response = new Response();
                   response.StatusCode = HttpStatusCode.Forbidden;

                   return response;
               }

               return null;
            };
`````