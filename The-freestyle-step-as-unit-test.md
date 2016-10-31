Yml format
```yml
untyped-step:
  image: id-of-image
  working-directory: # Optional, by default root path
  environment:
    - key=value
  commands:
    - bash-command
```

[Codefresh Example](https://github.com/codefresh-io/cf-yml-examples/tree/unit-test)