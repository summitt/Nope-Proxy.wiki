* **NoPE won't start.**<br>
This most likely reason is the Traffic Database has been corrupted. To fix this issue just delete it and restart NoPE. The database is located in ```~/NoPEProxy/requests.sqlite```
* **SSL listeners are not working.**<br>
Ensure you have exported Burp's CA certificate correctly. [Follow these steps](https://github.com/summitt/Burp-Non-HTTP-Extension/wiki/Intercepting-SSL-Traffic-with-NoPE)
