When your login fails with a generic "XMLHttpRequest error" it's worth looking into the web browser's console.

## Blocked by CORS on Misskey instances

It might mention something around the lines of:

> Access to XMLHttpRequest at 'https://instance.example/api/signin' from origin 'https://craftplacer.moe' has been blocked by CORS policy.

This means that the instance's web server is not configured to let your web browser send to that server while being on https://craftplacer.moe/. This is because Kaiteki is sending requests to an endpoint only intended for the official frontend to use (Kaiteki currently doesn't implement OAuth etc.).

As this is a web browser security feature it won't be easily circumventable and it's easier to ask the instance owners to consider tweaking their web server settings if Kaiteki Web *has* to work on the instance.