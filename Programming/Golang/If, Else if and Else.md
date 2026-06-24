4``` go
func main() {	
	i := 0
	for {
		if i < 100 { // Se i for menor que 100
			i++
		} else if i == 75 { // condição 2 
			fmt.Println("Carregando...")
			continue
		} else if i == 100 { // condição 3
			fmt.Println("Completo")
			break
		} else { // Se não
			fmt.Println("Error ao carregar")
			break
		}
	}
}
```