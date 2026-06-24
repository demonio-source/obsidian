```go
func main() {
	// pegando o diretório atual
	dirAtual, err := os.Getwd()
	if err != nil {
		fmt.Println("Error ao pegar diretório atual", err)
	}
	fmt.Println(dirAtual)

	// pegando user do OS
	usuario := os.Getenv("USER") // ou "USERNAME" no windows
	fmt.Println(usuario)

	// criando um arquivo
	arquivo, err := os.Create("exp.txt")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer arquivo.Close() // sempre feche o arquivo no final

	_, err = arquivo.WriteString("Escrevendo..") // escrevendo no arquivo
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println("Escrito com sucesso!")

	// lendo arquivo
	conteudo, err := os.ReadFile("exp.txt")
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println("Archive:", string(conteudo))

	// verificando se um arquivo existe
	archive, err := os.Stat("exp.txt")
	if err != nil {
		fmt.Println("Arquivo não existe: ", archive)
	} else {
		fmt.Println("Arquivo existe: ", archive)
	}

	// criando uma pasta
	err = os.Mkdir("minha_pasta", 0755)
	if err != nil {
		fmt.Println("Error ao criar a pasta", err)
	} else {
		fmt.Println("Pasta criada com sucesso")
	}

	// listando arquivos
	arquivos, err := os.ReadDir(".")
	if err != nil {
		fmt.Println("Error ao listar diretório: ", err)
	}
	for _, item := range arquivos {
		tipo := "Arquivo"
		if item.IsDir() {
			tipo = "Pasta"
		}
		fmt.Printf("%s - %s\n", tipo, item.Name())
	}

	// removendo arquivos
	err = os.Remove("exp.txt")
	if err != nil {
		fmt.Println("Error ao remover arquivo: ", err)
	} else {
		fmt.Println("Arquivo exp.txt removido!")
	}

	// pegando o executavel do ambiente
	executavel, _ := os.Executable()
	fmt.Println("Caminho do executavel: ", executavel)
}
```

---
```go
	// mudando permissão de arquivo
	os.Create("arquivo.txt")
	os.Chmod("arquivo.txt", 0600) // apenas dono pode ler

	// abrindo arquivo
	arquivo, err := os.Open("arquivo.txt")
	if err != nil {
		fmt.Println("Arquivo aberto.")
	}
	fmt.Println(arquivo)
```