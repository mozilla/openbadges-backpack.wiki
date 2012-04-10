Technical Documentation below. Want to take a step back? Check out the [Displayer Onboarding Docs](https://github.com/mozilla/openbadges/wiki/Displayer-API).

The Displayer API is in active development.  This draft spec describes anticipated functionality and usage.

![Under Construction](http://i143.photobucket.com/albums/r132/Reuling_63/Gif/under-construction1w.gif)

Please send questions and comments to the [Google Group](https://groups.google.com/forum/#!forum/openbadges).

## REST Queries

Queries are http requests that return 'text/json' responses.  Queries are based on a users' userid.  All queries accept an optional <code>?callback=[function_name]</code> for JSONP style wrapping of responses.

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
