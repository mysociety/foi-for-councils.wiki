## Listing published requests with curl

```
curl --silent \
     --header "Content-Type: application/json" \
     --request POST \
     --data '{"username":"REDACTED","key":"REDACTED","rt":"published","startdate":"2018-01-01","enddate":"2018-07-19"}' \
     https://api.infreemation.co.uk/live/foi/ | jq '.'
```