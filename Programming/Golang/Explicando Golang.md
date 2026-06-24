
### Regras

Em Golang a maneira de geomática de se usar Go é você ser sempre eficiente sempre fazer as coisas com propósitos e não deixar sujeira. Aqui um Exemplo:

```
func main() {
	resultado, err := fmt.Println("Hello World", 100, "Exemplo")
}
```

Aqui temos duas variáveis declaradas mas não utilizadas, o que causaria error em nosso programa.

Jeito certo:

```
func main() {
	resultado, err := fmt.Println("Hello World", 100, "Exemplo")
	fmt.Println(resultado, err)
}
```

---

### Imports

```
package main

import (
	"fmt"
	_ "os"  // joga fora o pacote e funciona normalmente o programa 
	
	nativo "os" // escrever um nome atrás de um pacote define ele

)

func main() {

	fmt.Println("Hello World!")
	nativo.Open()
}

```

---
### Sobre funções

```
package main

import (
	"fmt"
)

func main() {

	fmt.Println("Hello World!")

}

func init() {
	fmt.Println("init inicializa primeiro que a função main!")
}
```