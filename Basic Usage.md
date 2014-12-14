### Hello, World!

Using Asink as a command line tool is very simple indeed. It just requires a configuration file written in either YAML or JSON.

Here is a simple Hello World example in both YAML and then JSON:

```yaml
---
tasks:
  hello-world:
    command: echo
    args:
      - 'Hello, World!'
```

The equivalent in JSON:

```json
{
  "tasks" : {
    "hello-world" : {
      "command" : "echo",
      "args" : ["Hello, World!"]
    }
  }
}
```

The choice is yours! Although YAML supports comments and is arguably slightly easier to read.

So in the examples above we're simply executing one task which will echo out "Hello, World!". Not very useful, but an easy way to demonstrate the layout of the file.