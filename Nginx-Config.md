# 'server' block
- A `server` block is a subset of Nginx’s configuration that defines a virtual server used to handle requests of a defined type. Administrators often configure multiple server blocks and decide which block should handle which connection based on the requested domain name, port, and IP address.
# 'location' block
- A `location` block lives within a server block and is used to define how Nginx should handle requests for different resources and URIs for the parent server. The URI space can be subdivided in whatever way the administrator likes using these blocks. It is an extremely flexible model. The listen directive typically defines which IP address and port that the server block will respond to. By default, any server block that does not include a listen directive is given the listen parameters of `0.0.0.0:80` (or `0.0.0.0:8080` if Nginx is being run by a normal, non-root user). 
- **location** block is defined as `location <optional_modifier> <location_match>`. The <location_match> defines what Nginx should check the request URI against. The <optional_modifier> will cause the associated location block to be interpreted as follows:
    - (none) : If no modifiers are present, the location is interpreted as a prefix match. This means that the location given will be matched against the beginning of the request URI to determine a match.
    - `=` : If an equal sign is used, this block will be considered a match if the request URI exactly matches the location given.
    - `~` : If a tilde modifier is present, this location will be interpreted as a case-sensitive regular expression match.
    - `~*` : If a tilde and asterisk modifier is used, the location block will be interpreted as a case-insensitive regular expression match.
    - `^~` : If a carat and tilde modifier is present, and if this block is selected as the best non-regular expression match, regular expression matching will not take place.

# Routing rule
Matching/selection rules are applied in following order:
1. substitute missing IP/PORT parts of each location directive by its default values (`0.0.0.0` and `80`), to get to the IP:PORT format
2. match the requested IP & PORT to that of various location directives
3. if single match, the corresponding `server` block is chosen (`server_name` directive is not even looked into)
4. else, if multiple match, compare the `server_name` directive of these matches (multiple attempts with different rule - complete/wildcard/longest)
5. if single match, the corresponding `server` block is chosen
6. else, if multiple match, look for the `default_server` directive of `listen` block (there can be only one `default_server` declaration per each IP address/port combination)
7. if no `deafult_server` marked, match the first found server block from the match
- that means if `location` block has found one or more match, request would certainly be handled to one of the `server` blocks
- If there is only one most specific match, corresponding `server` block will be used to serve the request. If there are multiple `server` blocks with the same level of specificity matching, Nginx then begins to evaluate the server_name directive of each server block. It is important to understand that Nginx will only evaluate the server_name directive when it gets multiple match for server blocks (of same specificity) based on the listen directive.  For instance, if example.com is hosted on port 80 of 192.168.1.10, a request for example.com will always be served by the first block in this example, despite the server_name directive in the second block:
```
	server {
	    listen 192.168.1.10;
	    . . .
	}

	server {
	    listen 80;
	    server_name example.com;
	    . . .
	}
```
# auth_request module
- auth_request directive sends the incoming requests to authentication server, and based on the response code from that server, it either let the request pass to original destination or leads to error page.
- The authentication server needs to handle an HTTP request and return HTTP 200 or 401 depending on whether the user is logged-in or not. If the user is not logged-in/authenticated, it needs to know how to get them to log in and set a session cookie.
- if auth_request returns 200, it forwards the request to corresponding path, and we can define what we want to do for 401 error codes.
- auth_request can be put both inside a server block or inside individual location block
- E.g.
```
location /private/ {
    auth_request /auth;
    error_page 401 = @error401;
    ...
}
location = /auth {
    internal;
    proxy_pass ...
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
}
location @error401 {
    return 302 https://abc.com/login?url=https://$http_host$request_uri&error=$auth_resp_err;
}
```
- login page should separately be run on a different subdomain (and served by separate nginx config server block with separate server_name), that does not have **auth_request** defined for it. Everything else, should be under different server-block having auth_request defined global. Other way out could be single server block, where each location block (except /login) would have auth_request defined inside it (and no global auth_request directive)
# Few directives that I made use of
- **internal** => this means that the corresponding location block can not be reached from outside/client/browser. It can only be referred through other nginx blocks or through a redirect from app-code (rewrites in the NGINX config, or via the `X-Accel-Redirect` header in proxied responses)
- **try_files** => Checks the existence of files in the specified order and uses the first found file for request processing. The path to a file is constructed from the file parameter according to the root and alias directives. It is possible to check directory’s existence by specifying a trailing slash at the end of a path, e.g. `$uri/`. If none of the files were found, an internal redirect to the uri specified in the last parameter is made. Note that, only last parameter is considered as a uri (which would lead to reentry into nginx), but before that all are just file/folder match.
- **upstream** => acts as a load balancer. Location block will point to upstream block through proxy_pass directive, and upstream can have multiple end-points for load balancing
- **index** => Defines files that will be used as an index. The file name can contain variables. Files are checked in the specified order. The last element of the list can be a file with an absolute path. It should be noted that using an index file causes an internal redirect, and the request can be processed in a different location. For example, with the following configuration:
```
    location = / {
        index index.html;
    }
    location / {
        ...
    }
```
- **include** => it simply puts the content of the included file inline.
- **error_log** => specifies the log-file path and log-level. /path2/to/log debug. E.g. `error_log /home/rahul/dump.log debug` . Note that, you should change the default log-level (error) only for debugging.
- **server_name** => it is matched (if needed) against the "Host" header of the request. "Host" header holds the domain or IP address that the client was actually trying to reach. Note that location directive, SHOULD contain IP address but not the domain name. Domain name may work but eventually may face [issues](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms). If incoming request matches multiple server blocks (based on the comparison of corresponding location blocks), server_name is compared to arrive at the best-match/final-target. It wouldn't even come into picture if location directives leads to a unique match.
- **root** => it specifies the local path where location path would be served from. For e.g `root /data` inside `location /images` suggests that request to `/images/a` would be mapped to `/data/images/a`

# Tips
- Its better to serve static files directly from Nginx and not allowing those requests to pass to the webserver at all.
- There can be only one **default_server** declaration per each IP address/port combination. If this is set, that server block will get the traffic in case multiple server block gets the same specificity based on its location blocks.
- if only one server block matches the request, nginx wont even look into server_name directive. It looks into server_name, only if there are more than one server block that matches the request based on its listen directive.
- using `ipv6only=off` configuration style the  IPv4 addresses might get converted to IPv6 addresses, before matching and it may lead to problem, if your application relies on client IP for any operation (like blocking, whitelisting etc) . Default value for this parameter is "on" starting [1.3.4 release](https://serverfault.com/questions/638367/do-you-need-separate-ipv4-and-ipv6-listen-directives-in-nginx). Prior to that if this parameter was omitted then the operating system’s settings were in effect for the socket. 

# Q&A
- **whats the use of default_server?** => After applying all the matching rules on location as well as server_name directives, if we still are left with multiple match (no unique match), request gets directed to the block having default_server directive (if any). It should be noted that, there can be only one default_server for every pair of IP:PORT.
- **auth_request in location vs server block?** => if present inside a location block, it would apply only to those requests that gets captured by that location. However, if placed under server block, it would apply to all the locations inside that server block.
- **what does ^ stand for** => This is just a regular expression syntax that signify either "start" or "negation" based on how it has been used
- **how to debug and capture logs?** => simplest way is through config file, which can get you standard error dump through error_log directive
- **root vs alias?** => in case of root, final path is derived by root-path+location-path, where as in case of alias alias-path becomes the final-path/synonym for the given [location-path](https://stackoverflow.com/questions/10631933/nginx-static-file-serving-confusion-with-root-alias). so clearly root directive can be outside and/or inside location block, whereas alias directive can only be inside location block (make no sense outside). Nginx documentation on the alias directive suggests that it is better to use root over alias when the location matches the last part of the directive’s value. For example, if you want to define an alias directive for a location block like the following:
```
	location /images/ {
	    alias /data/w3/images/;
	}
```
You should consider defining a root directive for that location block:
```
	location /images/ {
	    root /data/w3;
	}
```
We use the alias directive when we want requests made to multiple urls/location-block to be served by files contained within the same directory on the server file system.
- **rewrite vs return?** => It goes as [below](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite):
	- return : Syntax `return 3XX url;` or `return (1XX| 2XX | 4XX | 5XX) ["text"];` .. it defines the corrected URL for the client to use in future requests for the resource. Visible to client/browser . E.g. user trying to connect on port 80 being redirected to https on port 443 should be done through `return` directive. The return directive is suitable when you can build the rewritten URL with standard NGINX variables.
	- rewrite : Syntax - `rewrite regex URL [flag];` . The rewrite directive can return only code 301 or 302. To return other codes, you need to include a return directive after the rewrite directive. The rewrite directive does not necessarily halt NGINX’s processing of the request as return does, and it doesn’t necessarily send a redirect to the client unless you explicitly indicate (with flags or the syntax of the URL). Flags: 
		- last => stops processing the current set of ngx_http_rewrite_module directives and starts a search for a new location matching the changed URI;
		- break => stops processing the current set of ngx_http_rewrite_module directives as with the break directive;
		- redirect => returns a temporary redirect with the 302 code; used if a replacement string does not start with `http://`, `https://`, or `$scheme`; 
		- permanent => returns a permanent redirect with the 301 code.
- **how to rewrite without redirecting the browser?** => Most of the directive would change the url at clients-end like "rewrite" directive with "redirect" flag or a "return" directive. In your rewrite directive, if the destination url contains http (or https), that would also be visible to browser as http(s) is considered external redirect. So if you want to keep your domain and simply want to rewrite the URL, you must use a relative path. E.g. `rewrite ^/$ /mypage last;`
- **internal redirects vs external redirects** => With an external redirect, your server issues a response telling the requesting client, "That resource has moved - Ask for that content again using this new URL." At this point, the current HTTP request is terminated. Because it is a new HTTP request, a browser will update its address bar to show the new URL  (return directive, redirect flag in rewrite, rewrite with http:// in final path  etc). An internal rewrite simply changes the server filepath associated with a requested URL (try_files, error_page, selective rewrite statement etc).
- **X-Accel-Redirect ?** => [X-accel](https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/) allows for internal redirection to a location determined by a header returned from a upstream(backend). This feature differs a bit from standard NGINX modules as it does not rely on directives but rather handles headers from upstream in a special way. The way it works is that you send the header x-accel.redirect with a URI. NGINX will match this URI against its locations as if it was a normal request. It will then serve the location that matches the defined root + URI passed in the header. This allows, for example, to handle authentication or logging in the backend and then have NGINX handle serving the contents from redirected location. This way freeing up the backend to handle other requests. This feature is commonly known as X-Sendfile.
```
	location /protected {
	  internal;
	  root /path/to/files;
	}
```
The location should be defined as internal to prevent the client from going directly to the URI.
- **does internal http calls also route through Nginx?** => Yes, any http(s) redirect/rewrite is considered external and goes through again.
- **does internal reroutes also has to go through nginx? what if things gets redirected to different port?** => yes, it will go through nginx. Even if new resource is at different port or different domain, that redirection would go through Nginx. However, for every redirection, a new http connection is established, so once browser/client gets the new URL (through current Nginx) it would initiate a new connection that may not go through current Nginx. In other words, response for original request (targeted at Nginx port) would always be communicated back by Nginx, however if that response contains a redirection link (not pointing at Nginx listening port), the connection for new request would not go through Nginx.

with auth_request and separate server block for login page what if logged-in user requests the login page?

# References
- Few bad-practices to avoid: https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
- Routing/selection algorithm: https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms
- X-Accel-Redirect https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/  ...  https://zaiste.net/nginx_x_accel_header/
- ipv6only default values & its impact: https://serverfault.com/questions/638367/do-you-need-separate-ipv4-and-ipv6-listen-directives-in-nginx
- root vs alias: https://stackoverflow.com/questions/10631933/nginx-static-file-serving-confusion-with-root-alias
- rewrite vs return: http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite