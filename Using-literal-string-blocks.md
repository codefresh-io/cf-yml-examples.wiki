Complex commands should be places in a block that takes the string "as is"

```yml
commands:
  - >-
   very very long command \
   continuation of this command
```
[Codefresh Example](https://github.com/codefresh-io/cf-yml-examples/tree/command-string-block)