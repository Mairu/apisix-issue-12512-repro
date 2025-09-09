# Reproduction https://github.com/apache/apisix/issues/12512

1. Start the containers with `docker-compose up`
2. Run curl request to the gateway server `curl --request GET --url http://localhost:9080/v1/my-service/test --header 'Content-Type: application/json'`
3. The request will take some time but will succeed, and in the logs of gateway server you will see an error like
   ```
   gateway-server-1  | 2025/09/09 09:51:59 [error] 33#33: *18551 [lua] resolver.lua:80: parse_domain(): failed to parse domain: ${{UPSTREAM_ADDRESS}}, error: failed to query the DNS server: dns lookup pool exceeded retries (1): timeout, client: 10.89.9.1, server: _, request: "GET /v1/my-service/test HTTP/1.1", host: "localhost:9080"
   gateway-server-1  | 2025/09/09 09:51:59 [error] 33#33: *18551 [lua] upstream.lua:97: parse_domain_for_nodes(): dns resolver domain: ${{UPSTREAM_ADDRESS}} error: failed to query the DNS server: dns lookup pool exceeded retries (1): timeout, client: 10.89.9.1, server: _, request: "GET /v1/my-service/test HTTP/1.1", host: "localhost:9080"
   gateway-server-1  | 10.89.9.1 - - [09/Sep/2025:09:51:59 +0000] localhost:9080 "GET /v1/my-service/test HTTP/1.1" 200 355 40.024 "-" "curl/8.14.1" 10.89.9.2:80 200 0.013 "http://echo-server:80/anything/test"
   ```
   
   
