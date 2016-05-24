```go

package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Number struct {
    Value int64
}

func (n *Number) From(parsed ParsedNumber) error {
    value, err := strconv.ParseInt(parsed.Value.Contents, 10, 64)
    if err != nil {
        return err
    }
    n.Value = value
}

type ParsedNumber struct {
    Value parse.Regex `regex:"[0-9]+"`
}


```