Note: 0.1.0 was the first version you can import into, but you can use the
0.1.0 client to dump a 0.0.9 store.

To facilitate export and import data between stores the supervisor exposes two
endpoints:

- POST `/import` which takes the literal JSON of a frame and imports it as-is:
  that is it preserves the frame's `id` and content `hash`-- it doesn't care if
  there's actually an item in the CAS for that hash.

- POST `/cas` which stores the post body in the CAS and returns it's content
  hash.

`xs.nu` has two commands to make use of these endpoints:

- `.dump <path>` exports the store at `$env.XS_ADDR` to `<path>`
- `.load <path>` imports the dump at `$env.XS_ADDR` to `<path>`

Example:

```sh
$ with-env {XS_ADDR: $"https://andy:($AUTH_TOKEN)@ndyg-xs-expose-andy-beta.platform.beta.sidepro.app"} { .dump 20241205 }
$ with-env {XS_ADDR: "./store"} { .load 20241205 }

$ ^find ./20241205
./20241205
./20241205/cas
./20241205/cas/c2hhMjU2LWw2MVVIZUg5NE1mRENlWFBhS2RwZlQzM2xDNTkyN2NyRGh5Rk9TMnk1bUE9
./20241205/cas/c2hhMjU2LXdKODY2Q3VRYnh1b0xnMlByZlBDcTBlVXJ4Z0ZaMXp6bllUUTlsZWl2WEk9
./20241205/cas/c2hhMjU2LU16dUtoQkJOTFhCSW92Z3NDT0RzcitmNmtiRXhTQi92NmRhRXBsckJva1E9
./20241205/cas/c2hhMjU2LUFXWnc0T2hKUXcvcGV3cWZFL3c2b0VDRzNBSHEyWTV6a2g3VkNvSVNVSTg9
./20241205/cas/c2hhMjU2LTlMVEZIYUJCa0tjODRvdWVIaXhxTFJwcFZhR01zMjZiSFpaZlpVdHZ0WXM9
./20241205/cas/c2hhMjU2LUxDYTBhMmoveG8vNW0wVThIVEJCTkJOQ0xYQmtnNytnK1lwZWlHSm01NjQ9
./20241205/cas/c2hhMjU2LTFaYmRvMFFEbWlHbG05L1Q2WkNmS0tNMVV0M0RqSTEybmZPN3VaMWNoRTQ9
./20241205/cas/c2hhMjU2LXdTdVNEeDUxbFJZQ2c2c3p5anQwY2hlR2UyN0srNVlLWjJTUVFTN203bUE9
./20241205/cas/c2hhMjU2LXRHc0s1UDRpOEhxd0JyWTRHRW12c2k0QjcwNXJ1bENnME93Q2JNNkpkZDg9
./20241205/cas/c2hhMjU2LUNUUUJQeWFFT0xQamNsVmpZamcvOFRUUlhmZmVpWmFJVThORHJHa3dFMFk9
./20241205/cas/c2hhMjU2LW04a1J3dkM4MzhJWUxpbmVRM29jcGxHT3ZRWjZ0ZDhCSzZnbUdhUnFMOUE9
./20241205/cas/c2hhMjU2LUVQWEpaRlpGcnE2TW9CTFdRWmJmQys3N2EyOVh3bFhTSzdHWnRrTjVyWE09
./20241205/cas/c2hhMjU2LUFCZjNoK3B1R05SQ2ZyWGd3ZEpBZStKWW8rb093emNUcXhoeHEvUDdiWGM9
./20241205/cas/c2hhMjU2LUhYQnYzdndkS1JNeGo3Yk5jWUpWNW1GOHdaN3piSFl5NXdpaWdFd3NLcU09
./20241205/cas/c2hhMjU2LVJGeXpncGh5a3FiVW9UdC9uWDllbGczYWJtT1lUWFlnRVFseDFiaVQ5Y3c9
./20241205/cas/c2hhMjU2LXlMd2xoczNZZk5iNWNQeENZc1M3eEpGbGdSZUlnbCs4RzZNMmEvM2tWQk09
./20241205/cas/c2hhMjU2LVJZdDJEVWFGYkQ3VFdFOUFQVExTTUJiTmtmS1JqdWY4YzhmbDNpSHJmRTg9
./20241205/frames.jsonl
```
