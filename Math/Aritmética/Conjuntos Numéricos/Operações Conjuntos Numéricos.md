Um conjunto é simplesmente uma coleção de objetos distintos que agrupamos e consideramos como um todo único.

Exemplo:
		$$ \mathbb{N} = \{ 1, \ 2,\ 3,\ 4,\ 5 \}  $$
cada objeto declarado dentro do ```{}``` é chamado de **Elementos** ou **Membros do Conjunto**.

> 	Distinto significa que nenhum elemento se repete dentro de um conjunto e a ordem não importa.

Se eu disser um conjunto de cores em um semáforo, podemos ter um conjunto ```A``` cuja a coleção é vermelho, amarelo, verde e outro conjunto ```B``` cuja coleção é verde, vermelho, amarelo e vermelho.

Exemplo:
$$ A = \{vermelho,\space amarelo,\space verde\}$$

$$B = \{ verde,\space vermelho,\space amarelo,\space vermelho \}$$

Portanto, ambos conjuntos são iguais porque **a ordem não importa** e os elementos repetidos são ignorados em um conjunto. Um conjunto é bem definido, o que significa que, para qualquer objeto dado, podemos decidir claramente se ele pertence ao conjunto ou não. 

Por exemplo, o conjunto dos meses do ano é bem definido porque sempre podemos dizer se um nome como abril está incluído. Embora algo vago como o conjunto de flores bonitas não seja bem definido, pois diferentes pessoas podem discordar sobre quais flores são consideradas bonitas. Na verdade, os elementos de um conjunto não precisam estar relacionados de forma alguma.

É fácil ter um conjunto contendo <u>uma pessoa, duas flores, um notebook e o número 10</u>. E ainda assim é um conjunto válido, pois podemos dizer claramente o que há nele. A única condição é que a coleção esteja bem definida. Portanto, dizer que se trata de uma pessoa e duas flores está perfeitamente correto. Mas chamar isso de conjunto de coisas boas não é, já que a palavra "bom" é subjetiva e imprecisa. Um conjunto pode ser representado principalmente de duas maneiras. 

###### Forma de lista e Forma de Construção de Conjunto

Na Forma de Lista, também chamada de Forma Tabular, simplesmente listamos todos os elementos do conjunto dentro de chaves ```{}```, separados por vírgulas.

Por exemplo:

$$ \{ a,\space e, \space i, \space o, \space u \} $$

O conjunto de vogais em inglês pode ser escrito assim. Por outro lado temos uma Forma de Contrução de Conjunto onde não listamos todos os elementos um por um. mas os descrevemos por uma propriedade ou condição que todos eles satisfazem. Por exemplo, o mesmo conjunto de vogais pode ser escrito como o conjunto de todas as letras X de modo que a letra X seja uma vogal em inglês.

$$ \{X:\} $$
Quando dizemos "conjuntos de todas as letras X", estamos introduzindo um símbolo X que representa qualquer elemento possível que possamos considerar. Em seguida, adicionamos uma condição ```:``` que determina que X seja uma vogal em inglês. Essa condição age como um filtro. Isso nos indica quais letras são permitidas dentro do conjunto. Aqui, estamos coletando todas as letras X do alfabeto inglês, mas mantemos apenas aquelas que satisfazem a regra de serem uma vogal. A vantagem dessa forma é que não precisamos escrever todos os membros quando o conjunto é muito grande ou mesmo infinito.

Por exemplo, o conjunto de todos os números inteiros maiores que cinco pode ser escrito como o conjunto de todos números X tais que X é um número inteiro e X é maior que cinco.

$$ \{ X:\space X\in W,\space X > 5 \}$$
Aliás, esse símbolo ```:``` ou ```|```significa "tal que". Então esse símbolo ```∈``` significa "pertence a" (mostra que X pertence a W), que é um símbolo de número inteiro, e isso ```,``` representa "e". Então no conjunto dizemos isso com "X tal que, X pertence a um número inteiro, e X é maior que 5". Claramente, na Forma de Lista, teríamos que escrever ```{6, 7, 8, 9, ...}```e assim por diante para sempre, o que é impossível. Mas, no formato Construção de Conjuntos, uma única regra clara captura toda a coleção infinita.

###### Tipos de Conjunto

Quando começamos a analisar os conjuntos mais de perto, vemos que eles podem ser de tipo diferentes. 

> 	Um conjunto é chamado finito se contiver um número limitado de elementos, como o conjunto dos meses em um ano

Enquanto um conjunto é infinito se a contagem de seus elementos nunca termina, como o conjunto dos números inteiros. Já definimos o que queremos dizer quando afirmamos que dois conjuntos são iguais, ou seja, que eles possuem exatamente os mesmos elementos, independentemente da ordem ou repetição. Dois conjuntos são equivalentes se tiverem o mesmo número de elementos, mesmo que os elementos em si sejam diferentes. 

Por exemplo:

$$ \{ a,e,i,o,u \} $$
$$ \{ 1,2,3,4,5 \} $$

O conjunto das vogais e o conjunto dos números de 1 até 5 são equivalentes, pois ambos contêm cinco elementos. Temos também alguns tipos especiais de conjunto, como o conjunto unitário, que possui exatamente um elemento, como o conjunto do 5 sozinho.
$$ \{ 5 \} $$
Enquanto um **Conjunto Vazio** ou **Conjunto Nulo** não possui nenhum elemento, como o conjunto dos meses com mais de 31 dias. Será um conjunto vazio. Outra ideia importante é a do **Subconjuntos**.

Se todo elemento de um conjunto A também é um elemento de um conjunto B, dizemos que A é um subconjunto de B.

Por exemplo:

$$ A = \{ 1,2 \} $$
$$ B = \{ 1,2,3,4 \} $$
Todo elemento de A também está em B. Portanto, A é um subconjunto de B.

$$ A \subseteq B $$
Este é o símbolo que usamos para subconjutno ```⊆```. Da mesma forma, se A é conjunto vermelho e azul, e B é o conjunto vermelho, azul, verde e amarelo, então A é um subconjunto de B. Agora, um conjunto vazio é considerado um subconjunto de todos os conjuntos possíveis porque não há nenhum elemento nele que possa violar a regra. Agora, se A é um subconjunto de B, mas B tem pelo menos um elemento que não pertence a A, então A é chamado de **Subconjunto Próprio de B** e denotamos assim:

$$ A \subset B $$ 
Por exemplo, se A é o conjunto 1, 2 e B é o conjunto 1, 2, 3 então A é um subconjunto próprio de B porque B tem o elemento extra três que não está em A. Essa é a diferença entre **Subconjunto** e **Subconjunto Próprio**.

Em subconjuntos A pode ser menor que B ou exatamente igual a B. Mas em subconjuntos próprios, B deve ter pelo menos um elemento extra.

Agora, podemos até ter um conjunto de de conjuntos, ou seja, um conjunto onde cada elemento em si é um conjunto, como um conjunto cujos membros são o conjunto das vogais e o conjunto das consoantes.

$$ A = \{ \space \{\space vogais\space\}, \space\{\space consoantes\space\}\space\} $$

Essa ideia, combinada com a ideia de subconjuntos, nos dá o **Conjunto de Potência**, que é o conjunto de todos os subconjuntos possíveis de um determinado conjunto.

Por exemplo:

$$ X = \{1,2\} $$
$$ \{ \space \{ \} \space, \space \{ \space 1 \space \}, \space \{ \space 2 \space \}, \space \{ \space 1,2 \space \} \space \} $$

Se X é o conjunto 1 e 2, então o conjunto de potência de X é a coleção de quatro subconjuntos. O conjunto nulo, o conjunto que contém 1, o conjunto que contém 2 e o conjunto que contém 1 e 2 juntos. Todos esses conjuntos são subconjuntos do conjunto X. E esse conjunto, que é o conjunto de todos esses subconjuntos, é um conjunto de potência de X. 

Um superconjunto trata da comparação entre dois conjuntos. Se cada elemento do conjunto A estiver dentro do conjunto B, então B é chamado de superconjunto de A.

Por exemplo:

$$ B = \{ 1,2,3 \} $$
$$ A = \{ 1,2 \} $$   $$ B \supseteq A $$
Aqui, B é um superconjunto de A. Portanto, um superconjunto é simplesmente o oposto de um subconjunto. E um superconjunto próprio é o oposto de um subconjunto próprio.
$$ B \supset A $$
Por fim também temos o **Conjunto Universal**, que é um superconjunto de todos os conjuntos que depende do contexto. Por exemplo, se em uma sala de aula com 50 alunos, A for o conjunto de alunos que jogam críquete e B for o conjunto de alunos que jogam futebol, tanto A quanto B são subconjunto do conjunto universal U, que é a turma inteira de 50 alunos.

###### Operação em Conjunto

Em seguida, vamos falar sobre operação com1 conjuntos, que são maneiras simples de combinar ou comparar conjuntos diferentes e nos ajudam a estudar como os conjuntos se relacionam entre si.

Continua: https://www.youtube.com/watch?v=iTZfATpm0Yk 8min