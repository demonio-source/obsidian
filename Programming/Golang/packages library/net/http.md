# Handle of Server

```go
func main() {

	mux := http.NewServeMux()


	http.HandleFunc("/", handleHello)
	mux.HandleFunc("/goodbye", handleGoodBye)
	
	// criando o servidor
	log.Fatal(http.ListenAndServe(":8080", mux))
}

// handle
func handleHello(w http.ResponseWriter, _ *http.Request){
	boasVindas := "Hello World\n"
	wc, err := w.Write([]byte(boasVindas))
	if err != nil {
		slog.Error("error writing response", "err", err)
		return
	}

	fmt.Printf("%d bytes written\n", wc)
}

func handleGoodBye(w http.ResponseWriter, _ *http.Request) {
	goodBye := "Adeus usuário."
	wc, err := w.Write([]byte(goodBye))
	if err != nil {
		slog.Error("error writing response", "err", err)
		return
	}

	fmt.Printf("%d bytes written\n", wc)
}
```

# URL Parameters

```go
func handleHelloParameterized(w http.ResponseWriter, r *http.Request) {
	params := r.URL.Query()
	userList := params["user"]

	username := "User"
	if len(userList) > 0 {
		username = userList[0]
	}

	var output bytes.Buffer
	output.WriteString("Hello, ")
	output.WriteString(username)
	output.WriteString("!\n")

	_, err := w.Write(output.Bytes())
	if err != nil {
		slog.Error("error writing response body", "err", err)
		return
	}
}
```



