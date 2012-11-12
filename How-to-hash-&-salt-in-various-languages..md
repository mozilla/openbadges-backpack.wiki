## PHP
```php
<?php
function hashEmailAddress($email, $salt) {
  return 'sha256$' . hash('sha256', $email . $salt);
}
?>
```

## Ruby
```ruby
require 'digest'
def hashEmailAddress(email, salt)
  'sha256$' + Digest::SHA256.hexdigest(email + salt)
end
```

## Python
```python
import hashlib
def hashEmailAddress(email, salt):
    return 'sha256$' + hashlib.sha256(email + salt).hexdigest();
```

```python
#!/usr/bin/python
import hashlib
email = raw_input('Email address? ')
salt = '#ioe12'
hash = hashlib.sha256(email + salt)
print (salt.encode('hex'), hash.hexdigest())
```

## Node.js
```js
var crypto = require('crypto');
function hashEmailAddress(email, salt) {
  var sum = crypto.createHash('sha256');
  sum.update(email + salt);
  return 'sha256$'+ sum.digest('hex');
}
```