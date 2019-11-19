### Required Parameters
#### Target date
A date string in a format recognized by .NET. The format MM-dd-yyyy works well. The date is expected to be part of the resource path.
#### Open
A datetime value that reflects the start of business hours that you want to query
#### Close
A datetime value that reflects the end of business hours that you want to query
#### Duration Minutes
The duration of the desired appointment. This works best if the entire day is divided up into slots of the same duration. For example, 8-5 with an hour for lunch and 15 minute appointments will give you 32 available appointments. FreeTime doesn't currently support mixed durations on a single calendar.
#### Calendars
A array of strings that represent the Exchange resource names for the calendars to be queried.
### Distribution Strategy
If more than one calendar is provided, FreeTime can use a couple of different methods to distribute available appointment slots.
- Fill - FreeTime will attempt to fill the calendars in the order that they appear. If a given time slot does not appear on the first available calendar, the next calendar will be used. If none of the calendars has an opening for the given time slot, then that slot will not be returned to the client.
- Balanced - Given multiple calendars, this strategy attempts to evenly divide available time slots between the calendars.

### How to use from a client
The API conforms to standard REST principles.

`https://server/api/calendar/10-14-2019?open=10:00&close=15:00&durationminutes=15&calendars=DEPARTMENT_CALENDAR_A&calendars=DEPARTMENT_CALENDAR_B&distributionstrategy=fill`