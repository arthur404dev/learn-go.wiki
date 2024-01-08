# The Hello World

> _Imagine you have a robot friend who speaks a special language called Go. To make the robot say "Hello World!" we need to write down some magic words in its own language. We're teaching the robot to say hello to everyone in the world. We'll cover all those magical words using the robot's language, and your own robot will say "Hello World!" on your screen!_

<p align="center"><img src="https://raw.githubusercontent.com/arthur404dev/learn-go/main/assets/images/gopher-robot.png" width="350"/></p>

**Golang**, also known as [**Go**](https://go.dev/), is a programming language created by [Google](https://www.google.com/). It's like a tool for telling computers what to do. Programmers like Go because it's simple, fast, and has a neat way of doing things, which makes their job easier.

## A Brief History

<p align="left"><img src="https://raw.githubusercontent.com/arthur404dev/learn-go/main/assets/images/gopher-detective.png" width="250"></p>

- Developed by [Robert Griesemer](https://en.wikipedia.org/wiki/Robert_Griesemer), [Rob Pike](https://en.wikipedia.org/wiki/Rob_Pike) and [Ken Thompson](https://en.wikipedia.org/wiki/Ken_Thompson) at Google, and first released 2009.
- Created to improve programming productivity in an era of multicore, networked machines and large codebases.

## Pros

- **Speed:** Go is really fast, like a supercar in a race
- **Simplicity:** The language has a lot of necessary building blocks out of the box, you just build with them
- **Concurrency:** Think of it as being like an octopus, really good at doing many things at once
- **Strong Community:** A lot of people are really excited and love using Go, so there's a lot of support from the community, building cool tools and content

## Cons

- **Limited Libraries:** Compared to other languages Go don't have as many external libraries built by other people, specially being a younger language
- **Not Object-Oriented:** This is a way a lot of developers organize their code, and Go does differently from that, for those people that's a con

## Golang is a Compiled Language

A compiled language, like Go, is one where the source code is transformed (compiled) into a standalone executable file by a compiler before it's run on any machine. This executable is in machine code, which the computer's processor understands directly.

### Compilation Process in Go:

1. **Parsing:** The Go compiler reads the source code and checks it for syntax errors. It understands the structure and components (like variables and functions)
2. **Type Checking:** Go is a statically-typed language, meaning types (like integers, strings) are checked at compile time. The compiler verifies that all operations are type-safe
3. **Intermediate Representation (IR):** The compiler converts the code into an intermediate, lower-level representation. This IR is more abstract than machine code but less abstract than the high-level Go code
4. **Optimization:** The compiler optimizes this IR for performance, eliminating unnecessary operations and enhancing the code's efficiency
5. **Code Generation:** The compiler translates the IR into machine code specific to the target platform (like Windows, macOS, Linux)
6. **Linking:** Any external packages or libraries used in the code are linked to create a final executable

## Let's get to the "Hello World" in Go

Now let's work on the steps to finally get your computer to say "Hello World!" using Go:

1. **Install Go:** First we need to make sure of having Go installed on your computer. Follow our [installation notes](https://github.com/arthur404dev/learn-go/blob/main/installation/readme.md) for your specific operational system.
2. **Write the Code:** Create a file named `main.go` and write the following:

```go
package main

import "fmt"

func main() {
   fmt.Println("Hello, World!")
}
```

3. **Initialize Go Module:** In your terminal, type `go mod init example/hello`. This sets up a new module.
4. **Run the Program:** Type `go run main.go` in your terminal, and you'll see "Hello, World!" on the screen.

Congratulations, now you created your first Go program, and taught your robot friend to greet the world. Don't worry if you don't fully grasp what the magic keywords are, we'll be covering that later. For now be happy that you helped your friend talk!
