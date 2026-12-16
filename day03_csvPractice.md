%dw 2.0
output application/csv separator= ";"
---

 payload.lines map {
    "SKU": $.sku,
    "Qty": $.quantity,
    "Unit Price": $.unitPrice
}


//csv to json
<!-- %dw 2.0
output application/json
---
payload map {
    sku: $.sku,
    quantity: $.quantity as Number,
    unitPrice: $.unitPrice as Number
} -->