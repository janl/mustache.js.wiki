# Callouts
The purpose of this document is to note any gotchas that might be encountered using mustache, and offer suggested workarounds.

## jQuery
The demo contains this bit of code: 

    {{^repo}}No repos :({{/repo}}

This trips jQuery up.  The safest way to avoid this issue is to make sure all of your templates are wrapped in an outer tag.  So the previous example would look like this:

    <div>{{^repo}}No repos :({{/repo}}</div>

or this:

    {{^repo}}<span>No repos :(</span>{{/repo}}
