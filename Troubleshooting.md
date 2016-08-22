* **NoPE won't start.**<br>
The most likely reason is the Traffic Database has been corrupted. To fix this issue just delete it and restart NoPE. The database is located in ```~/NoPEProxy/requests.sqlite```
* **SSL listeners are not working.**<br>
1. Ensure you have exported Burp's CA certificate correctly. [Follow these steps](https://github.com/summitt/Burp-Non-HTTP-Extension/wiki/Intercepting-SSL-Traffic-with-NoPE)
2. Ensure that the 'Certificate HostName' input matches the real hostname before creating the SSL listener in NoPE.
3. Ensure the ports are correct. Not all applications use port 443 to send encrypted data to the server. 
