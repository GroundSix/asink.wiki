### Development

Asink the program, is a command line tool that has been built using the [Asink public Go API](https://github.com/GroundSix/asink/tree/master/asink). Asink is built up from tasks. Tasks in turn can be built up from just about anything that you can execute, a block of code, a command etc...

#### Commands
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

`c.Args` will accept a slice of strings which can contains both arguments and / or flags. You can see here we are calling the `Exec` func directly on the command. This is not making use of Asink's tasks.
Let's have a look at how we can do that.

#### Tasks
We create our command first, give it some arguments and then create our task.

```go
c := asink.NewCommand("ls")
c.Args = []string{"-la"}

t := asink.NewTask("do-ls", c)
t.Exec()
```

You might be wondering at the point why we need a task to exec a command when we can just exec the command independently?

#### The Execer
Anything that can `Exec` and return `bool` can be executed as a task. Things that can be executed as a task can then take advantage of Asink's `group` and `require` capabilities. Grouping commands means we can execute more than one thing at the same time. Requiring a task means that it must wait for the required task to finish executing before starting a new one.

See this example where we'll execute two commands at the same time:

```go
c1 := asink.NewCommand("git")
c1.Args = []string{"clone", "https://github.com/groundsix/asink"}

c2 := asink.NewCommand("git")
c2.Args = []string{"clone", "https://github.com/asink/asink"}

t1 := asink.NewTask("clone-repo-1", c1)
t1.Group = "clones"

t2 := asink.NewTask("clone-repo-2", c2)
t2.Group = "clones"

tasks := []asink.Task{t1, t2}

asink.ExecMulti(tasks)
```

So here we are creating two commands and two tasks. Each task is independent and can `Exec` a command as it implements that func. They are being grouped using the key, `clones`. It doesn't matter what the key is called, but any tasks using the same key will be executed at the same time.

#### Blocks
Blocks (of code) also implement the `Exec` func required by tasks, which not only means that blocks can be executed along side each other, they can be executed along side the execution of a command, or anything else that implements `Exec`.

Let's have a look at that in action:

```go
c := asink.NewCommand("git")
c.Args = []string{"clone", "https://github.com/groundsix/asink"}

b := asink.NewBlock(func() {
	fmt.Println("Hello, World!")
})

t1 := asink.NewTask("clone-repo", c)
t1.Group = "tasks"

t2 := asink.NewTask("say-hello", b)
t2.Group = "tasks"

tasks := []asink.Task{t1, t2}

asink.ExecMulti(tasks)
```

In this example we are executing a command and a block at the same time under the group, `tasks`.

More to come...
