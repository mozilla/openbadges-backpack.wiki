## Signed

In the future we will support signed assertions, which will mean signing a
badge assertion with your private key and hosting a public key at a well
known, public URL. In the even more distant future, we will probably try to
support DNSSEC for public key discovery. For now, we only support Hosted
Assertions.

## Hosted

A hosted assertion is a file containing well-formatted JSON served with the
content-type `application/json`.

### Setting Content-Type

#### PHP
Do this before doing anything that starts a response (`echo`, `print`, etc.)

```php
header('Content-Type: application/json');
```

#### Django
`badge_manifest_json` should be already be a JSON string.

```python
HttpResponse(badge_manifest_json, mimetype='application/json')
```

#### Rails
`badge_manifest` is your hash containing the badge data. This will
automatically convert it to JSON for you.

```ruby
render :json => badge_manifest
```


#### Apache
*Note: this is for apache 2.x*

If you're hosting your assertions statically, save them as .json files and add
the following line to your httpd.conf

```conf
AddType application/json        json
```


#### Nginx
In your `server` context, add the following:

```conf
types {
  applications/json     json;
}
```

Read http://wiki.nginx.org/HttpCoreModule#types for more information.
