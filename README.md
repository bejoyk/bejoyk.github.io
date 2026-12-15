# bejoyk.github.io
RealtorBejoy.com — Bejoy Koshy REALTOR site

## IndexNow

`adbe7554dd846938c02026ff6feb7191.txt` at the site root contains the IndexNow key and nothing else. After that file is live, submit changed URLs yourself (this repo does not ping IndexNow):

```
curl -s -X POST "https://api.indexnow.org/indexnow" -H "Content-Type: application/json; charset=utf-8" -d '{"host":"www.realtorbejoy.com","key":"adbe7554dd846938c02026ff6feb7191","keyLocation":"https://www.realtorbejoy.com/adbe7554dd846938c02026ff6feb7191.txt","urlList":["https://www.realtorbejoy.com/"]}'
```
