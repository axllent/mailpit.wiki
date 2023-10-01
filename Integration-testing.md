Depending on your requirements, frontend integration testing can be achieved via two methods:

1. Pull data via the API (see [API](API) documentation)
2. Return a rendered HTML or text version of an API via the web UI

To view either only the HTML or text versions of an email, append a `.html` or `.txt` to the URL generated via the frontend. This would typically be something like `http://localhost/view/b50f5a85-f0b6-4be7-8517-2c58d337b3b3.html` or `http://localhost/view/b50f5a85-f0b6-4be7-8517-2c58d337b3b3.txt`. The format is `<Mailpit URL>/view/<ID>.(html|txt)`.

For ease of use, you can also substitute the `<ID>` with `latest` to return the latest message instead, eg: `http://localhost/view/latest.html`.

## Notes
1. The HTML & text versions only return the message part, not any other data such as mail headers or attachments (you need to use the API for that).
2. URLs for attached inline images in the HTML part are modified to reference the Mailpit API so they load correctly on the frontend.
3. If a message does not contain a HTML message part, then a 404 is returned.
