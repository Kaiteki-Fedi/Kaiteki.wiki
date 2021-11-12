When your login fails with a generic "XMLHttpRequest error" it's worth looking into the web browser's console.

## Requests blocked by CORS

Currently it most Misskey and Mastodon instances are rejecting requests on [kaiteki.craftplacer.moe](https://kaiteki.craftplacer.moe/) with messages like:

> Access to XMLHttpRequest at 'https://instance.example/api/signin' from origin 'https://craftplacer.moe' has been blocked by CORS policy.

This means that the instance's web server is not configured to let your web browser send to that server while being on https://craftplacer.moe/.

As this is a web browser security feature it won't be easy to circumvent and it might easier to ask the instance owners to consider tweaking their web server settings if Kaiteki Web *has* to work on the instance.