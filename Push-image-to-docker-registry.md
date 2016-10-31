## Push to Docker Registry

At the Docker registry section at the pipeline’s configuration page you can set your Docker image to be pushed to your Docker registry (private or public).
Please note, in order to push the image to your Docker registry, you shall set your Docker registry’s credential at the section "Environment variables" on the page "Pipelines".

Yml format
```yml
step-name:
  type: push
  candidate: ${{build-step-name}}
  tag: ${{CF_BRANCH}}
  registry: #Optional
  credentials: #Optional
    username: ${{username}}
    password: ${{password}}
  fail-fast: false # default true
```

[Codefresh Example](https://github.com/codefresh-io/cf-yml-examples/tree/push-to-aws)