## Day04 Katas
%dw 2.0
import * from dw::core::Strings
output application/json
---
{  "mapFunc":
    payload map ((value, index)-> {
    id: value.orderId,
    customer: value.customerId,
    linecount: sizeOf(value.lines),
    position: index + 1,
    //position2: $$ + 1,
    total: sum (value.lines map ( ($.quantity * $.unitPrice)))

}),

"filterfunc": (payload filter((value, index)-> (value.status != "NEW"))).orderId,
"filterObj": payload[0] filterObject ((value, key, index) -> (value is String)),
"mapObj": (payload[0]- "lines") mapObject (
    (value, key) -> {
        (upper(key as String)):value
        })
}


// payload map {
//     position: $$ + 1,
//     id: $.orderId
// }


<!-- [
  {
    "orderId": "1001",
    "customerId": "C-42",
    "status": "PAID",
    "lines": [
      { "sku": "TSHIRT-M", "quantity": 2, "unitPrice": 15 },
      { "sku": "MUG-01", "quantity": 1, "unitPrice": 10 }
    ]
  },
  {
    "orderId": "1002",
    "customerId": "C-77",
    "status": "SHIPPED",
    "lines": [
      { "sku": "CAP-RED", "quantity": 3, "unitPrice": 12 }
    ]
  },
  {
    "orderId": "1003",
    "customerId": "C-42",
    "status": "NEW",
    "lines": [
      { "sku": "MUG-01", "quantity": 4, "unitPrice": 10 },
      { "sku": "CAP-RED", "quantity": 1, "unitPrice": 12 }
    ]
  }
] -->