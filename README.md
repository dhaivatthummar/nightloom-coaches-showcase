<div align="center">

<img src="screenshots/03-showroom.png" alt="The Orion coach parked on a track at sunset, with its name in tall 3D letters behind it and the booking card below" width="100%">

# NIGHTLOOM COACHES

### Choose your seat from inside the coach.

A 3D booking site for overnight travel. Compare five coaches at sunset, step aboard, see the view from your own seat and leave with a ticket, without changing page.

**[The coaches](#the-coaches)** &nbsp;·&nbsp; **[The tour](#the-tour)** &nbsp;·&nbsp; **[On a phone](#on-a-phone)** &nbsp;·&nbsp; **[Picture quality](#picture-quality)** &nbsp;·&nbsp; **[All screenshots](screenshots)**

`Next.js` &nbsp; `React` &nbsp; `three.js` &nbsp; `React Three Fiber` &nbsp; `GSAP` &nbsp; `zustand` &nbsp; `TypeScript`

</div>

---

> **This is a showcase.** The source code is private and is not in this repo.
>
> Nightloom Coaches is a made-up brand for a demo. No real tickets are sold and no payment is taken. Ratings, reviews and fares are sample data.

## At a glance

<div align="center">
<table>
<tr>
<td align="center" width="280"><h2>5</h2>coaches to explore</td>
<td align="center" width="280"><h2>172</h2>seats, berths and suites</td>
<td align="center" width="280"><h2>5 × 7</h2>routes and nights</td>
</tr>
<tr>
<td align="center"><h2>360°</h2>look around on board</td>
<td align="center"><h2>2</h2>decks on three of the coaches</td>
<td align="center"><h2>0</h2>page changes from start to ticket</td>
</tr>
</table>

**Watch the logo land** &nbsp;→&nbsp; **Compare coaches** &nbsp;→&nbsp; **Set your route and night** &nbsp;→&nbsp; **Go aboard** &nbsp;→&nbsp; **Try a seat** &nbsp;→&nbsp; **Check out** &nbsp;→&nbsp; **Get your ticket**

</div>

---

## The coaches

| Coach | Type | Inside | Places | Leaves | Fare from* |
|---|---|---|:---:|:---:|:---:|
| **Zephyr** | A/C Semi-Sleeper | 2+2 recliners on one deck | 44 | 20:15 | ₹899 |
| **Volt** | Electric Semi-Sleeper | 2+1 wide recliners on one deck | 33 | 21:00 | ₹1,149 |
| **Orion** | A/C Seater + Sleeper | Recliners below, berths above | 45 | 21:30 | ₹1,099 |
| **Eclipse** | A/C Sleeper | Curtained berths on both decks | 30 | 22:00 | ₹1,599 |
| **Monarch** | Private Suites | 1+1 suites with walnut doors | 20 | 22:30 | ₹3,299 |

<sub>* Sample fares for Bengaluru to Goa, before GST and fees.</sub>

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="screenshots/coach-zephyr.png" alt="The green Zephyr coach in the showroom" width="100%"><br><sub><b>Zephyr</b> · Light on its feet. Easy on the fare.</sub></td>
<td width="50%" align="center" valign="top"><img src="screenshots/coach-volt.png" alt="The blue and white Volt coach in the showroom" width="100%"><br><sub><b>Volt</b> · No engine. Just the road going by.</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="screenshots/coach-eclipse.png" alt="The red Eclipse coach in the showroom" width="100%"><br><sub><b>Eclipse</b> · Lie down here. Wake up there.</sub></td>
<td width="50%" align="center" valign="top"><img src="screenshots/coach-monarch.png" alt="The gold Monarch coach in the showroom" width="100%"><br><sub><b>Monarch</b> · A room of your own. On wheels.</sub></td>
</tr>
</table>

---

## The tour

### Find your coach

- **1 · A moving welcome.** The logo plays on white while the scene gets ready, then flies up to its place in the top bar.
- **2 · Where and when.** Five routes and the next seven nights sit in one small panel. Times, fares and free seats update to match.
- **3 · Come aboard.** The view goes through the front door and into the aisle. Drag to look in any direction.
- **4 · Seen from above.** Take the roof off to see the whole deck at once: green is free, red is booked, amber is yours.

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="screenshots/02-logo-flight.png" alt="The logo flying to the top bar over the showroom" width="100%"><br><sub><b>1</b> · A moving welcome</sub></td>
<td width="50%" align="center" valign="top"><img src="screenshots/04-route-picker.png" alt="The route picker with five routes and seven dates" width="100%"><br><sub><b>2</b> · Where and when</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="screenshots/05-cabin.png" alt="Inside Orion, looking down the aisle" width="100%"><br><sub><b>3</b> · Come aboard</sub></td>
<td width="50%" align="center" valign="top"><img src="screenshots/06-seat-map.png" alt="Orion from above with its roof cut away and each seat marked free or booked" width="100%"><br><sub><b>4</b> · Seen from above</sub></td>
</tr>
</table>

### Make it yours

- **5 · Try the place first.** Pick a seat or berth and see what you would see from it, with a boarding pass showing the details.
- **6 · One sheet to finish.** Choose stops, name the passengers, add dinner, insurance or free cancellation, and pay by UPI, card or net banking. It is all pretend.
- **7 · Ticket in hand.** Your e-ticket has a booking number and a QR code, with buttons to print it or add the trip to a calendar.

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="screenshots/07-seat-card.png" alt="A boarding pass over the view from the chosen berth" width="100%"><br><sub><b>5</b> · Try the place first</sub></td>
<td width="50%" align="center" valign="top"><img src="screenshots/08-checkout.png" alt="The review and pay sheet beside the coach" width="100%"><br><sub><b>6</b> · One sheet to finish</sub></td>
</tr>
<tr>
<td colspan="2" align="center" valign="top"><img src="screenshots/09-ticket.png" alt="The e-ticket with route, booking number and QR code" width="70%"><br><sub><b>7</b> · Ticket in hand</sub></td>
</tr>
</table>

---

## On a phone

The same trip fits a small screen: the booking card moves to the bottom, within reach of your thumb, and the coach stays in view above it.

<div align="center">
<img src="screenshots/10-mobile.png" alt="The showroom at phone size, with the booking card at the bottom" width="38%">
</div>

---

## Picture quality

While the logo plays, the site times how fast the device can draw and picks the sharpest setting it can handle. Soft shadow effects are the first thing to go, so the coach stays crisp for longer.

On an Apple M5 Mac with a 1440 × 900 window, it runs at the screen's full 2880 × 1800.

---

<div align="center">

© 2026. All rights reserved. The images and text here are for viewing only.

</div>
