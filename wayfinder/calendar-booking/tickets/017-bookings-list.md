---
id: 017
title: The host's list of bookings
label: wayfinder:grilling
status: open
assignee:
blocked-by: []
---

## Question

In v1 a host sees a booking as an event on their calendar and an email. Decide whether a page
also lists its bookings (upcoming, past, cancelled, with their answers), and whether a host
can cancel or move one from there with a note to the booker.

## Decided while building frappe/suite#1423 (2026-12-04)

- A page lists its bookings on the desktop: Upcoming and Past tabs, one card per day,
  cancelled ones greyed and struck through. Clicking the page in the sidebar opens the list;
  Edit moved to the page's menu. The phone does not list bookings.
- Opening a booking shows the booker, the date, time and length, their answers and any reason
  for cancelling. Its menu has Send mail, Show in calendar and Cancel booking.
- The host can cancel an upcoming booking with an optional reason. The booker is mailed that
  the host cancelled, with the reason. The host gets no mail for it.
- The list follows the events: a deleted event reads as cancelled, a moved one shows the new
  time. A cancelled booking does not count toward the two-per-email limit.
- A booked event says "Booked through <page>" and opens the booking.
- Not built: moving a booking from the list. The host drags the event in Calendar. Still to
  check: whether the booker is mailed when the host moves or deletes the event there.
