# [Apple App Store](https://itunes.apple.com/en/genre/ios/id36?mt=8)


* Retrieving ratings from many countries at once is slow.  In order to ensure the consistency of accessing the ratings sumup results concurrently, Mutex is in place, and it's expensive.

* It's better to not retrieve all countries' ratings together.  First, it's slow.  Second, firing so many requests at once from the same IP will be definitely punished by Apple.  Last, different country has different culture / market behaviour / customer reaction, thus it makes more sense to analyze / monitor one by one.
