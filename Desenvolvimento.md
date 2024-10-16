# Processo de Desenvolvimento e Programação C#


## Movimentação dos Personagens
- Todos os carros, tanto os controlados pelo jogador quanto pela máquina, utilizam o mesmo comportamento para sua movimentação. Os carros são divididos por diferentes níveis de velocidade, que mudam sua aceleração escalar e velocidade máxima
### Lógica geral
![Imagem do classe 1]()
- O primeiro método da classe define os principais valores que serão usados para a movimentação do carro. Este é uma método que é chamada apenas uma vez, ou seja, só é utilizado quando o carro passa a existir.

![Imagem do Script 2]()
- Esta é um método que define a aceleração e o sentido do carro, direções verticais e horizontais respectivamente. Este método é constantemente atualizado.

![Imagem do Script 3]()
- Este é o método que efetivamente move o carro, funcionando em diversas partes.
   - **Guia do Carro**. Nesse segmento do método, é definida a angulação das rodas para guiar os carros. Para auxiliar essa rotação, é utilizado uma rotação com uma força externa para girar o carro para o sentido correto.
   - **Velocidade e RMP**. Aqui são definidos os valores de velocidade e RPM (rotações por minuto) do carro. Estes valores são utilizados para definir forças que influenciam no carro.
   - **Troca de Marcha**. A troca de marcha limita a velocidade de cada carro de acordo com o RPM, diminuindo a aceleração a cada marcha avançada. Uma vez que a ultima marcha é atingida, o carro alcança sua velocidade máxima. A marcha ré verifica se o carro está andando para trás, caso essa condição seja alcançada, a marcha é trocada imediatamente para a ultima, e o carro é impedido de acelerar.
   - **Forças Exercidas no carro**. A primeira funcionalidade desse segmento é definir se  o carro está indo para frente ou para trás. Após isso, é verificado se a aceleração está no mesmo sentido que o carro está indo no momento e, caso não esteja, é aplicado uma força de travagem nas rodas para desacelerar o carro. Após isso, se o carro estiver indo no mesmo sentido que a aceleração, é feita uma equação para calcular a força que será exercida nas rodas.

### Input: Jogador
![Imagem do Script do Jogador]()
- Um carro controlado pelo jogador, naturalmente possui um input definido pelo mesmo. A aceleração e o sentido são definidos pelo `Input` predefinido pela própria engine.
### Input: Máquina
![Imagem do Script da IA]()
- Um carro controlado pela máquina é guiado por "Waypoins" na pista e tem seus inputs definidos por eles. Cada waypoint possui um valor de velocidade armazenado em si, caso a velocidade armazenada no waypoint seja maior que a velocidade atual do carro, a aceleração será positiva, caso o contrario será negativa. Para definir o sentido, é utilizado o método `Clamp` para limitar a diferença da distancia do carro para o waypoint entre -1 e 1.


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