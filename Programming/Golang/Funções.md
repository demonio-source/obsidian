```go
func main(){
	fmt.Println(soma(10, 20)) // chamando a função
}


func soma (x, y int) int { // func (receiver) identifier(parametros) (returns) { code } 
	return x + y
}
```

---
# Métodos

```go
type client struct {
	nome string
	cadastro int 
}

func (c client) imprimir() { // também podemos não colocar paramêtros na função. Método
	fmt.Println(c)
}

func main() {
	pessoa01 := client  {
		"Mario",
		172812189291,
	}

	pessoa01.imprimir()
}
```

---
# Interfaces e Polimorfismo

```go
type Notificador interface {
	Enviar(mensagem string) error
}

type EmailNotificador struct{

}

func (e EmailNotificador) Enviar(mensagem string) error {
	fmt.Println("Enviando por Email:", mensagem)
	return nil
}

type SMSNotificador struct {

}

func (s SMSNotificador) Enviar(mensagem string) error {
	fmt.Println("Enviando por SMS:", mensagem)
	return nil
}

type PushNotificador struct{

}

func (p PushNotificador) Enviar(mensagem string) error {
	fmt.Println("Enviando por Push:", mensagem)
	return nil
}

func EnviarNotificacao(n Notificador, msg string) {
	n.Enviar(msg) // não importa qual tipo real é
}

func main() {
	EnviarNotificacao(EmailNotificador{}, "Olá")
	EnviarNotificacao(SMSNotificador{}, "Olá")
	EnviarNotificacao(PushNotificador{}, "Olá")
}

// Interface = lista de métodos (o contrato)
// Qualquer struct que implementar todos os métodos da interface automaticamente satisfaz ela (não precisa declarar implements)
// Isso se chama implementação implícita.
// O grande poder do Go é que você pode passar qualquer tipo que siga o contrato.
```

---
# Função Anônima

```go
func main() {
	x := import ( // função anônima
		"fmt"
	)

	x.Println("Hello World") // como fazer chamada com função anônima
// exemplo errado mas que dá pra entender
}
```