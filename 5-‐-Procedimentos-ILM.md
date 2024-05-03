```yaml
PUT _index_template/sales
{
  "index_patterns": ["vendas-*"], 
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "Category": {
          "type": "keyword"
        },
        "City": {
          "type": "keyword"
        },
        "Country": {
          "type": "keyword"
        },
        "CustomerName": {
          "type": "keyword"
        },
        "DaystoShipActual": {
          "type": "long"
        },
        "DaystoShipScheduled": {
          "type": "long"
        },
        "Discount": {
          "type": "double"
        },
        "OrderDate": {
          "type": "date",
          "format": "iso8601"
        },
        "OrderID": {
          "type": "keyword"
        },
        "OrderProfitable": {
          "type": "keyword"
        },
        "PostalCode": {
          "type": "long"
        },
        "ProductName": {
          "type": "text"
        },
        "Profit": {
          "type": "long"
        },
        "ProfitRatio": {
          "type": "double"
        },
        "Quantity": {
          "type": "long"
        },
        "Region": {
          "type": "keyword"
        },
        "Sales": {
          "type": "long"
        },
        "SalesForecast": {
          "type": "long"
        },
        "SalesaboveTarget": {
          "type": "keyword"
        },
        "SalesperCustomer": {
          "type": "double"
        },
        "Segment": {
          "type": "keyword"
        },
        "ShipDate": {
          "type": "date",
          "format": "iso8601"
        },
        "ShipMode": {
          "type": "keyword"
        },
        "ShipStatus": {
          "type": "keyword"
        },
        "State": {
          "type": "keyword"
        },
        "Sub_Category": {
          "type": "keyword"
        },
        "latitude": {
          "type": "double"
        },
        "location": {
          "type": "geo_point"
        },
        "longitude": {
          "type": "double"
        }
      }
    },
    "settings": {
      "index": {
        "number_of_shards": "1",
        "number_of_replicas": "1"
      }
    }
  }
}
``` 