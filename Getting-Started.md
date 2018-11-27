* Create a `mocks` folder

```bash
mkdir mocks
```

* Create a mock file, for example, `users.json` and put it under `mocks` folder

```json
{
  "request": {
    "method": "GET",
    "path": "/v1/users"
  },
  "response": {
    "body": [
      { "id": 1, "name": "John" },
      { "id": 2, "name": "Marry" }
    ]
  }
}
```

* Run below command to start fake API server

```bash
sh -c "$(curl -sSL https://raw.githubusercontent.com/dotronglong/faker/master/faker.sh)" -s --source /path/to/your/mocks/folder
```

* Then a server will be started on default port `3030`

```text
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.1.0.RELEASE)

2018-11-27 21:21:08.679  INFO 86894 --- [           main] com.dotronglong.faker.FakerApplication   : Starting FakerApplication v1.1.0 on with PID 86894 (faker.jar started by long.dotrong in )
2018-11-27 21:21:08.683  INFO 86894 --- [           main] com.dotronglong.faker.FakerApplication   : No active profile set, falling back to default profiles: default
2018-11-27 21:21:09.934  INFO 86894 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 3030 (http)
2018-11-27 21:21:09.962  INFO 86894 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2018-11-27 21:21:09.963  INFO 86894 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet Engine: Apache Tomcat/9.0.12
2018-11-27 21:21:10.102  INFO 86894 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2018-11-27 21:21:10.102  INFO 86894 --- [           main] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 1350 ms
2018-11-27 21:21:10.137  INFO 86894 --- [           main] o.s.b.w.servlet.ServletRegistrationBean  : Servlet dispatcherServlet mapped to [/]
2018-11-27 21:21:10.141  INFO 86894 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'characterEncodingFilter' to: [/*]
2018-11-27 21:21:10.141  INFO 86894 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'hiddenHttpMethodFilter' to: [/*]
2018-11-27 21:21:10.141  INFO 86894 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'formContentFilter' to: [/*]
2018-11-27 21:21:10.141  INFO 86894 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'requestContextFilter' to: [/*]
2018-11-27 21:21:10.320  INFO 86894 --- [           main] c.dotronglong.faker.service.JsonRouter   : Parsed file users.json
2018-11-27 21:21:10.505  INFO 86894 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
2018-11-27 21:21:10.848  INFO 86894 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 3030 (http) with context path ''
2018-11-27 21:21:10.853  INFO 86894 --- [           main] com.dotronglong.faker.FakerApplication   : Started FakerApplication in 2.736 seconds (JVM running for 3.262)
```

* It's done. You can test your API right away.

```bash
curl -i http://localhost:3030/v1/users
```

And result should be

```text
HTTP/1.1 200
Content-Type: application/json;charset=utf-8
Content-Length: 48
Date: Tue, 27 Nov 2018 14:25:34 GMT

[{"name":"John","id":1},{"name":"Marry","id":2}]
```