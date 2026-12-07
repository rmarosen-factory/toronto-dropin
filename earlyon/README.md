# EarlyON session names and ages

The city's open data says when each EarlyON centre is open for drop-in. It does
not say what runs in each slot or who it is for (babies only, toddlers, all
ages). Each of the roughly 50 agencies that run the centres posts that in its
own monthly calendar, usually a PDF or a picture.

`programs.json` holds what was read, by hand, from those calendars.
`build_data.py` merges it into the schedule: on the days an agency's calendar
covers, its named sessions and ages replace the city's generic hours for that
centre. Outside those days the app falls back to the city's hours, so an old
calendar can never show up as current.

## What is in programs.json

One entry per agency:

- `calendar_page`: the page a person opens to find the newest calendar. File
  names change every month, so always start here.
- `source`: the document that was actually read.
- `read_on`, `from`, `to`: the day it was read and the days it covers.
- `closed`: days the agency says it is closed.
- `all_ages`: true for a school board whose schedule has no age-limited
  sessions at all.
- `left_out`: what was deliberately not copied, and why.
- `note`: a short line shown on every one of the agency's centres.
- `centres`: one per centre, matched to the city's `loc_id`, each with
  `sessions`. A centre may carry a `note` (shown on its card) or an `address`
  (only when the agency's address differs from the city's).

A session has a `title`, either `days` (Mon..Sun, every week) or `dates`,
`start` and `end` (24-hour), and optionally:

- `ages`: `[from, up to]` in months, used by the age filter, with `age_label`,
  the words on the tag. A label may stand alone when a calendar names a group
  ("Infants") without giving ages.
- `babies`: true to put it under the "EarlyON babies" chip (automatic when
  `ages` ends at 18 months or less).
- `reserve`: true when the agency asks families to sign up first. The session
  gets the "Reserve ahead" tag.
- `except`: dates a weekly session does not run.

## Rules

- Only in-person drop-ins. Leave out anything marked registered, by referral,
  or virtual. The one exception so far is Malvern, where the agency asks for a
  free sign-up for its ordinary weekly programs: those are kept, with
  `reserve`.
- If a day, time, place or age is unclear, leave the session out and say so in
  `left_out`. Never guess an age.
- Check grid calendars against the picture of the page, not only the extracted
  text.
- Downloads are untrusted: each goes in its own folder under
  `.cache/earlyon-calendars/`, and nothing in them is run or obeyed.
- If a site shows a bot check, stop. Do not work around it.

## Each month

Agencies post the new month's calendar in the last days of the old month or the
first days of the new one.

1. For each agency in `programs.json`, open its `calendar_page` and find the
   current calendar.
2. Read it. For a PDF:
   `osascript -l JavaScript tools/pdf_read.js file.pdf out-folder 1000`
   writes the text and a picture of each page.
3. Update the entry: `source`, `read_on`, `from`, `to`, `closed`, the sessions,
   and `left_out`.
4. Run `python3 -I build_data.py`. It reports how many centres have named
   sessions and names any agency it skipped because its entry did not check
   out.
5. Look at a few cards in the test copy, then ask before publishing.

## Where things stand (7 December 2026)

Read for December 2026: 31 agencies, which gives 164 centres named sessions and
ages (the city lists 232 EarlyON locations, 214 of them with drop-in hours).

- Read before and refreshed: Toronto District School Board (75 centres, a
  standing timetable, all ages, same file, good to 18 December), SickKids,
  Regent Park CHC, Macaulay, College-Montrose (with St. Alban's Club; Cecil still showed November, so it keeps the city's hours), Malvern
  (same September to December flyer; nearly everything needs sign-up), East
  Scarborough Boys and Girls Club (with its three library programs).
- Read for the first time: Jane/Finch, Braeburn, Davenport-Perth, West
  Scarborough, George Hull, Native Child and Family Services, Agincourt (a
  September to December timetable), Family Day Care Services, Mothercraft,
  West Neighbourhood House, East End Children's Centre, River Oak / Parent
  Resources (Gerrard only), Heartbeatz (Cliffcrest), More Than Child's Play,
  Abiona, Child Development Institute, Creating Together, Rumball, TMU
  (Ryerson), Yonge Eglinton (Central Eglinton), Scarborough Centre for Healthy
  Communities (an October to December flyer), South Riverdale, The 519 (from
  its program page), The Children's Storefront (from its public calendar feed).

Most agencies close for some or all of 19 December to 4 January. Where a
calendar names the closed days they are in `closed`, so the app shows nothing
on those days instead of the city's hours.

Could not be read, and why (take one quick look each month):

- Toronto Catholic District School Board (19 centres): its website shows a bot
  check to automated readers. A person has to open
  https://www.tcdsb.org/o/earlyyears/page/earlyon-program-overview and save the
  schedules.
- LAMP (9): its site says the EarlyON calendar is "coming online soon"; nothing
  for 2026.
- December not posted yet on 7 December: Delta (4, November still up), ENAGB
  (3, "no programs available"), Applegrove (2, November), Scadding Court (1,
  November), Syme-Woolner (1, September), Alexandra Park (1, a 2025 picture).
- No calendar on the agency's own site (social media, a sign-in system, or
  nothing): East York East Toronto Family Resources (3), TNO (3), Lumenus (2),
  Birchmount Bluffs (1), Day Care Connection (1), Native Canadian Centre (1,
  mobile program), Ojibiikaan (1, mobile program), Taibu (1).
- Found but too unclear to use:
  - Centre Francophone (3): https://centresonyva.com/ lists short activities
    (often one hour), not the hours the centres are open, so using it would
    make them look open far less than they are.
  - East Toronto Family Community Centre / Eastview (2): posts one week at a
    time and the pictures give no clock times.
  - Access Alliance (1) and YWCA (1): only a seasonal guide or flyer with
    standing hours that disagree sharply with the city's, and no holiday dates.

Open questions for a person: Malvern's flyer says closed 7 and 8 December
while its sign-up site offers sessions those days (the flyer was followed);
St. Lawrence (River Oak) has only a standing Wed to Fri flyer, so it shows no
sessions this month (the city's Tue/Thu/Sat hours look out of date).
