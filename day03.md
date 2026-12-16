## Kata01
%dw 2.0
import capitalize from dw::core::Strings
import * from dw::core::Dates
output application/json skipNullOn = "everywhere"
---
{   // Selector Katas
    name: payload.customer.name,
    email: payload.customer.email,
    skus: payload.lines.sku,
    totalQty: sum(payload.lines.quantity),
    first: payload.lines.sku[0], 
    last: payload.lines.sku[-1], 
    firstTwo: payload.lines.sku[0 to 1],

    //filter Katas
     filterselector: payload.lines[?($.quantity >= 2)].sku,
    // filterselector2: payload.lines[?($.df == null)].k,
    // a: payload.lines[?($.sku == "CAP-RED")].unitPrice,
    // b: payload.lines[?($.quantity >= 3)].sku[0],
    // c: payload.lines[?($.quantity >= 2 and $.unitPrice > 12)] map {"sku": $.sku, "price": $.unitPrice},
    allskus: payload..sku,
    allids:payload..id,
    // everyemail: payload..email,
    // everyqty: payload..quantiy

    //fallback and null katas
    notes: payload.notes default "NONE",
    coupon: payload.coupon default "NO_COUPON",
    hasCoupon: payload.coupon?,
    shipping: if (payload.status == "PAID") "READY TO SHIP" else "WAITING FOR PAYMENT",
    vip: (sum(payload.lines.quantity)) > 5,
    orderId: payload.orderId,
    coupon: payload.coupon,
    notes:payload.notes,

    //string katas
    upperName: upper(payload.customer.name),
    displayName: capitalize(payload.customer.name),
    // dN: (payload.customer.name splitBy  " ") map capitalize($) joinBy " ",
    firstName: (payload.customer.name splitBy  " ")[0],
    emailDomain: (payload.customer.email splitBy  "@")[1],
    // emailDomain: (payload.customer.email) substringAfter "@",
    greeting: "Hi " ++ capitalize(payload.customer.name) ++ "!",
    nameLength: sizeOf(payload.customer.name),

    //number katas
    "lineTotal": ((payload.lines[0].quantity) * (payload.lines[0].unitPrice)) as String {format: "0.00"}, 
    "rounded": round(payload.lines[1].unitPrice), 
    "maxPrice": max(payload.lines.unitPrice), 
    "totalQty": sum(payload.lines.quantity),

    //date-time katas
    "created": payload.createdAt as DateTime,
    "createdDate": payload.createdAt as DateTime as String{format: "yyyy-MM-dd"},
    "weekday": (payload.createdAt as DateTime) as String {format: "EEEE"},
    "deliverBy": ((payload.createdAt as DateTime) + |P5D| )as String {format: "MMM d,yyyy"},
    "newYork": payload.createdAt as DateTime >> "America/New_York",

    //type coercion katas
     "qty": "42" as Number, 
    "active": "true" as Boolean, 
    "orderNo": 1001 as String,
    "shipDate": "07/12/2026" as Date {format: "dd/MM/yyyy"},
    "usFormat": ("07/12/2026" as Date {format: "dd/MM/yyyy"}) as String {format: "MM/dd/yyyy"}

}
