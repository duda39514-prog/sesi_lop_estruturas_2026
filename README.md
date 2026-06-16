# Estruturas

# Cliente

´´´c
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
