---
id: 018
title: Bookable hours shown on the calendar grid
label: wayfinder:grilling
status: open
assignee:
blocked-by: []
---

## Question

Google Calendar draws a light strip down each day of the week view for the hours an
appointment schedule can be booked, with the schedule's name at the top. A host sees at a
glance when they can be booked, beside their events.

Decide whether Calendar shows a page's bookable hours on the grid the same way, and:

- which page's hours show when a host has several: all of them, one strip each, or a pick
- whether it is on by default, and where the host turns it on and off
- whether the strip shows the weekly hours as set, or only the times still free after busy
  time, the buffer, the minimum notice and how far ahead the page allows
- which views draw it (week and day; month has no hours)
- what a click on the strip does: nothing, open the page's bookings, or open the editor

## Notes

- Raised on 2026-12-04 while testing frappe/suite#1423. The user asked whether to add it; it
  was left out of that PR.
- The grid is frappe-ui's Calendar. It has no background band behind events today, so this
  needs a change there first.
- A booking and its event already link to each other (Show in calendar, and "Booked through
  <page>" on the event), so this is about seeing availability, not finding bookings.
