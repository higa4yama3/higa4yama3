<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/higa4yama3/higa4yama3/output/animation-dark.svg">
  <img src="https://raw.githubusercontent.com/higa4yama3/higa4yama3/output/animation.svg" width="100%" alt="Pac-Man eating my GitHub contribution graph" />
</picture>

### 15a4

I build small websites and RSS tools.

**[Maru — Hair & Life Style](https://higa4yama3.github.io/maru-hair-salon/)**<br>
Booking for a hair salon in three steps: services, time, name. It only offers the times your services fit.

The heart of it is working out what is free. It adds up the services you pick and finds every time you could start.

- A cut (60 min) and color (90 min) need 150 minutes in a row, so it looks for exactly that
- Closed hours and the lunch break are out, other bookings get 15 minutes on each side, and you book at least 4 hours ahead
- The calendar only lets you press days your services fit, so you never pick a day and then find it full
- Once a booking is made, that time is gone

Take a day open 10:00–20:00 with lunch at 13:00–14:00 and one booking at 15:00–16:15. A cut and color can start at 10:00, 10:30, 16:30, 17:00 or 17:30. A cut alone has 11 start times.

It is a demo, so bookings last only while the page is open. [How the slots are calculated](https://github.com/higa4yama3/maru-hair-salon#availability-algorithm)

**[My favorite articles in RSS](https://higa4yama3.github.io/tech-blog-rss-feed/)**<br>
A feed of tech blogs that favors posts where someone built, ran, or took something apart. Announcements and hiring posts sink, and every score lists its reasons.

[日本語](https://github.com/higa4yama3/higa4yama3/blob/main/README.ja.md) · [Español](https://github.com/higa4yama3/higa4yama3/blob/main/README.es.md)
