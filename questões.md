Slide 4 - Funções
=================

## 1.

Crie uma função `eh_primo` que recebe um inteiro `n` e retorna se ele é primo
ou não.

Exemplos:
- `eh_primo(4) -> 0`
- `eh_primo(7) -> 1`

Dicas:
- A operação % calcula o resto entre dois valores.
    - `11 % 4 = 3`
- Em C, tipicamente usamos 1 e 0 para representar verdadeiro e falso,
  respectivamente.

## 2.

Crie uma função `todos_os_primos` que recebe um inteiro `max` e exibe todos os
primos entre `1` e `max`.

Use a função `eh_primo` do exercício anterior sem alterá-la.

# Respostas em código (fiz junto)

```c
#include <stdio.h>

int eh_primo (int x){
	if (x <= 1){
		return 0;
	}
	for (int i = 2; i*i<=x; i ++){
		if (x%i == 0){
			return 0;
		} 
	}
	return 1;
}

void todos_primos (int max){
	for (int i = 2; i<=max; i ++){
		if (eh_primo(i) == 1){
			printf("Este número é primo: %d\n",i);
		}
	}
}
void main (void) {
	int n; int r;
	printf("O que você quer fazer?\n(digite 1 para saber se seu número é primo, e 0 para quais primos entre seu número e 1)\n (1/0):");
	scanf("%d",&r);
	if (r == 1){
		printf("Digite um número inteiro:\n");
		scanf("%d", &n);
		if (eh_primo(n) == 0){
			printf("Não é primo!\n");
		}
		else{
			printf("É primo!\n");
		}
	}
	else if (r == 0){
		printf("Digite um número inteiro:\n");
		scanf("%d",&n);
		todos_primos(n);
	}
}
```
