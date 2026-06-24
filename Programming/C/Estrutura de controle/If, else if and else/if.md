```c
#include <stdio.h>

// Operadores Relacionais:
// == | igual a
// != | diferente de
// >  | maior que
// <  | menor que
// >= | maior ou igual a
// <= | menor ou igual a

int main() {
  int x, y;
  
  printf("\nDigite um número: ");

  scanf("%d %d", &x, &y);

  const int resultado = x + y;

  if (resultado < 50){
    printf("\n%d | seu resultado foi menor que 50\n", resultado);
  } else if (resultado == 50){
    printf("\n%d | seu resultado foi cinquenta, parabéns.\n", resultado);
  } else {
    printf("\n%d | seu resultado foi maior que 50\n", resultado);  
  }

  return 0;
}
```