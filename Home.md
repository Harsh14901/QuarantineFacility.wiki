Welcome to the QuarantineFacility wiki!

Admin passwords

* admin:admin1234

## The following headers are essential to get a valid response when using `PATCH,PUT,POST,DELETE`

```
- Accept: application/json
- Authorization: JWT <string>
OR
- Cookie: <cookie>
```

Following users are enrolled
```
**DJANGO-ADMIN:**admin:admin1234
**CITY ADMIN** user{i}:password@123 ,i = {1,2}
**FACILITY ADMIN** fac_admin{i}:password@123 ,i={1..5}
```
The email-address of each user is `{username}@gmail.com` and is verified, hence authorization tokens can be granted.

For login endpoints see [https://django-rest-auth.readthedocs.io/en/latest/api_endpoints.html](https://django-rest-auth.readthedocs.io/en/latest/api_endpoints.html)