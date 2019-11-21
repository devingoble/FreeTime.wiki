### Server
This is the fully qualified domain name where your exchange server is located.
### Settings
There are two settings in appsettings.json that are global to the application:
#### CalendarSuffix
This represents the domain name of the exchange resource that will be queried. The suffix must include the @ symbol. For example, if the resource is mycalendar@mycompany.com, then the suffix is @mycompany.com.
#### TimeZone
Use this field to specify the time zone that you want to check for events. This is required since if you don't specify a time zone or if you specify a time zone that is different than one in which the events were created, you will get no results.

It is recommended that you do not change any of the other settings found in appsettings.json.