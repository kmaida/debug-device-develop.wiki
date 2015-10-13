# AJAX / XHR 

### Cisco AnyConnect VPN Client May Block CORS AJAX OPTIONS Requests

Cisco's AnyConnect VPN is a good VPN client that is required for some client VPN networks, but it can cause CORS (Cross-Origin Resource Sharing) preflight "OPTIONS" requests to fail. Both Firefox and Chrome simply stated that the request was "Aborted"; cURL (curl) reported that the server returned an empty response. Specifically, the Web Security Module of the Cisco AnyConnect VPN is to blame. It may show `net::ERR_EMPTY_RESPONSE`. 

http://www.bennadel.com/blog/2559-cisco-anyconnect-vpn-client-may-block-cors-ajax-options-requests.htm