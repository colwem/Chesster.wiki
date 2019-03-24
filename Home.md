Advice for fixing the watcher.

```
@joepie91 colwem: but yeah, the reason I recommend bhttp is because it also tends to take a lot of time and effort debugging issues in hand-rolled http code, so if there's no specific reason to be using the `http` API, it saves everybody involved a lot of time to just use a higher-level library
[18:03] @joepie91 and to replace the code that is causing issues
[18:03] colwem Alright thank you very much.
[18:04] colwem What would be your recomendation for a high level simple request library that returns a promise?
[18:04] @joepie91 colwem: in your case, it looks like you're erroneously assuming that only a single chunk event will be emitted containing all the data
[18:04] @joepie91 colwem: bhttp, as linked :)
[18:04] @joepie91 (which I wrote, for the reasons set out in the README)
[18:06] colwem Not sure what you mean.  let me explain what we expect.  This request returns a sequence of json representing a chess game.  they may be 5 min appart or 5 hours apart.  Every time a "game" is issued it should be completely contained in 'chunk'.  we should never get 2 games.
[18:06] colwem Or at least that's waht the code is assuming.
[18:06] @joepie91 colwem: this is not how the streams API works
[18:06] colwem I didn't write it. I don't understand it wor why it works.
[18:07] @joepie91 a chunk is a series of one or more bytes
[18:07] @joepie91 there are no guarantees about its size or how much of the total data stream it constitutes
[18:07] @joepie91 so code that consumes a chunk event and assumes it will be a full response, is wrong
[18:07] colwem can you look at this https://lichess.org/api#operation/gamesByUsers documentation and thell me how you think it's supposed to be used?
[18:07] @joepie91 code that consumes a chunk event and assumes it will be cut off exactly at a delimiter on the sending end, is also wrong
[18:08] @joepie91 "Games are streamed as ndjson, i.e. one JSON object per line."
[18:08] @joepie91 so the correct approach would be to have a streaming response, feed that through a `split` transform stream, then parse each resulting item
[18:08] @joepie91 (bhttp can also deal with streams)
[18:09] @joepie91 there's absolutely no guarantee whatsoever that the `chunk` events emitted by the HTTP response constitute exactly one JSON string :)
[18:09] @joepie91 which is why you need the `split` stream, which transforms the byte stream into a stream of lines, neatly cut off at each newline
[18:09] colwem Yeah, this was my intuition upon first seeing the code but it's beein working in production for a few years so I just assumed it must work.
[18:09] @joepie91 that would be coincidence more than anything
@joepie91 actually, there are ndjson stream parsers on npm too
[18:11] @joepie91 colwem: so, try `bhttp` with {stream: true} + a module off npm for ndjson stream parsing
[18:11] @joepie91 and you should get a neat stream of JSON objects
@joepie91 searching for 'stream chunk' or 'stream batch' should probably get you some options
```