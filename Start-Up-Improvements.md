# Focus on Memory Use

I want to be able to [cache the calculated data](https://github.com/bolsinga/site/issues/1252) (ie various rankings, sort tokens, processed Music data). Then this data will be able to be used right on launch. Then if the downloaded data is newer, new data would be re-calculated.

At first I decided I wanted to make this data smaller. The [`Digests`](https://github.com/search?q=repo%3Abolsinga%2Fsite+path%3A%2F%5B%5E%2B%5DDigest.swift%2F&type=code) in the code had some redundancy, I only wanted them to have what was necessary to display the information, and link to what it needed to link to. Originally I created them so that views would not have to look things up on display. They wound up having more data than necessary. I pruned them down to what was required.

All this data is computed at launch, right after the full set of data is pulled from the server. This application is very "optimistic". It will get all of the complete shows data from the network, convert it, and preprocess some data for faster sorting and ranking at runtime. It doesn't "care" if it takes long. It was a choice to be very simple versus being complicated to speed things up. All of this work is done before the UI is shown, while the first spinner happens. It's been pretty fast (even from the first version).

However a programmer is never satisfied, and I wanted to look into how I could improve it.

# Use The Tools!

So of course, in classic programmer style, I first just tried doing things to make the structured data look smaller by intuition. This worked for awhile. 

However then I wanted to really measure. So I used Apple's terrific tool, [Instruments](https://developer.apple.com/tutorials/instruments). I made a local edit to the program so that it would `exit(0)` [right after creating the processed data](https://github.com/bolsinga/site/blob/57ecbee74ceda5f5828c90196b85e52e14211564/Sources/Site/Music/SiteModel.swift#L37). This way the program would always stop in the same place, all the data would be processed, and nothing else would be able to affect the measurements.

I decided to use macOS, since the launch cycle is fastest there (no syncing the program from the mac to the phone or simulator required). 

In Instruments, I used the memory allocation tool. In particular, I wanted to watch the memory that was "Created & Destroyed". This gives insight into work that is done, but then thrown away.

Then I learned something I didn't expect. I saw lots of arrays of `Show` that were being thrown away! I was surprised to see this. It was about 25 MB of data! Instruments allows you to examine the call stack (sort of like the step-by-step directions) to where this was occurring.