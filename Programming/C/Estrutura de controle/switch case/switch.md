C```c
int main() {
  
  char grade;

  printf("Escreva sua nota!\n");
  scanf("\n%c", &grade);

  switch(grade) {
    case 'A':
      printf("Você tirou um A\n");
      break;
    case 'B':
      printf("Você tirou um B\n");
      break;
    default:
      printf("Você falhou\n");
      break;
  }

  return 0;
}
```