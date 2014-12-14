### Development

Asink the program, is a command line tool that has been built using the [Asink public Go API](https://github.com/GroundSix/asink/tree/master/asink). Asink is built up from tasks. Tasks in turn can be built up from just about anything that you can execute, a block of code, a command etc...

Lets take a look at an example of a command being executed on its own:

```go
package main

import (
	"github.com/groundsix/asink/asink"
)

func main() {
	c := asink.NewCommand("ls")
	c.Exec()
}
```

There's nothing too special going on here, we have defined a command, `ls` and are execing it independently. What if we want to pass arguments or flags to this command?

```go
c := asink.NewCommand("ls")
c.Args = []string{"-la"}
c.Exec()
```

`c.Args` will accept a slice of strings which can contains both arguments and / or flags. You can see here we are calling the `Exec` func directly on the command. This is not making use of Asink's tasks at all. Let's have a look at how we can do that:

```go
c := asink.NewCommand("ls")
c.Args = []string{"-la"}

t := asink.NewTask("do-ls", c)
t.Exec()
```

