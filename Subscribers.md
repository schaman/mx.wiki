Subscribers view allows filtering. To filter records, write a filtering query in the search field.

## Filtering query

Filtering query is a set of conditions delimited by space.

E.g: `email:someone@example.com` or `list:1 deleted:false`

## Supported conditions

* `email:someone@example.com`
* `list:1` where `1` is a mailing list id
* `list:none` to get subscribers not subscribed to any list
* `limit:500` where `500` is a result row count limit
* `deleted:false` except deleted
* `confirmed:false` except confirmed
