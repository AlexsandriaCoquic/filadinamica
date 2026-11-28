#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

typedef struct No {
    int senha;
    char nome[50];
    struct No *prox;
} No;

typedef struct {
    No *inicio;
    No *fim;
    int quantidade;
} Fila;

void inicializar(Fila *f) {
    f->inicio = NULL;
    f->fim = NULL;
    f->quantidade = 0;
}

int adicionarAluno(Fila *f, int senha, const char nome[]) {

    No *novo = (No *) malloc(sizeof(No));

    if (novo == NULL) {
        printf("\nErro: memoria insuficiente!\n");
        return 0;
    }

    novo->senha = senha;
    strcpy(novo->nome, nome);
    novo->prox = NULL;

    if (f->inicio == NULL) {
        f->inicio = novo;
        f->fim = novo;
    } else {
        f->fim->prox = novo;
        f->fim = novo;
    }

    f->quantidade++;

    return 1;
}
int atenderAluno(Fila *f) {

    if (f->inicio == NULL) {
        printf("\nNao existem alunos na fila!\n");
        return 0;
    }

    No *aux = f->inicio;

    printf("\nATENDIMENTO\n");
    printf("Senha: %d\n", aux->senha);
    printf("Aluno: %s\n", aux->nome);
    printf("Aluno atendido com sucesso!\n");

    f->inicio = aux->prox;
    if (f->inicio == NULL) {
        f->fim = NULL;
    }

    free(aux);
    f->quantidade--;

    return 1;
}
void exibirFila(const Fila *f) {
    if (f->inicio == NULL) {
        printf("\nA fila esta vazia!\n");
        return;
    }

    No *atual = f->inicio;

    printf("\nFILA DE ESPERA\n");

    while (atual != NULL) {
        printf("Senha: %d | Aluno: %s\n",
               atual->senha, atual->nome);
        atual = atual->prox;
    }
    printf("\n");
}
void consultarProximo(const Fila *f) {

    if (f->inicio == NULL) {
        printf("\nNao existem alunos aguardando atendimento!\n");
        return;
    }

    printf("\n PROXIMO ATENDIMENTO \n");
    printf("Senha: %d\n", f->inicio->senha);
    printf("Aluno: %s\n", f->inicio->nome);
    printf("\n");
}

void liberarFila(Fila *f) {

    No *atual = f->inicio;

    while (atual != NULL) {
        No *aux = atual;
        atual = atual->prox;
        free(aux);
    }

    f->inicio = NULL;
    f->fim = NULL;
    f->quantidade = 0;
}

int lerTexto(char texto[], int tamanho) {
    if (fgets(texto, tamanho, stdin) == NULL) {
        return 0;
    }
    size_t comprimento = strlen(texto);
    if (comprimento > 0 && texto[comprimento - 1] == '\n') {
        texto[comprimento - 1] = '\0';
    } else {
        int c;
        while ((c = getchar()) != '\n' && c != EOF);
    }
    return 1;
}
int main(void) {

    Fila fila;
    int opcao;
    int proximaSenha = 1;
    char nome[50];
    char entrada[20];
    char *fim;

    inicializar(&fila);

    do {
        printf("\n");
        printf("\n");
        printf("SECRETARIA ACADEMICA\n");
        printf("\n");
        printf("1 - Adicionar aluno a fila\n");
        printf("2 - Atender proximo aluno\n");
        printf("3 - Exibir fila de espera\n");
        printf("4 - Consultar proximo aluno\n");
        printf("5 - Informar quantidade na fila\n");
        printf("0 - Encerrar programa\n");
        printf("\n");
        printf("Escolha uma opcao: ");

        if (!lerTexto(entrada, sizeof(entrada))) {
            break;
        }
        opcao = (int) strtol(entrada, &fim, 10);
        while (isspace((unsigned char)*fim)) {
            fim++;
        }
        if (fim == entrada || *fim != '\0') {
            printf("\nOpcao invalida! Digite um numero.\n");
            continue;
        }
        switch (opcao) {
            case 1:
                printf("\nDigite o nome do aluno: ");
                if (!lerTexto(nome, sizeof(nome))) {
                    opcao = 0;
                    break;
                }
                if (nome[0] == '\0') {
                    printf("\nO nome nao pode ficar vazio!\n");
                    break;
                }
                if (adicionarAluno(&fila, proximaSenha, nome)) {
                    printf("\nAluno adicionado com sucesso!\n");
                    printf("Senha gerada: %d\n", proximaSenha);
                    proximaSenha++;
                }
                break;
            case 2:
                atenderAluno(&fila);
                break;
            case 3:
                exibirFila(&fila);
                break;
            case 4:
                consultarProximo(&fila);
                break;
            case 5:
                printf("\nQuantidade de alunos aguardando: %d\n",fila.quantidade);
                break;
            case 0:
                printf("\nEncerrando o sistema...\n");
                liberarFila(&fila);
                printf("Memoria liberada com sucesso!\n");
                printf("Programa finalizado.\n");
                break;
            default:
                printf("\nOpcao invalida! Tente novamente.\n");
                break;
        }
    } while (opcao != 0);
    liberarFila(&fila);
    return 0;
}
