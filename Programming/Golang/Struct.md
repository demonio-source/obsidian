``` go
type Client struct { // como se faz uma struct
	Nome 		string
	Email 	string
	CPF 		int
}

type ClientInternacional struct {
	Nome 		string
	Email 	string
	CPF 		int
}

func main() {
	client := Client{ //primeira forma de atribuir dados a uma struct 
		Nome: 	"Helena",
		Email: 	"kk@kk.com",
		CPF: 		12920002,
	}
	fmt.Println(client)

	client2 := Client{"Mari", "m@m.com", 219382101} // segunda forma de atribuir dados a uma struct
	fmt.Println(client2)

	client3 := ClientInternacional{ "Helena", "h@h.com", 10202020 }
	fmt.Println(client3)
}
```

---
# Struct anônima

```go
func main() {	
	
	x := struct { // struct anônima
		Nome string
		Idade int
		Nacionalidade string
	}{ 
		"Livia",
		12,										// como atribuir a uma struct anônima
		"Brasileira",
	}
	
	fmt.Println(x)
}
```