# Jogo-batalha-naval
Jogo de batalha naval
import random

# Tamanho do tabuleiro
TAMANHO = 5
NUM_NAVIOS = 3

def criar_tabuleiro():
    return [["~" for _ in range(TAMANHO)] for _ in range(TAMANHO)]

def printar_tabuleiro(tabuleiro, ocultar=False):
    print("  " + " ".join(str(i) for i in range(TAMANHO)))
    for i, linha in enumerate(tabuleiro):
        linha_visivel = []
        for celula in linha:
            if ocultar and celula == "N":
                linha_visivel.append("~")
            else:
                linha_visivel.append(celula)
        print(f"{i} " + " ".join(linha_visivel))
    print()

def posicionar_navios(tabuleiro):
    navios = 0
    while navios < NUM_NAVIOS:
        x = random.randint(0, TAMANHO - 1)
        y = random.randint(0, TAMANHO - 1)
        if tabuleiro[x][y] == "~":
            tabuleiro[x][y] = "N"
            navios += 1

def jogada(tabuleiro, x, y):
    if tabuleiro[x][y] == "N":
        tabuleiro[x][y] = "X"
        return "Acertou!"
    elif tabuleiro[x][y] in ["X", "O"]:
        return "Já atirou aqui!"
    else:
        tabuleiro[x][y] = "O"
        return "Errou!"

def contar_acertos(tabuleiro):
    acertos = 0
    for linha in tabuleiro:
        acertos += linha.count("X")
    return acertos

def turno_computador(tabuleiro_usuario):
    while True:
        x = random.randint(0, TAMANHO - 1)
        y = random.randint(0, TAMANHO - 1)
        if tabuleiro_usuario[x][y] not in ["X", "O"]:
            print(f"Computador atirou em ({x}, {y})")
            return jogada(tabuleiro_usuario, x, y)

def main():
    print("🚢 BATALHA NAVAL 🚢\n")
    
    # Tabuleiros
    tabuleiro_usuario = criar_tabuleiro()
    tabuleiro_computador = criar_tabuleiro()

    # Posicionando navios
    posicionar_navios(tabuleiro_usuario)
    posicionar_navios(tabuleiro_computador)

    while True:
        print("Seu tabuleiro:")
        printar_tabuleiro(tabuleiro_usuario)

        print("Tabuleiro do computador:")
        printar_tabuleiro(tabuleiro_computador, ocultar=True)

        # Jogada do usuário
        try:
            x = int(input("Linha (0 a 4): "))
            y = int(input("Coluna (0 a 4): "))
            if not (0 <= x < TAMANHO and 0 <= y < TAMANHO):
                print("Coordenadas inválidas. Tente novamente.")
                continue
        except ValueError:
            print("Entrada inválida. Use números.")
            continue

        resultado = jogada(tabuleiro_computador, x, y)
        print(f"Você {resultado}")

        # Verifica vitória do jogador
        if contar_acertos(tabuleiro_computador) == NUM_NAVIOS:
            print("🎉 Você venceu!")
            break

        # Turno do computador
        resultado_pc = turno_computador(tabuleiro_usuario)
        print(f"O computador {resultado_pc}")

        # Verifica vitória do computador
        if contar_acertos(tabuleiro_usuario) == NUM_NAVIOS:
            print("💀 O computador venceu!")
            break

if __name__ == "__main__":
    main()
