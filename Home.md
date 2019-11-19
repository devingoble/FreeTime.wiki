# How it works
1. FreeTime queries Exchange to get a list of all appointments for each specified calendar. For security purposes, it only asks Exchange for the start and end times for each appointment.
2. A map of all possible appointments is created, given the provided parameters.
3. Appointment slots that overlap with the appointments from Exchange are removed from the map.
4. Using the specified distribution strategy the available appointment time slots are allocated to the provided calendar(s).
5. The distributed list of time slots is returned to the client.

See the topics one the right for more information.