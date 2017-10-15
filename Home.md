# mw4-example-crm shows how you can implement Spring Hateoas (REST MM3), Multi-tenant application

* You may need: HTTPie

# Build and run
```
mvn spring-boot:run
```

# Test without UI

 Post a customer first
```
http localhost:8080/customer name="jjy"
```
 will show a result like this:

```
{
    "_links": {
        "customer": {
            "href": "http://localhost:8080/customer/1"
        }, 
        "self": {
            "href": "http://localhost:8080/customer/1"
        }
    }, 
    "address": null, 
    "name": "jjy"
}
```
Then, your customer's URI is 'http://localhost:8080/customer/1'

Post a ticket which raiser is the customer you added earlier by referencing the URI (not the contents):
```
http localhost:8080/ticket content="test" raiser="http://localhost:8080/customer/1"
```

You can confirm the two record has been aggregated:
```
{
    "_links": {
        "raiser": {
            "href": "http://localhost:8080/ticket/2/raiser"
        }, 
        "self": {
            "href": "http://localhost:8080/ticket/2"
        }, 
        "ticket": {
            "href": "http://localhost:8080/ticket/2"
        }
    }, 
    "content": "test", 
    "issueDate": null, 
    "status": null, 
    "type": null
}
```

As you can see, when you get the raiser (customer information) from the client-side (javascript), you have to invoke ajax call one more time:

```
http http://localhost:8080/ticket/2/raiser
```



