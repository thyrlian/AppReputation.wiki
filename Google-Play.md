# [Google Play](https://play.google.com/store/apps)


* Google Play web scraping `https://play.google.com/store/apps`
    * ☺ It doesn't require any account information.
    * ☺ Easy.

* Google Play API `https://android.clients.google.com/fdfe/`
    * ☹ It needs more data in headers (e.g. `X-DFE-Device-Id`, `Authorization`).
    * ☹ Its response content type is Protocol Buffers (protobuf).

* Google official reviews API `https://www.googleapis.com/androidpublisher/`
    * ☹ Authorize access to its API is a pain in the ass.
    * ☹ No need to use the reply to review API, it make sense to integrate that with customer service software, but directly reply via API is too dangerous, because the reply is public visible to everyone, mind your language.