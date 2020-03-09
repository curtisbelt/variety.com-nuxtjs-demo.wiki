Make sure this is set for WP-GraphQL to function, within the `http` directive works.

```
proxy_set_header Authorization $http_authorization;
proxy_pass_header  Authorization;
```