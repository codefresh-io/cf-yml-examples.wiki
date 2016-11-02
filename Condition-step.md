Each step in codefresh.yml file can contain conditions that must all be satisfied for the step to execute.
This is a small example of where a condition can be used:

```yml
step-name:
  description: Step description
  image: image/id
  commands: 
    - bash-command1
    - bash-command2
  when:
    - condition: "'${{CF_BRANCH}}' == 'master'"
    - name: "Execute for 'master' branch"
      condition: "'${{CF_BRANCH}}' == 'master'"
```
[Condition Syntax](https://docs.codefresh.io/docs/condition-syntax)
[Codefresh Example](https://github.com/codefresh-io/cf-yml-examples/tree/condition-step)