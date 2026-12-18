# Tiny Lagos

A free pixel-art map of every public event we found in Lagos between 15 December 2026 and 2 January 2027: 404 events across 426 event nights.

**Open it:** https://tiny-lagos-delta.vercel.app

## How to use it
- Pick a night on the bottom strip, or ALL for the whole season.
- Click a flag to see each event at that venue, with its cheapest ticket in naira and a link to the seller.
- Search a venue, district or event. Click a type in the key to hide it.
- A dashed flag marks a district, not the door.

## The data
- `data/detty-december-index-events.csv`: one row per event per night. Tickets, tables and group passes sit in separate columns. Count distinct `event_ref` for events.
- `data/detty-december-index-tiers.csv`: every ticket option read, with its type.

Download: https://tiny-lagos-delta.vercel.app/data/detty-december-index-events.csv

Listings were recorded by hand from public pages, 8 to 12 December 2026. Sources: Lagos State's calendar (via Punch), lists.ng, DOT Tix, Tix Africa, Popout Tickets, Eventbrite, Nairabox, Book't, MyAccessPlug, Jetron Ticket and two festival sites. Events with no disclosed venue are left out, so 404 is a floor.

Map tiles: OpenFreeMap, © OpenStreetMap contributors.

Built by Emmanuel Bisi-Ayeni. Free to use.
