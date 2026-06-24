```c
#include <stdio.h>

int main() {
  int x, y;
  for (int result = x + y; result <= 100; result++){
    scanf("%d %d", &x, &y);
    printf("%d\n", result);
  }

  return 0;

```