# Tutorial

## Hello, World!

```

package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Result struct {
    HelloWorld parse.Literal `parse:"hello, world!"`
}

func main() {
    var result Result
    err := parse.ParseInto(`hello, world!`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Success: %s", result.HelloWorld.Position)
}
```