# Processo de Desenvolvimento e Programação C#


## Movimentação dos Personagens
- Todos os carros, tanto os controlados pelo jogador quanto pela máquina, utilizam o mesmo comportamento para sua movimentação. Os carros são divididos por diferentes níveis de velocidade, que mudam sua aceleração escalar e velocidade máxima
### Lógica geral
![Imagem do classe 1]()
- A primeira função da classe define os principais valores 

## Script Câmera 
- Cada carro controlado pelo jogador possui uma câmera dinâmica atrelada a si. A câmera é programada para que acompanhe o carro e siga seus movimentos, para aumentar a imersão durante o jogo.

![Imagem do Script 1]()
- A função `Lerp` é utilizada para gerar um "atraso" na câmera do jogador, permitindo que a câmera vá tomando uma distancia cada vez maior quanto mais rápido o carro se move, ajudando na sensação de  velocidade.
![Demonstração da distancia da câmera aumentando]()

![Imagem do Script 2]()
- Esta é uma lógica simples que muda o sentido em que a câmera olha para o jogador dependendo da direção que o carro está se movendo. A câmera verifica se a velocidade vetorial do carro é maior que o valor de tolerância para a mudança de direção, quando a condição é atingida, a câmera rotaciona para a nova posição.
![Demonstração da mudança de sentido da câmera]()

![Imagem do Script 3]()
- Motion blur - Desenvolvimento
![Demonstração do Motion blur]()

## Fatores Dificuldades das Pistas

## Habilidade dos Personagens

## Sistema de Pontuação