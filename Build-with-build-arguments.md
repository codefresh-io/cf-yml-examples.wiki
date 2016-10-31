Yml format
```yml
stepname:
  type: build
  description: Free text description
  dockerfile: path/to/Dockerfile
  image-name: owner/new-image-name
  tag: develop
  build-arguments:
    - key=value
```

The field "build-arguments" is the same logic as  ARG in Dockerfile. [Description of ARG](https://docs.docker.com/engine/reference/builder/#/arg)  

[Codefresh Example](https://github.com/codefresh-io/cf-yml-examples/tree/build-arguments)