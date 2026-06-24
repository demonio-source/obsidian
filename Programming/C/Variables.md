```c
#include <stdio.h>
#include <stdbool.h>

// Obs: C não é uma linguagem orientada a objeto.

int main() {
  
  int x; // declaração
  x = 123; // inicialização
  int y = 321; // declaração + inicialização
  
  int myInt = 25; // int armazena números inteiros | 4 bytes (32 bits)
  short myShort = 9; // short armazena números inteiros, chars, float com menor capacidade | 2 bytes (16 bits)
  long myLong = 100; // long armazena números inteiros, chars, float com maior capacidade | 8 bytes (64 bits)
  long long myLongLong = 200; // long long armazena números inteiros, chars, float com mais ainda capacidade | 8 bytes (64 bits)
  unsigned long myUnsignedLong = 20.0000; // unsigned começa de 0 até o número máximo de um int, float ou char
  float myFloat = 1.5; // float armazena um ponto flutuante com precisão simples | 4 bytes (32 bits)
  double myDouble = 25.5; // mais precisão que float | 8 bytes (64 bits)
  char myChar1 = 'A'; // char pode armazenar um caractere or podemos fazer uma matrix | 1 byte (8 bits)
  char myChar2[] = "Linux"; // Obs: não temos strings em C, então usamos uma matrix (arrays) | 1 byte (8 bits)
  bool myBool = false; // 0 para falso, 1 para true. | 1 byte (8 bits)
    
  // para exibir uma variavel precisa de um formatador
  // Exemple: %d, 
  printf("myInt: %d\n", myInt);
  printf("myShort: %d\n", myShort);
  printf("myLong: %ld\n", myLong);
  printf("myLongLong: %lld\n", myLongLong);
  printf("myUnsignedLong: %lu\n", myUnsignedLong); // pra unsigned o formato tem que ser depois
  printf("myFloat: %f\n", myFloat);
  printf("myDouble: %lf\n", myDouble); // para double tem que ter formatador 'l'
  printf("myChar1: %c\n", myChar1);
  printf("myChar2: %s\n", myChar2);
  printf("myBool: %d\n", myBool);

  return 0;
}
```