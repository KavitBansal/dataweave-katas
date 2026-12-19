## Day04 Katas
%dw 2.0
var prices = { "TSHIRT-M": 15, "MUG-01": 10, "CAP-RED": 12 }
output application/json
---
{
"map": 
payload map ((value, index)->
{   
    "index": index+ 1,
    "id": value.orderId,
    "customer": value.customerId,
    "totalLines": sizeOf(value.lines),
    "total": sum(value.lines map ((line)-> line.quantity * line.unitPrice))
    
}),
"map2":
payload map {
    "pos": $$ + 1,
    "id": $.orderId
},

"filter":
(payload filter (($.status != "NEW"))).orderId,

"filterObject":
payload[0] filterObject ($ is String),

"mapObject":
(payload[0]- "lines") mapObject ( (upper($$)): $ ),

"pluck":
prices pluck ((value, index)-> {
    "sku": index,
    "price": value
}),

"reduce":
//8: Return the total quantity across every line of every order, using flatten and reduce (no sum).
flatten(payload.lines) reduce ((value, acc=0)-> value.quantity + acc),

"reduce2":
//9: reduce into an object (hard). Build an object of SKU → total quantity with reduce, without groupBy. This is a classic interview question.
flatten (payload.lines) reduce ((item, acc = {}) -> 
    (acc- item.sku) ++ { ( item.sku): (acc[(item.sku)] default 0 )+  item.quantity }) ,

"reduce3":
//10:reduce without a starting value. Find the highest order total with reduce, giving the accumulator no initial value.
(payload map sum($.lines map ((v)-> (v.quantity * v.unitPrice)))  reduce ((item, accumulator) -> if(item > accumulator) item else accumulator )),

"groupBy":
(payload groupBy ((item, index) -> (item.customerId))) mapObject ((value, key, index) -> (key): value.orderId),

"groupBy2":
//12:Totals per customer. Return each customer's total spend across all their orders. Another interview favorite.
payload groupBy ($.customerId) mapObject ((value, key, index) -> 
 (key): sum(flatten(value.lines) map ((v1)-> v1.quantity * v1.unitPrice))
),

//distinctBy sku
"uniqueSku": (flatten(payload.lines) distinctBy ((item, index) -> item.sku)) map $.sku,

//distinctBy customer's orders
"customerSku": flatten(payload map ($.lines map ((value)->
    {
        "customer": $.customerId,
        "sku": value.sku
    }))) distinctBy ((item, index) -> item.sku ),

//orderBy biggest order first
    "biggestOrder": (payload map ((order) ->
    {
    "orderId": order.orderId,
    "total": sum(order.lines map ((value)-> value.quantity * value.unitPrice))
    })) orderBy -($.total),

//joinBy
    "joinBy": payload[0].lines.sku joinBy  ", ",

//splitBy
    "splitBy":  (payload[0].lines.sku joinBy  ", ") splitBy  (" "),

//zip
    "zip": payload.orderId zip orderTotal,

//summary using var, fun and do block

    "order": sizeOf(payload),
    "units" : sum(allLines.quantity),
    "revenue": sum(allLines map ((order)-> lineTotal(order))),
    "topsku":
    do
    {
        var d= allLines groupBy ($.sku )
        ---
        (d pluck ((item, index)-> {
            sku: index,
            item: sum(item.quantity)
        }) orderBy -($.item))[0].sku
    }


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