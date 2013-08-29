Technical Documentation below. Want to take a step back? Check out the [Displayer Onboarding Docs](https://wiki.mozilla.org/Badges/Onboarding-Displayer).

Please send questions and comments to the [Google Group](https://groups.google.com/forum/#!forum/openbadges-dev).

## Note about XSS

We send the assertion exactly as we received it, without any escaping or sanitization. You will want to do context-relevant escaping of any fields you plan on putting into your HTML. [Read more about Cross Site Scripting at the Open Web Application Security Project site](https://www.owasp.org/index.php/Cross-site_Scripting_%28XSS%29).

## Converting email → user ID

We avoid using email directly in the displayer API to discourage hardcoding email addresses. Instead, we use the internal userID and provide a conversion service at http://beta.openbadges.org/displayer/convert/email. Here are some examples using `curl` (with irrelevant response headers omitted):

```bash
$ curl -i -X POST -d "email=brian@mozillafoundation.org" http://beta.openbadges.org/displayer/convert/email
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"status":"okay","email":"brian@mozillafoundation.org","userId":21}
```

```bash
$ curl -i -X POST -d "email=nonexistant@example.com" http://beta.openbadges.org/displayer/convert/email
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"status":"missing","error":"Could not find a user by the email address `nonexistant@example.com`"}
```

```bash
$ curl -i -X POST -d "snailmail=what@example.com" http://beta.openbadges.org/displayer/convert/email
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{"status":"invalid","error":"missing `email` parameter"}
```

You can also hit http://beta.openbadges.org/displayer/convert/email in your browser for a user interface.

## REST Queries

Queries are http requests that return `application/json` responses.  Queries are based on a users' userid.  All endpoints send Cross-origin Resource Sharing headers, so you can use XHR requests directly; however, if preferred or necessary, all queries accept an optional <code>?callback=[function_name]</code> for JSONP style wrapping of responses.

A backpack user can expose groups of badges as public groups.  A users public groups are listed in JSON format at, <code>/displayer/[userid]/groups.json</code>.  An example response,

    {    
      'userid' : 123456,
      'groups': [{ 'groupid': 123456,
                  'name'   : "My very fancy group",
                  'badges' : 12
                }, ...

A list of badges in a public group is exposed through the call, <code>/displayer/[userid]/group/[groupid].json</code>. An example response,

    {
      'userid'  : 123456,
      'groupid' : 123456,
      'badges'  : [{ 'badge assertion goes here' }]


## Widgets

Widgets to display badges on a users' collection of sites should use the JSON feeds above as a data source.

## Example
If you're using [openbadges.org](http://beta.openbadges.org/backpack/login) as your backpack, you can use [badgewidgethack](http://badgewidgethack.org/) to get embed code to display your badges on a site.

Follow the instructions on badgetwidgethack to get your Mozilla Open Badge Infrastructure user ID and enter it to retrieve the embed code, which looks like this:
```html
<div id="bhwidget">…</div>

<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js"></script>

<script type="text/javascript">
var url = "http://beta.openbadges.org/displayer/5797/group/1957.json";
$.getJSON(url, function(data) {
  var i = 0;
  var widgetcode = "<table>";
  while (i < data.badges.length < 4) {
    var badgeName = data.badges[i].assertion.badge.name;
    var imgUrl = data.badges[i].assertion.badge.image;
    var critUrl = data.badges[i].assertion.badge.criteria;
    var assertUrl = data.badges[i].hostedUrl;
    widgetcode = widgetcode + "<tr><td align='center'>";
    widgetcode = widgetcode + "<a href='" + assertUrl + "'><img src='" + imgUrl + "' width='50' height='50' border='0'/></a><br /><a href='" + critUrl + "'>" + badgeName + "</a>";
    widgetcode = widgetcode + "</td></tr>";
    i += 1;
    if (i === data.badges.length || i === 3) {
      widgetcode = widgetcode + "</table>";
      document.getElementById("bhwidget").innerHTML = widgetcode;
      return;
    }
  }
});
</script>
```

Make sure that you have assigned at least one badge to a public group at [openbadges](http://beta.openbadges.org/backpack/login) or else badgewidgethack won't find anything to display.