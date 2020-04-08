Welcome to the QuarantineFacility wiki!

Admin passwords

* admin:admin1234

## The following headers are essential to get a valid response when using `PATCH,PUT,POST,DELETE`

```
- Accept: application/json
- Authorization: Basic <user:pass>(in base64 encoding)
```

**Note:** The string "user:pass" is encoded to base64.
Presently `admin:admin1234` to base64 gives `YWRtaW46YWRtaW4xMjM0`