# Desafio_Aventureiro_-Pecas_Xadrex.c
//#include <stdio.h>

int main() {
    int opcao;     // Guarda a escolha da peça (menu principal)
    int casas;     // Quantas casas o jogador quer mover
    int i, j;      // Contadores usados nos laços de repetição

    // Para o Cavalo, definimos as "casas" fixas do movimento L
    int movimentosCavaloBaixo = 2;
    int movimentosCavaloEsquerda = 1;

    printf("  BEM-VINDO AO JOGO DE XADREZ SIMPLIFICADO \n");
    printf("=============================================\n");
    printf("Neste jogo, voce vai escolher uma peca e mover pelo tabuleiro!\n");
    printf("As pecas disponiveis sao: Torre, Bispo, Rainha e Cavalo.\n");
    printf("Cada uma se move de um jeito diferente!\n");

    do {
        printf("\n===== MENU DE JOGADAS =====\n");
        printf("1 - Mover a Torre (em linha reta)\n");
        printf("2 - Mover o Bispo (na diagonal)\n");
        printf("3 - Mover a Rainha (em qualquer direcao)\n");
        printf("4 - Mover o Cavalo (em L: 2 baixo, 1 esquerda)\n");
        printf("0 - Sair do jogo\n");
        printf("=================================\n");
        printf("Escolha sua opcao: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1: // TORRE
                printf("\n--- Movimento da TORRE ---\n");
                printf("A Torre anda em linha reta: esquerda, direita, cima ou baixo.\n");
                printf("Quantas casas voce quer mover para a DIREITA? ");
                scanf("%d", &casas);

                printf("\n Movendo a Torre:\n");
                for (i = 1; i <= casas; i++) {
                    printf("Casa %d: Direita\n", i);
                }
                printf(" A Torre terminou o movimento!\n");
                break;

            case 2: // BISPO
                printf("\n--- Movimento do BISPO ---\n");
                printf("O Bispo anda na diagonal (exemplo: cima e direita).\n");
                printf("Quantas casas voce quer mover na diagonal (CIMA + DIREITA)? ");
                scanf("%d", &casas);

                printf("\n Movendo o Bispo:\n");
                i = 1;
                while (i <= casas) {
                    printf("Casa %d: Cima e Direita\n", i);
                    i++;
                }
                printf(" O Bispo terminou o movimento!\n");
                break;

            case 3: // RAINHA
                printf("\n--- Movimento da RAINHA ---\n");
                printf("A Rainha pode se mover em qualquer direcao.\n");
                printf("Quantas casas voce quer mover para a ESQUERDA? ");
                scanf("%d", &casas);

                printf("\n==Movendo a Rainha:==\n");
                i = 1;
                do {
                    printf("Casa %d: Esquerda\n", i);
                    i++;
                } while (i <= casas);
                printf("A Rainha terminou o movimento!\n");
                break;

            case 4: // CAVALO
                printf("\n--- Movimento do CAVALO ---\n");
                printf("O Cavalo se move em L: duas casas para baixo e uma casa para a esquerda.\n\n");
                
                i = 1; // contador do loop externo (while)
                // Loop externo: repete enquanto o Cavalo não tiver terminado seu "L"
                while (i <= 1) {  // só precisa executar uma vez por movimento "L"
                    printf("Movendo o Cavalo:\n");

                    // Loop for interno: movimenta duas casas para baixo
                    for (j = 1; j <= movimentosCavaloBaixo; j++) {
                        printf("Casa %d: Baixo\n", j);
                    }

                    // Movimento final do "L" (uma casa para a esquerda)
                    j = 1;
                    do {
                        printf("Casa %d: Esquerda\n", j);
                        j++;
                    } while (j <= movimentosCavaloEsquerda);

                    printf(" O Cavalo terminou o movimento!\n");
                    i++;
                }
                break;

            case 0:
                printf("\nSaindo do jogo... Ate a proxima partida!\n");
                break;

            default:
                printf("\n Opcao invalida! Escolha um numero entre 0 e 4.\n");
        }

    } while (opcao != 0);

    printf("   FIM DO JOGO! Esperamos que tenha gostado.\n");
    return 0;
}
