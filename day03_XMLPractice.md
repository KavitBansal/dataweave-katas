%dw 2.0
output application/xml
ns ord https://example.com/orders
---
{
    //json to xml katas
    ord#order @(id: payload.orderId, status: payload.status): {
    ord#customer @(id: payload.customer.id):payload.customer.name,
    ord#email: payload.customer.email,
    ord#notes: "Gif wrap <please" as CData
   }
}


//xml to json
<!-- %dw 2.0
output application/json
---
{
  "orderId": payload.order.@id,
  "customerId": payload.order.customer.@id,
  "customer": payload.order.customer,
  "firstQty": payload.order.items.*item[0],
  "allQty": payload.order.items.*item,
  "skus": payload.order.items.*item map $.@sku,
  "totalQty": sum(payload.order.items.*item map ($ as Number))
} -->
    


//xml example
<!-- <library xmlns:bk="http://example.com/books" name="City Library">
  <bk:book id="b1" lang="en">
    <title>DataWeave Basics</title>
    <price>25</price>
    <tags><tag>mule</tag><tag>dw</tag></tags>
  </bk:book>
  <bk:book id="b2" lang="fr">
    <title>Integration Patterns</title>
    <price>40</price>
    <tags><tag>api</tag></tags>
  </bk:book>
</library> -->

<!-- %dw 2.0
output application/xml
---
{   library: {
    "title": payload.library.@name,
    "allTitles": payload.library.*book map $.title,
    "totalPrice": sum(payload.library.*book map ($.price as Number)),
    "catalog": {
    (payload.library.*book map 
    entry @(code: $.@id): $.title)   
    },
     "notes": "Use <dw> tags" as CData
}

// "json":payload.library.*book map {
// "id": $.@id,
// "lang": $.@lang,
// "title":$.title,
// "price":$.price as Number,
// "tag": $.tags.*tag
// }

} -->

