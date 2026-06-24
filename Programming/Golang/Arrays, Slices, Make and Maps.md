	# Arrays

```go
func main() {	

	var x[5]int // como criar um array

	x[0] = 1 			// como atribuir valores a uma array	
	fmt.Println(x)

	b := [5]string{ "Livia", "Andressa", "Helen", "Olivia", "Julho" }			// outra forma de criar array
	fmt.Println(b)
} 
```

---
# Slices

```go
func main(){
	array := [5]int{} 	
	slice := []int{5, 6, 7, 8}
}
```

> Obs: Diferença entre slices e arrays é que arrays tem elementos limitados e slices não.

---
# Append

```go
func main(){
	array := [5]int{} 	
	slice := []int{5, 6, 7, 8}
	slice = append(slice, 9)		// como usar append 

	fmt.Print(array, slice)
}
```

---
# Make

```go
func main(){

	slice := make([]int, 5, 10) // quantos itens tem agora e a capacidade do slice (quantos elementos ele suporta)
	
	slice = append(slice, 10)
	fmt.Println(slice, len(slice), cap(slice)) // dobra quando chega o limite de capacidade

```

---

# Maps

```go
func main(){

	amigos := map[string]int{ // como usar maps
		"alfredo": 2377273,
		"lucas": 1112229,
	}
	fmt.Println(amigos) // exibindo mapa completo
	
	fmt.Println(amigos["lucas"]) // como selecionar o que exibir
}
```