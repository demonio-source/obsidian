```go
func main() {
	// executando um comando + pegando a saída
	cmd := exec.Command("echo", "Olá, Go!")
	output, _ := cmd.Output() // retorna apenas stdout (Comando que devem dar certo)
	fmt.Println("Saída do comando echo: ", string(output))

	// executando comando com argumentos
	cmd2 := exec.Command("ping", "-c", "3", "google.com")
	output2, _ := cmd2.CombinedOutput() // retorna stdout + stderr (Debugging)
	fmt.Println(string(output2))

	// rodando comando e capturando em tempo real
	cmd3 := exec.Command("ls", "-la")
	cmd3.Stdout = os.Stdout // mostra direto no terminal
	cmd3.Stderr = os.Stderr // Debugging direto no terminal
	err := cmd3.Run()       // executa o comando e espera ele terminar
	if err != nil {
		fmt.Println("Comando executado com sucesso")
	} else {
		fmt.Println("Error ao executar comando", err)
	}

	// ---------------------------------------- //

	// verificando se um comando existe
	_, err = exec.LookPath("git")
	if err == nil {
		fmt.Println("Git está instalado")
	} else {
		fmt.Println("Git não está instalado")
	}

}
```

---

```go
	cmd1 := exec.Command("ping", "-c", "5", "google.com")

	err := cmd1.Start() // inicia o comando imediatamente (depois de chamar não pode configurar Stdout, Stderr e Stdin)
	if err != nil {
		fmt.Println("Erro ao iniciar ping:", err)
		return
	}

	fmt.Println("Processo iniciado com PID:", cmd1.Process.Pid)

	err = cmd1.Wait() // espera o comando que foi iniciado com Start terminar.
	if err != nil {
		fmt.Println("Ping terminou com erro", err)
	} else {
		fmt.Println("Ping finalizado com sucesso!")
	}

```