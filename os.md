# os package 

## examples

```go
require (
    "std"
)

func main() noreturn {
    std::os::write(1, "Hello,world!\n", 15);
    std::os::exit_with(0);
}
```

```
# outputs
Hello,world!
```