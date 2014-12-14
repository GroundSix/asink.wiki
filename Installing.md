Currently Asink can only be build from source, luckily it's easy.

The only prerequisites are:
  - [Go](http://golang.org) (>=1.2)
  - Git
  - Make

Once you have all that, you're just a few commands away from having Asink up and running.

```bash
$ git clone https://github.com/GroundSix/asink.git
$ cd asink
$ export GOPATH=$(pwd)/vendor
$ make
$ sudo make install
```

If all went well, you should be able to run `asink version` to check the install.

So far only tested on OS X and Ubuntu!