# MEU_PRIMEIRO-PROGRAMA-EM-C.
SUPER TRUNFO CADASTRO DE CARTAS EM C.


#include <stdio.h>
int main(){
char Estado1[3];
char Cidade1[50];
char Codigocarta1[4];
int Populacao1;
int Pontosturisticos1;
float Pib1;
float area1;

printf("Digite um estado: \n"); 
scanf("%2s", Estado1); 

printf("Digite O codigo: \n"); 
scanf(" %3s", Codigocarta1); 

printf("Digite a cidade: \n"); 
scanf(" %49s", Cidade1); 

printf("Digite a Populacao: \n"); 
scanf("%d", &Populacao1); 

printf("Digite o numero de pontos turisticos: \n"); 
scanf("%d", &Pontosturisticos1); 

printf("Digite o Pib da cidade: \n"); 
scanf("%f", &Pib1); 

printf("Digite a area da cidade: \n"); 
scanf("%f", &area1); 

printf("Estado: %s - Cidade: %s, Codigo da Carta: %s\n", 
    Estado1, Cidade1, Codigocarta1); 
printf("Populacao: %d - Pib: %.2f bilhoes de reais - Area da cidade: %.2f km²\n", 
    Populacao1, Pib1, area1); 
printf("Pontos Turisticos: %d\n", 
    Pontosturisticos1); 
return 0;
}

//Carta 02
#include <stdio.h>
int main2(){

char Estad02[3];
char Cidade2[50];
char Codigocarta2[4];
int Populacao2;
int Pontosturisticos2;
float Pib2;
float Area2;

printf("Digite o estado: \n");
scanf("%2s", Estad02);

printf("Digite a cidade: \n");
scanf("%49s", Cidade2);

printf("Digite o codigo: \n");
scanf("%3s", Codigocarta2);

printf("Digite a populacao: \n");
scanf("%d", Populacao2);

printf("Digite os Pontos Turisticos: \n");
scanf("%d", Pontosturisticos2);

printf("Digite o pib: \n");
scanf("%2f", Pib2);

printf("Digite a area: \n");
scanf("%2f", Area2);

printf("Estado 2: %2s - Cidade 2: %49s - Codigo 2: %3s \n");
printf("Populacao 2: %d - Pontos turisticos 2: %d - Pib 2: %2f \n");
printf("Area 2: %2d \n");

return 0; }