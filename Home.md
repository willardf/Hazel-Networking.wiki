Welcome to the Hazel-Networking wiki!

I'm mostly creating this page so I have somewhere to jot down thoughts. I'll be sure to clean it up later.

## Roadmap

* Gonna remove TCP again and readd Fragmented RUDP. The Readme suggests it doesn't exist, but I needed a reliable, fragmented transport, and TCP seemed easier to implement. I'm not sure I was right, but regardless, I view Hazel as a UDP-only library, so I should stick with that.

That honestly might be it. I will consider suggestions, but I feel that most reliability settings are just as easily and effectively added in at a higher level. (Add a counter and ignore previous packets for ordered-unreliable, etc).

New features will be considered as well, but Hazel already does RUDP well. What's more to want?
