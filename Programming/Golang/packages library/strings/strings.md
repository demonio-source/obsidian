```go
func main() {
	str := "Hello World"

	// calculando o comprimento de uma string
	length := len(str)
	fmt.Println(length)

	// convertendo uma string para maiúsculas
	strUpper := strings.ToUpper(str)
	fmt.Println(strUpper)

	// convertendo uma string para minúsculas
	strLower := strings.ToLower(str)
	fmt.Println(strLower)

	// removendo espaços da esquerda e da direita de uma string
	cleaned := strings.TrimSpace(str)
	fmt.Println(cleaned)

	// verificando se uma string tem uma palavra, caso contrario retorna falso
	fmt.Println("Does the string contain 'world' ? | ", strings.Contains(str, "world"))

	// trocando strings
	newStr := strings.Replace(str, "World", "Golang", 1)
	fmt.Println(newStr)

	// dividindo (cortando) e transformando em uma slice
	pieces := strings.Split(str, ",")
	fmt.Println(pieces)

	// Juntando (unindo) todos elementos de uma slice e colocando um separador entre eles
	joined := strings.Join(pieces, " ")
	fmt.Println(joined)

	// verificando o ínicio de uma string
	strPrefix := strings.HasPrefix(str, "Hello")
	fmt.Println(strPrefix)

	// verificando o final de uma string
	strSuffix := strings.HasSuffix(str, "World")
	fmt.Println(strSuffix)
}
```