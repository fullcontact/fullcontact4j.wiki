# 2.0.2
 - Fixed a problem where hitting the rate limit for a full minute or more could occasionally result in a rate limit exception.
 - SMOOTH rate limiting now allows for 5 seconds of requests, and BURST allows 8.
 - FC4J will wait until the next rate limit period if it detects sending a request would return a rate 403 from FullContact

# 2.0.1
 - Fixes Issue #15. Using webhooks with a webhook ID will work now.

# 2.0.0
 - Complete overhaul of library