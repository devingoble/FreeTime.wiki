### Credentials
ASP.NET Core recommendations are to specify secrets in environment variables. You can do this either in your docker container, or at the OS level. An alternative solution, if you are running IIS is to uncomment the provided environment variables in the web.config and fill them in with values for your environment. The credentials are composed of a user name, password and domain. _Since this is an unsecured public-facing endpoint, it's advised that these credentials be for an account that only has read-only access to the appropriate Exchange calendar(s)._

Here is a sample of the web.config to give you an idea of what parameters are needed.

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <system.webServer>
        <handlers>
            <remove name="aspNetCore" />
            <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
        </handlers>
        <aspNetCore processPath="%LAUNCHER_PATH%" arguments="%LAUNCHER_ARGS%" hostingModel="InProcess">
            <environmentVariables>
                <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development" />
                <environmentVariable name="ASPNETCORE_HTTPS_PORT" value="44321" />
                <environmentVariable name="COMPLUS_ForceENC" value="1" />
                <!-- Customize these variables values to your environment -->
                <environmentVariable name="FREETIME_Credentials__UserName" value="UserName" />
                <environmentVariable name="FREETIME_Credentials__Password" value="Password" />
                <environmentVariable name="FREETIME_Credentials__Domain" value="Domain" />
            </environmentVariables>
        </aspNetCore>
    </system.webServer>
</configuration>
```