```go
func main() {
	var x int = 1  
	
	y := &x // pegando endereço

	fmt.Println(y)

	y = &x

	fmt.Println(*y) // pegando valor
}
```