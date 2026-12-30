# Headless publishing

Use separate hostnames for WordPress and the public site. The plugin rejects links to the WordPress hostname, including other paths and ports.

Enable **Headless publishing** in the publishing settings when a separate worker deploys your public site. Set up the worker first. Without it, announcements will wait indefinitely. Keep Auto Publish and Force Publish off if editors choose which articles to announce.

Editors use the existing category and publishing controls. Scheduled posts wait until WordPress publishes them. For an article that's already live, save any edits before clicking **Publish to Discourse**. Reload the editor after deployment to see the topic link or error. Comments are independent.

## Worker contract

Use authenticated WordPress REST requests over HTTPS or dispatch the same routes locally with `rest_do_request()` as an authorized WordPress user. For local calls omit the `/wp-json` prefix. The worker needs `manage_options` and permission to edit the post. Keep its credentials on the server. It needs no Discourse key.

1. Poll `GET /wp-json/wp-discourse/v1/deployments` **before exporting content**, including on cycles with no site changes. The response is an array of pending requests, for example `[{"id":42,"revision":"3e26c086-08ae-42f7-8ffa-a69ad09fb579"}]`. The opaque revision identifies a request, not a WordPress revision ID.
2. Carry that revision through the build. Confirm that this exact article and its assets are publicly accessible in the active release. Reuse an already live article only if it matches the current source. Never pair an older build with a freshly fetched token. Send nothing for failed, preview or superseded builds.
3. POST JSON to `/wp-json/wp-discourse/v1/deployments/42` with the public canonical URL and the rendered article fragment. Resolve links and images to absolute public URLs. Exclude navigation, comments and private resources. The fragment replaces the usual excerpt or full post and is sanitized with `wp_kses_post`.

```json
{
  "revision": "3e26c086-08ae-42f7-8ffa-a69ad09fb579",
  "url": "https://www.example.com/news/launch/",
  "html": "<p>Our latest release.</p><img src=\"https://www.example.com/assets/cover.abc.jpg\" alt=\"Cover\">"
}
```

Discourse interprets the article as Markdown. Send compact HTML without blank lines or leading indentation that could turn it into a code block. Remove scripts and styles including their contents before submission. Replace iframes with bare embed URLs on their own lines. Put the actual public image URL in `src` because responsive or lazy-loading attributes may be stripped.

Success returns the topic `permalink`. A 409 means the request is stale, already claimed or ineligible. Discard it. Correct invalid input (400) or retry a busy publisher (503) with the same token. After a timeout, check the pending list before retrying. Once a send begins, the token is consumed even if Discourse returns an error. A Discourse error or moderation notice (500) should be reported separately from deployment success. Do not automatically resubmit it. Check for an existing topic before requesting another publication. Use **Link to Existing Topic** if the forum received the post but WordPress never received the response.
