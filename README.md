# doops
Single C header file event loop.

Doops is an event loop designed to provide basic message dispatch and async I/O, by [Eduard Suica](https://github.com/eduardsui). For now it includes a timer and socket/file descriptor polling via select/poll/epoll/kqueue.

Installation
------------

Run:
```bash
$ npm i doops.c
```

And then include `doops.h` as follows:
```c
#include "node_modules/doops.c/doops.h"
```

Compiling
----------

gcc:\
  `gcc example.c`

gcc(windows):\
  `gcc example.c -lws2_32`

clang:\
  `clang -fblocks example.c -lBlocksRuntime`

clang(windows):\
  `clang -fblocks example.c -lBlocksRuntime -lws2_32`

clang(OS X):\
  `clang -fblocks example.c`

**Important note**: for any other compiler than gcc and clang, blocks will not be available. Function pointers should be used instead.

Hello world
----------
Minimal code:
```
#include "doops.h"

int main() {
    // create loop
    struct doops_loop *loop = loop_new();

    int times = 0;

    // schedule event every second (1000ms)
    loop_schedule(loop, {
        times ++;
        printf("Hello world! (%i)\n", times);
        // remove event
        if (times == 10)
            return 1;
    }, 1000);

    // run the loop
    loop_run(loop);

    loop_free(loop);
    return 0;
}
```

<br>
<br>


[![ORG](https://img.shields.io/badge/org-nodef-green?logo=Org)](https://nodef.github.io)
![](https://ga-beacon.deno.dev/G-RC63DPBH3P:SH3Eq-NoQ9mwgYeHWxu7cw/github.com/nodef/doops.c)
[![SRC](https://img.shields.io/badge/src-repo-green?logo=Org)](https://github.com/eduardsui/doops)
