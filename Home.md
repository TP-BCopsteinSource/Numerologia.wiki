# Introdução
O objetivo do projeto é desenvolver um pequeno sistema de cálculo de numerologia para ser usado como exemplo na disciplina de técnicas de programação.

# Fundamentação
* Todos os cálculos em numerologia baseiam-se na **redução** de numerais ou palavras a um único dígito
* Para fazer isso somam-se os números equivalentes as letras. Se o resultado for maior que 1 dígito somam-se os dígitos do resultado e assim sucessivamente até que se obtenha apenas um dígito. O dígito resultante é então mapeado em um significado
* Os significados dos dígitos, bem como a tabela usada para a codificação das letras podem variar conforme a cultura. 

* Tabela Pitagórica (CABALAH)
  1  2  3  4  5  6  7  8  9  
  A  B  C  D  E  F  G  H  I 
  J  K  L  M  N  O  P  Q  R
  S  T  U  V  W  X  Y  Z

* Tabela Chaldean
  1  2  3  4  5  6  7  8  
  A  B  C  D  E  U  O  F 
  I  K  L  M  N  V  Z  P
  Q  R  G  T  H  W
  J     S     X  
  Y   

* Exemplo:
    * Antonio: 1+5+2+6+5+9+6 = 34 = 3+4 = 7 

* Significado dos números (CABALAH): 
    * 1: individualidade, independência, aventura, iniciativa, originalidade
    * 2: diplomacia, mediação, cuidado, sensibilidade, cooperação
    * 3: entusiasmo, inspiração, imaginação, otimismo, criatividade
    * 4: concentração, gerenciamento, dedicação, eficiência, organização
    * 5: invenção, variedade, aventura, flexibilidade, mudança
    * 6: beleza, domesticidade, saúde, paixão, confiabilidade, caseiro
    * 7: pesquisa, compreensão, intuição,investigação, solicitude
    * 8: força. capacidade, eficiência, habilidades, trabalho duro, determinação
    * 9: imaginação, intuição, generosidade, devoção, dedicação
    * 11 (número mestre): consciência, criatividade, sonhos, inspiração, intensidade
    * 22 (número mestre): conquistador, ingenuidade, muita energia, inovação, idealismo

* Se o último resultado antes do dígito final for um **número mestre** então o número mestre influencia o resultado final.

* Cálculos:
    * Cálculo do número da vida: redução dos dígitos da data de nascimento (dd/mm/aaaa)

    * Cálculo do número do destino: reduzir cada palavra do nome com o qual foi registrado. Somar os dígitos encontrados e continuar reduzindo se for o caso

    * Cálculo do número do desejo da alma: somam-se apenas os números das vogais do nome com o qual foi registrado. Considera-se todas as palavras do nome como uma só para esta soma. Em inglês **W** e **Y** são consideradas vogais.


