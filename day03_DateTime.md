%dw 2.0
import * from dw::core::Dates
var d= |2026-12-14T11:43:00-05:00|
var epsec= 1797266741000
output application/json
---
{
now: now(),
epohSec: now() as Number,
revspsec: epsec as DateTime,
today: today(),
yesterday: yesterday(),
tom: tomorrow(),
year: d.year,
month:d.month,
date:d.date,
hour:d.hour,
min:d.minutes,
sec:d.seconds,
dayofweek: d.dayOfWeek,
dayOfYear: d.dayOfYear,
qrtr: d.quarter,
Offsetsec: d.offsetSeconds,

da: "2020-12-12" as Date ,
dTZ: "2020-12-01T12:09:00-05:00" as DateTime,
f1: "12/13/2026" as Date {format : "MM/dd/yyyy"},
f2: "13-Dec-2026" as Date {format: "dd-MMM-yyyy"},
f3: "2026-12-13 18:30:00" as LocalDateTime {format: "yyyy-MM-dd HH:mm:ss"},
f4: "12/13/2026 6:30 PM" as LocalDateTime {format: "MM/dd/yyyy h:mm a"},


us: d as String {format: "MM-dd-yyyy"},
long: d as String{ format: "EEEE, MMMM dd, yyyy"},
short: d as String {format: "dd MMM yyyy"},
clock: d as String {format: "hh:MM a"},
iso: d as String{ format: "yyyy:dd:MM'T'HH:mm:ssXXX"},

usClock: d >> "America/New_York",
utc: d >> "UTC",
ind: d >> "Asia/Kolkata",

c1: |2026-12-14| + |P5D|,
c2: |2026-12-14| - |P5D|,
c3: |2026-12-14| + |P1M|,
c4: |2026-12-14| + |P1Y1M1D|,
c5: |2026-12-14T12:45:00-05:00| + |PT1H20M00S|,

  "orderDate": "13/12/2026" as Date {format: "dd/MM/yyyy"} as String {format : "yyyy-MM-dd"},
  "placedAt": "2026-12-13T18:30:00-05:00" as DateTime as String {format: "EEEE"},
  "IndTime":( "2026-12-13T18:30:00-05:00" as DateTime )>> "Asia/Kolkata",
  "createdEpoch": 1797204600 as DateTime >> "America/New_York",
  "30AfterOrder": "13/12/2026" as Date {format: "dd/MM/yyyy"} + |P30D|,
  "days": daysBetween("13/12/2026" as Date {format: "dd/MM/yyyy"} , |2027-01-01|),
  "dob": "1997-05-20",
  "invoices": ["12/13/2026", "02/01/2027", "11/30/2026"],

  "hh": (payload.invoices orderBy ($ as Date{format: "MM/dd/yyyy"}))[-1 to 0],

   "deliveryDate": ((payload.createdAt as DateTime ) + |P5D| ) as String {fromat: "MMM d,yyyy"},  

}


//practice katas
// 1.  orderDate as an ISO date → "2026-12-13"
// 2.  The weekday name of placedAt → "Sunday"
// 3.  placedAt in India time → "2026-12-14T05:00:00+05:30"
// 4.  createdEpoch in New York time → "2026-12-13T18:30:00-05:00"
// 5.  The date 30 days after orderDate → "2027-01-12"
// 6.  Days from orderDate to Jan 1, 2027 → 19
// 7.  The age on Dec 13, 2026 of someone born on dob → 29
// 8.  invoices sorted newest first, still as MM/dd/yyyy text → ["02/01/2027", "12/13/2026", "11/30/2026"]









