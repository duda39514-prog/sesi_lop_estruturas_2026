# Estruturas

# Cliente

```c
#include <stdio.h>
#include <windows.h>

struct Cliente{
	char nome[50];
	int idade;
	char email[100];
};

void main(){
	struct Cliente cli;
	struct Cliente cli2;
	struct Cliente cli3;
	
	strcpy(cli.nome, "Joao da silva");
	cli.idade = 25;
	strcpy(cli.email, "Joao@email.com");
	printf("%s, idade: %d, %s\n", cli.nome, cli.idade, cli.email);
	
	strcpy(cli2.nome, "Clarisse Lispector");
	cli2.idade = 67;
	strcpy(cli2.email, "Clarrise@email.com");
	printf("%s, idade: %d, %s\n", cli2.nome, cli2.idade, cli2.email);
	
	strcpy(cli3.nome, "José silveira");
	cli3.idade = 35;
	strcpy(cli3.email, "José@email.com");
	printf("%s, idade: %d, %s\n", cli3.nome, cli3.idade, cli3.email);
	
	getch();

}
´´´
```
# Clientes

```c
#include <stdio.h>
#include <windows.h>
struct Cliente{
	char nome[50];
	int idade;
	char email[100];
};

void main(){
	struct Cliente clientes[5];
	
	strcpy(clientes[0].nome, "Joao da silva");
	clientes[0].idade = 25;
	strcpy(clientes[0].email, "Joao@email.com");

	strcpy(clientes[1].nome, "Clarisse Lispector");
	clientes[1].idade = 55;
	strcpy(clientes[1].email, "Clarisse@email.com");
	
	strcpy(clientes[2].nome, "José silveira");
	clientes[2].idade = 30;
	strcpy(clientes[2].email, "José@email.com");
	
	for(int i = 0; i < 5; i++){
		printf("%s\tidade: %d\t%s\n", clientes[i].nome, clientes[0].idade, clientes[0].email);
}
	getch();
}
```

# Inserirpreço

```c
#include <stdio.h>
#include <windows.h>
struct Produtos{
	char nome[50];
	int preco; 
    int quantidade;
};

void main(){
	struct Produtos pro[2];
    
    printf("Digite o nome, preço e quantidade de produtos:\n");
    for(int i = 0; i < 2; i++){
    	scanf(" %s %d %d", &pro[i].nome, &pro[i].preco, &pro[i].quantidade);
    		printf("Nome: %s\n Preco: %d\n Quantidade: %d\n", pro[i].nome, pro[i].preco, pro[i].quantidade);
	}
    

	getch();

}
```

# Preço

```c
#include <stdio.h>
#include <windows.h>
struct Produto{
	char nome[50];
	int preco;
	int quantidade;
};

void main(){

	struct Produto pro;
	strcpy(pro.nome, "Sabao em po");
	pro.preco = 2.90;
	pro.quantidade = 5;
	
	float total = pro.preco * pro.quantidade; 
	
    printf("produto: %s\n preco: %d\n quantidade do produto: %d ", pro.nome, pro.preco, pro.quantidade);
     printf("O valor do produto e %2.f\n", total);
    
	getch();
	}
```

# Produtos

```c
#include <stdio.h>
#include <windows.h>
struct Produto{
	char nome[50];
	int preco;
	char quantidade[500];
};

void main(){
	struct Produto pro;
	
	
	strcpy(pro.nome, "Sabao em po");
	pro.preco = 2;
	strcpy(pro.quantidade, "5 produtos");
	
    printf("%s\n preco: %d\n %s\n", pro.nome, pro.preco, pro.quantidade);
    
    

	getch();
}
```
