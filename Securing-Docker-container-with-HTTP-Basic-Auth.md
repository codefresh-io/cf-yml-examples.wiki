```yml
version: '2'
services:
  web:
    image: ${{build-prj}}
  auth:
    image: ${{build-nginx}}
    ports:
      - 80
    links:
      - web
    environment:
      USER: "admin"
      PASS: "admin"
```

[Codefresh Example](https://github.com/codefresh-io/cf-yml-examples/tree/basic-auth-composition)