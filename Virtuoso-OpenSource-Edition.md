# Welcome

### Example

```sh
$ docker run -i -t -e VIRT_HOST=unknown openlink/node-isql localhost:1234 demo
```

Steps

1. environment VIRT_HOST is specified and set to unknown
2. environment variable VIRT_UID is not set, so defaults to dba
3. environment varialbe VIRT_PWD is not set, so defaults to dba
4. argument 1 is set, so VIRT_HOST is set to localhost:1234
5. argument 2 is supplied, so VIRT_UID is set to demo
6. argument 3 is not supplied, so VIRT_PWD remains dba
7. VIRT_HOST is rewritten from localhost:1234 to host.docker.internal:1234

```
    environment         value

    VIRT_HOST           host.docker.internal:1234
    VIRT_UID            demo
    VIRT_PWD            dba
```