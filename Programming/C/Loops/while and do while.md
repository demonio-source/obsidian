```C
#include <stdio.h>

int main() {
  int x, y, result;

  do { // faça uma verificação apenas uma vez
    printf("Digit one number: \n");
    scanf("%d %d", &x, &y);
    result = x + y;
    printf("resultado: %d\n", result);
  } while(result <= 50); // verifica a condição no final em vez no começo

  while(1 == 1) { // enquanto for verdadeiro será infinito
    printf("Inferno\n");
    break;
  }

  return 0;
}
```