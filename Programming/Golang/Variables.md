``` go
func main() {
	// constantes não podem ser alterada depois de criada
	const myconst string = "HelloWorld"

	// números positivos e negativos
	var numb1 int				// armazena um número inteiro com 4 ou 8 bytes (depende da arquitetura do processador)
	var numb2 int8 			// armazena um número inteiro com 8bytes
	var numb3 int16 		// armazena um número inteiro com 16bytes
	var numb4 int32 		// armazena um número inteiro com 32bytes
	var numb5 int64 		// armazena um número inteiro com 64bytes
	
	// apenas números positivos
	var numb01 uint
	var numb02 uint8
	var numb03 uint16
	var numb04 uint32
	var numb05 uint64

	// floats (números de ponto flutuantes)
	var 	float01 	float32 = 666.0		// menor precisão
	var 	float02 	float64	=	666.1		// maior precisão
	
	// strings e runas
	var mystring string = "HelloWorld" // para texto

	var myrune rune = 'A' // para caractere

	// verdadeiro ou falso
	var mybool bool = false
	var mybool02 bool = true
}
```

