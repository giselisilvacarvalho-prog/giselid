Olá 
Nesse tema de hoje vamos resolver alguns quizes sobre o agrinho, perguntas sobre o agrinho 

def quiz_agrinho():
    print("=" * 40)
    print("      QUIZ AGRINHO - GUTRAB 2026      ")
    print("=" * 40)
    
    pontos = 0
    
    # Pergunta 1
    print("\n1. Qual é o principal objetivo do Programa Agrinho?")
    print("A) Incentivar o uso de agrotóxicos.")
    print("B) Levar informações sobre cidadania e sustentabilidade às escolas.")
    print("C) Vender máquinas agrícolas.")
    resposta = input("Sua resposta (A, B ou C): ").strip().upper()
    if resposta == "B":
        pontos += 1
        print("Correto! 🌱")
    else:
        print("Errado. A resposta correta era B.")

    # Pergunta 2
    print("\n2. Qual dessas práticas ajuda a preservar o solo na agricultura?")
    print("A) Rotação de culturas.")
    print("B) Desmatamento.")
    print("C) Queimadas regulares.")
    resposta = input("Sua resposta (A, B ou C): ").strip().upper()
    if resposta == "A":
        pontos += 1
        print("Correto! 🌾")
    else:
        print("Errado. A resposta correta era A.")

    # Resultado Final
    print("-" * 40)
    print(f"Fim do Quiz! Você acertou {pontos}/2 perguntas.")
    if pontos == 2:
        print("Parabéns! Você conhece muito sobre o Agrinho!")
    else:
        print("Continue estudando sobre a sustentabilidade no campo!")
    print("-" * 40)