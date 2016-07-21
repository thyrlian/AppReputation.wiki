# [Apple App Store](https://itunes.apple.com/en/genre/ios/id36?mt=8)


* iTunes API `https://itunes.apple.com/[country]/`
    * ☺ It doesn't require any account information.
    * ☹ It provides information per country.
    * ☹ If you want to retrieve ratings from many countries at once, it is slow.  In order to ensure the consistency of accessing the ratings sum-up results concurrently, Mutex is in place, and it's expensive.  It's better to not retrieve all countries' ratings together.  First, it's slow.  Second, firing so many requests at once from the same IP will be definitely punished by Apple.  Last, different country has different culture / market behaviour / customer reaction, thus it makes more sense to analyze / monitor one by one.
    * ☹ It doesn't provide private information (download count, active users count and etc.).

* iTunes Connect API `https://itunesconnect.apple.com/`
    * ☹ It needs account credential to authenticate.
    * ☺ It provides overview information in one call, not split into per country call.
    * ☺ It includes private information (download count, active users count and etc.).
