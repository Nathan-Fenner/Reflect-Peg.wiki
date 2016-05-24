# Examples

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

## Sequence


```

package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Result struct {
    Hello parse.Literal `parse:"hello,"`
    World parse.Literal `parse:" world!"`
}

func main() {
    var result Result
    err := parse.ParseInto(`hello, world!`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Success: Hello is at %s, World is at %s", result.Hello.Position, result.World.Position)
}
```

## Alternation

```
package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Verb struct {
    parse.Choice               `name:"verb"`
    Hello        parse.Literal `parse:"hello"`
    Goodbye      parse.Literal `parse:"goodbye"`
}

type Result struct {
    Verb Verb
    World parse.Literal `parse:" world!"`
}

func main() {
    var result Result
    err := parse.ParseInto(`goodbyte, world!`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    switch result.Verb.Choice {
    case "Hello":
        fmt.Printf("Hello was parsed at %s\n", result.Verb.Hello.Position)
    case "Goodbye":
        fmt.Printf("Goodbye was parsed at %s\n", result.Verb.Goodbye.Position)
    }
}
```

## Optionals

```
package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Result struct {
    Hello parse.Literal  `parse:"hello"`
    World *parse.Literal `parse:", world"`
    Bang  parse.Literal  `parse:"!"`
}

func main() {
    var result Result
    err := parse.ParseInto(`hello!`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Success.\n")
    fmt.Printf("Hello is at %s\n", result.Hello.Position)
    if result.World != nil {
        fmt.Printf("World is at %s\n", result.World.Position)
    }
    fmt.Printf("Bang is at %s\n", result.Bang.Position)
}
```

## Repetition

```
package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Result struct {
    Hello parse.Literal   `parse:"hello"`
    Bangs []parse.Literal `parse:"!"`
}

func main() {
    var result Result
    err := parse.ParseInto(`hello!!!!!`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Success.\n")
    fmt.Printf("Hello is at %s\n", result.Hello.Position)
    fmt.Printf("There are %d exclamation marks.\n", len(result.Bangs))
    for i := range result.Bangs {
        fmt.printf("Bang %d is at %s\n", i+1, result.Bangs[i].Position)
    }
}
```

## Regex

```
package main

import "github.com/nathan-fenner/reflect-peg/parse"

type Result struct {
    Hello parse.Literal   `parse:"hello, world"`
    Object []parse.Literal `regex:"[a-z]+"`
}

func main() {
    var result Result
    err := parse.ParseInto(`hello, world`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Success.\n")
    fmt.Printf("Hello is at %s\n", result.Hello.Position)
    fmt.Printf("Object is %s at %s\n", result.Object.Contents, result.Object.Position)
}
```

## Positive Lookahead

```
package main

import "github.com/nathan-fenner/reflect-peg/parse"

type KeywordValue struct {
    parse.Choice
    Func         parse.Literal `parse:"func"`
    If           parse.Literal `parse:"if"`
    While        parse.Literal `parse:"while"`
    For          parse.Literal `parse:"for"`
}

type Keyword struct {
    KeywordValue
    Space        <-chan parse.Literal `" "`
}

type Result struct {
    Keyword Keyword
    Space parse.Regex `regex:"\s*"`
    Word parse.Regex `regex:"[a-z]+"`
}

func main() {
    var result Result
    err := parse.ParseInto(`if   correct`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Success.\n")
    fmt.Printf("Space is at %s.\n", (<-result.Keyword.Space).Position) // Note: can only receive once.
}
```

## Negative Lookahead

```
package main

import "github.com/nathan-fenner/reflect-peg/parse"

type KeywordValue struct {
    parse.Choice
    Func         parse.Literal `parse:"func"`
    If           parse.Literal `parse:"if"`
    While        parse.Literal `parse:"while"`
    For          parse.Literal `parse:"for"`
}

type Keyword struct {
    KeywordValue
    NoWord       chan<- parse.Regex `regex:"\w"`
}

type Result struct {
    Keyword Keyword
    Space parse.Regex `regex:"\s*"`
    Word parse.Regex  `regex:"[a-z]+"`
}

func main() {
    var result Result
    err := parse.ParseInto(`if   correct`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    // result.Keyword.NoWord is always nil.
    fmt.Printf("Success.\n")
}
```

## `From`

```
package main

import "strconv"

import "github.com/nathan-fenner/reflect-peg/parse"
type Number struct {
    value int
}
type ParsedNumber struct {
    Number parse.Regex `regex:"[0-9+]"`
}

func (n *Number) From(parsed ParsedNumber) error {
    value, err := strconv.ParseInt(parsed.Number.Contents, 10, 64)
    n.value = int(value)
    return err
}


type Result struct {
    Number Number
}

func main() {
    var result Result
    err := parse.ParseInto(`3532`, &result)
    if err != nil {
        fmt.Printf("Error: %s", err.Error())
        return
    }
    fmt.Printf("Number: %d\n", result.Number.value)
}
```
