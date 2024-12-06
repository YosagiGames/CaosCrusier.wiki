# Processo de Desenvolvimento e Programação C#

## Corrida
- A classe corrida é responsável por administrar quando a corrida começa e acaba durante o jogo, gerenciando tempo, ultrapassagens mínimas, máximas e atuais.
```
public class Corrida
{
    public int UltrapassagensMin { get; set; }
    public int UltrapassagensMax { get; set; }
    public float Tempo { get; set; }
    private float TempoAtual {  get; set; }
    public float Resultados { get; set; }
    private bool Ganhou {  get; set; }
    private bool FimCorrida {  get; set; }  

    public void ComecarCorrida()
    {
        //inicia a corrida definindo o tempo
        TempoAtual = Tempo;
        FimCorrida = false;
    }

    public void ContarTempo()
    {
        //Enquanto a corrida estiver acontecendo, o tempo decai em 1
        if (!FimCorrida && TempoAtual > 0) 
        { 
            TempoAtual--;
        }
    }
    public bool TerminarCorrida(int ultrapassagem)
    {
        //Verifica se está qualificado a ganhar a corrida
        if(ultrapassagem > UltrapassagensMin  && ultrapassagem < UltrapassagensMax)
        {
            Ganhou = true;
        }
        //Verifica se o jogador vai acabar a corrida imediatamente
        else if (ultrapassagem => UltrapassagensMax)
        {
            FimCorrida = true;
        }
        else
        {
            Ganhou = false;
        }
        //termina a corrida se o tempo acabar
        if(TempoAtual <= 0)
        {
            FimCorrida = true;
        }

        return FimCorrida;
    }
    public void VerResultados(int ultrapassagem)
    {
        if (Ganhou) 
        {
            //Recompensa o jogador com uma pontuação quanto menor o tempo e quanto mais ultrapassagens
            Resultados = (TempoMax - TempoAtual / 2) * Ultrapassagem / (UltrapassagensMax + 1) - Ultrapassagem;
        }
    }
}
```
## Movimentação dos Personagens
- Todos os carros, tanto os controlados pelo jogador quanto pela máquina, utilizam o mesmo comportamento para sua movimentação. Os carros são divididos por diferentes níveis de velocidade, que mudam sua aceleração escalar e velocidade máxima.
### Lógica geral
```
public void DefirValores(float lvl, WheelCollider[] rodas, AnimationCurve curve, float[] marchas, Rigidbody rigid)
{
        torqueMax = 2500f + (lvl * 1500f);
        rpmMax = 2000f + (lvl * 500f);
        rpmMin = 500f + (lvl * 300f);
        freio = (torqueMax * 5f) - (2500f * lvl);
        rodasGuias = rodas;
        curva = curve;
        racioMarchas = marchas;
        rb = rigid;
        marchaAtual = 0;
        indoFrente = true;
}
```
- O primeiro método da classe define os principais valores que serão usados para a movimentação do carro. Este é um método que é chamada apenas uma vez, ou seja, só é utilizado quando o carro passa a existir.
- Os valores que determinam as características dos carros são escalonadas de acordo com o nível. Os valores que se alteram em diferentes carros são:
   - **torqueMax**: Determina a força máxima que será imprimida nas rodas dos carros, sendo efetivamente o que faz o carro se mover. A cada nível, essa força é aumentada.
   - **rpmMax**: Determina quantas rotações por minuto são necessárias para que o carro troque de marcha. Essa característica é responsável por delimitar a velocidade máxima de um carro. Quanto maior o nível, mais alto será o valor.
   - **rpmMin**: Semelhante ao rpmMax, o rpmMin determina quantas rotações por minuto são necessárias para que o carro caia uma marcha. Quanto maior o nível, mais alto será o valor.
   - **freio**: É a força imprimida nas rodas para parar seu movimento. Este valor é diretamente ligado ao torqueMax e ao nível.

```
    public void DefinirDirecao(float acel, float senti)
    {
        acc = acel;
        sent = senti;
    }
```
- Este é um método que define a aceleração e o sentido do carro, direções verticais e horizontais respectivamente. Este método é constantemente atualizado.

```
    public void Andar(UnityEngine.Vector3 up, float lvl, UnityEngine.Vector3 forwardR)
    {
        //direção do carro
        for(int i = 0; i < rodasGuias.Length / 2; i++)
        {
            rodasGuias[i].steerAngle = sent * curva.Evaluate(vel) * (1 + (((6f / (lvl + 0.75f)) - 2f) / 6.5f));
        }
        if (sent == 0) {
            for (int i = 0; i < rodasGuias.Length / 2; i++)
            {
                rodasGuias[i].steerAngle = 0;
            }
        }
        


        //velocidade e rpm
        vel = Mathf.Floor(rb.velocity.magnitude * 3.6f);
        rpm = Mathf.Floor(vel * racioMarchas[marchaAtual] * 5f);


        //troca de marcha
        if (!indoFrente) 
        {
            //marcha ré
            marchaAtual = 4;
            rpmMax = 1000 + (lvl * 50);
            rpmMin = 160 + (lvl * 100);
        }
        else
        {
            rpmMax = 2750f + (lvl * 450f);
            rpmMin = 480f + (lvl * 300f);
        }
        if(rpm > rpmMax && indoFrente)
        {
            marchaAtual++;
            if(marchaAtual == racioMarchas.Length)
            {
                marchaAtual--;
            }
        }
        if(rpm < rpmMin && indoFrente)
        {
            marchaAtual--;
            if(marchaAtual <  0){
                marchaAtual = 0;
            }
        }


        //define se o carro está indo para frente
        if (acc < 0f && vel == 0)
        {
            indoFrente = false;
        }
        else if (acc > 0f && vel == 0)
        {
            indoFrente = true;
        }


        carForca = forwardR * ((torqueMax / (marchaAtual + 1)) + (torqueMax / 1.25f));

        if ((indoFrente && acc < 0) || (!indoFrente && acc > 0)) //freio
        {
            for (int i = 0; i < rodasGuias.Length; i++)
            {
                rodasGuias[i].brakeTorque = freio / 1.5f; //freio do carro
            }
            rb.AddTorque((up * (freio / 5) * vel / 45f) * sent);
            acc = 0;
        }
        else
        {
            for (int i = 0; i < rodasGuias.Length; i++)
            {
                rodasGuias[i].brakeTorque = 0; //Libera as rodas para rodarem novamente
            }
        }

        for (int i = 0; i < rodasGuias.Length / 2; i++)
        {  
            if((rpm > rpmMax && marchaAtual == 4) || acc == 0)
            {
                rodasGuias[i].motorTorque = 0;
            }
            else
            {
                rodasGuias[i].motorTorque = Mathf.Floor(carForca.magnitude * acc);
            }
        }     
    }
```
- Este é o método que efetivamente move o carro, funcionando em diversas partes.
   - **Direção do Carro**. Nesse segmento do método, é definida a angulação das rodas para guiar os carros. Para auxiliar essa rotação, é utilizado uma força externa para girar o carro para o sentido correto.
   - **Velocidade e RPM**. Aqui são definidos os valores de velocidade e RPM (rotações por minuto) do carro. Estes valores são utilizados para definir forças que influenciam o carro.
   - **Troca de Marcha**. A troca de marcha limita a velocidade de cada carro de acordo com o RPM, diminuindo a aceleração a cada marcha avançada. Uma vez que a última marcha é atingida, o carro alcança sua velocidade máxima. A marcha ré verifica se o carro está andando para trás, caso essa condição seja alcançada, a marcha é trocada imediatamente para a última, e o carro é impedido de acelerar.
   - **Forças Exercidas no carro**. A primeira funcionalidade desse segmento é definir se  o carro está indo para frente ou para trás. Após isso, é verificado se a aceleração está no mesmo sentido que o carro está indo no momento e, caso não esteja, é aplicado uma força de travagem nas rodas para desacelerar o carro. Após isso, se o carro estiver indo no mesmo sentido que a aceleração, é feita uma equação para calcular a força que será exercida nas rodas.

### Input: Jogador
```
public class CarroJogador : MonoBehaviour
{
    CarroBehavior car = new();

    public GameObject carro;
    public AnimationCurve curva;
    public WheelCollider[] rodas;
    public float[] marchas;

    public float lvlVel;
    private float acc;
    private float sent;



    int pontuacao;

    Rigidbody rb;


    public Transform centro;
    void Start()
    {
        rb = carro.GetComponent<Rigidbody>();
        rb.centerOfMass = centro.localPosition; 
        acc = 0;
        sent = 0;
        car.DefirValores(lvlVel, rodas, curva, marchas, rb);
        for (int i = 0; i < rodas.Length; i++)
        {
            rodas[i].ConfigureVehicleSubsteps(5, 12, 15); //Configurando as rodas
        }
    }

    void Update()
    {
        //Definindo da direção dos carros
        sent = Input.GetAxis("Horizontal");
        acc = Input.GetAxis("Vertical");
    }
    void FixedUpdate() 
    {
        //Chamada dos métodos da classe do carro
        car.DefinirDirecao(acc, sent);
        car.Andar(transform.up, lvlVel, rodas[0].transform.forward);
    }

    private void LateUpdate()
    {
        //Chamada da função para verificar ultrapassagens 
        lancar(rodas[0].transform.position, rodas[2].transform.position, rodas[0].transform.right);
        lancar(rodas[1].transform.position, rodas[3].transform.position, -rodas[1].transform.right);
    }


    //verificação de ultrapassagem
    Ray ray;
    RaycastHit[] idFrente;

    Ray ray2;
    RaycastHit[] hits2;

    Ray ray3;
    RaycastHit[] idTras;


    bool id1;
    bool id2;

    GameObject carroOponente;

    public void lancar(Vector3 origin, Vector3 origin2,Vector3 sent)
    {
        ray3 = new Ray(origin, sent);
        ray2 = new Ray((origin + origin2) / 2, sent);
        ray = new Ray(origin2, sent);

        idFrente = Physics.RaycastAll(ray, 45f * sent.magnitude);
        idTras = Physics.RaycastAll(ray3, 45f * sent.magnitude);

        
        //primeira verificação
        for (int i = 0; i < idFrente.Length; i++) {
            if (!idFrente[i].collider.gameObject.transform.parent.CompareTag("Mapa")) //verifica se não é um elemento do mapa
            {
                carroOponente = idFrente[i].collider.gameObject.transform.parent.parent.gameObject; //adiciona o componente principal do colisor de um carro
                if (carroOponente.CompareTag("Carro")) //verifica se o elemento é um carro
                {
                    id1 = true; //a identificação 1 se torna real
                    hits2 = Physics.RaycastAll(ray2, 45f * sent.magnitude);

                    if (hits2[i].collider.transform.parent.parent.gameObject.CompareTag("Carro")) //verifica se o componente principal do colisor é um carro
                    {
                        id2 = true; //segunda verificação se torna real
                    }
                }
            }
        }

        if (!id1) //caso esteja sendo ultrapassado
        {
            for (int i = 0; i < idTras.Length; i++)
            {
                if (!idTras[i].collider.gameObject.transform.parent.CompareTag("Mapa"))
                {
                    carroOponente = idTras[i].collider.gameObject.transform.parent.parent.gameObject;

                    if (carroOponente.CompareTag("Carro"))
                    {
                        hits2 = Physics.RaycastAll(ray2, 45f * sent.magnitude);
                        if (hits2[i].collider.transform.parent.parent.gameObject.CompareTag("Carro"))
                        {
                            id2 = true;
                        }
                    }
                }
            }
        }
        //se o carro oponente saiu do lado do carr
        if (id2 && idFrente.Length < hits2.Length) {
            if (id1) //caso o jogador tenha ultrapassado
            {
                carroOponente.GetComponent<CarroIA>().passado = true;
                id1 = false;
                id2 = false;
                hits2 = null;
            }
            else //caso o jogador seja passado
            {
                carroOponente.GetComponent<CarroIA>().passado = false;
                id1 = false;
                id2 = false;
                hits2 = null;
            }
        }
    }
}

```
- Um carro controlado pelo jogador, naturalmente possui um input definido pelo mesmo. A aceleração e o sentido são definidos pelo `Input` predefinido pela própria engine do Unity.
- O sistema de ultrapassagem funciona com base em Raycast. É criado um raio que parte das rodas para as laterais, cobrindo a largura da pista. Toda vez que um carro é identificado, ocorrem diversas verificações para determinar se o carro foi ultrapassado ou se o jogador foi deixado para trás. Essa verificação ocorre para todos os carros que forem identificados no Raycast, através do método ``RaycastAll``. Para verificar se um carro já foi ultrapassado, a variável boolean interna dos carros IA se torna real caso o jogador ultrapasse e caso o oposto aconteça ela se tornará falsa.
### Input: Máquina
```
public class CarroIA : MonoBehaviour
{
    CarroBehavior mov = new CarroBehavior();
    CarroJogador jogador;
    
    Rigidbody rb;
    Caminho[] rotas; //caminhos que os carros vão tomar na cena
    float vel;

    public string rota; //qual rota o carro vai tomar
    public int atual; //posição atual na rota
    public GameObject carro;
    public AnimationCurve curva;
    public WheelCollider[] rodas;
    public int lvl;
    public float[] marchas;

    public Transform centro;
    float acc;
    public float sent;

    public bool passado = false;
    bool darPonto = true;

    
    void Start()
    {
        jogador = GameObject.Find("player").GetComponentInChildren<CarroJogador>();
        rb = carro.GetComponent<Rigidbody>();
        rb.centerOfMass = centro.localPosition;
        GameObject parentWaypoint = GameObject.Find($"Caminho-{rota}"); //Acha a rota na cena para seguir
        rotas = parentWaypoint.GetComponentsInChildren<Caminho>(); //"Caminho" guarda os valores de velocidade para o carro seguir
        mov.DefirValores(lvl, rodas,curva, marchas, rb);
        for (int i = 0; i < rodas.Length; i++)
        {
            rodas[i].ConfigureVehicleSubsteps(5, 12, 15); //configurando as rodas
        }
    }

    void FixedUpdate() {
        vel = rb.velocity.magnitude * 3.6f;
        //Direção do carro
        if (rotas[atual].velRecomendada * 3.6f > vel)
        {
            acc = 1f;
        }
        else
        {
            acc = -1f;
        }

        Vector3 dir = transform.InverseTransformPoint(new Vector3(rotas[atual].transform.position.x, transform.position.y, rotas[atual].transform.position.z));
        sent = Mathf.Clamp((dir.x / dir.magnitude) * 5f, -1, 1);

        if (Vector3.Distance(transform.position, rotas[atual].transform.position) < 10f)
        {
            atual++;
            if(atual == rotas.Length)
            {
                atual = 0;
            }
        }
        mov.DefinirDirecao(acc, sent);
        mov.Andar(transform.up, lvl, rodas[1].transform.forward);

        //Se o carro for passado e for apto a dar pontos
        if (passado == darPonto) {
            if (darPonto) {
                jogador.ultrapassagens++; //ganha ultrapassagem se puder
            }
            else
            {
                jogador.ultrapassagens--; //perde ultrapassagem se não
            }
            darPonto = !darPonto; //perde ou ganha novamente a capacidade de dar pontos
        }

        if (passado) //destroi o carro uma vez que tome certa distancia do jogador ao ser passado
        {
            if (Vector3.Distance(transform.position, jogador.transform.position) > 20f ) { 
                Destroy(carro);
                Debug.Log("ponto");
            }
        }
    }
}
```
- Um carro controlado pela máquina é guiado por "Waypoints" na pista e tem seus inputs definidos por eles. Cada waypoint possui um valor de velocidade armazenado em si, caso a velocidade armazenada no waypoint seja maior que a velocidade atual do carro, a aceleração será positiva, caso o contrario será negativa. Para definir o sentido, é utilizado o método `Clamp` para limitar a diferença da distância do carro para o waypoint entre -1 e 1.


## Script Câmera 
- Cada carro controlado pelo jogador possui uma câmera dinâmica atrelada a si. A câmera é programada para que acompanhe o carro e siga seus movimentos, para aumentar a imersão durante o jogo.

```
public class CarCam : MonoBehaviour
{
    Transform rootNode;
    Transform carCam;
    Transform car;
    Rigidbody carPhysics;

    public float rotationThreshold = 1f;
    
    public float cameraStickiness = 10.0f;

    public float cameraRotationSpeed = 5.0f;

    public float cameraH;

    void Awake()
    {
        carCam = Camera.main.GetComponent<Transform>();
        rootNode = GetComponent<Transform>();
        car = rootNode.parent.GetComponent<Transform>();
        carPhysics = car.GetComponent<Rigidbody>();
    }

    void Start()
    {
        // Detach the camera so that it can move freely on its own.
        rootNode.parent = null;
    }

    void FixedUpdate()
    {
        Quaternion look;

        rootNode.position = Vector3.Lerp(rootNode.position, new Vector3(car.position.x, car.position.y + cameraH, car.position.z), cameraStickiness * Time.fixedDeltaTime);

        if (carPhysics.velocity.magnitude < rotationThreshold)
        {
            look = Quaternion.LookRotation(car.forward);
        }
        else
        {
            look = Quaternion.LookRotation(carPhysics.velocity.normalized);
        }
        
        look = Quaternion.Slerp(rootNode.rotation, look, cameraRotationSpeed * Time.fixedDeltaTime);                
        rootNode.rotation = look;
    }
}
```
- A função `Lerp` é utilizada para gerar um "atraso" na câmera do jogador, permitindo que a câmera vá tomando uma distância cada vez maior quanto mais rápido o carro se move, ajudando na sensação de velocidade.

- Esta é uma lógica simples que muda o sentido em que a câmera olha para o jogador dependendo da direção que o carro está se movendo. A câmera verifica se a velocidade vetorial do carro é maior que o valor de tolerância para a mudança de direção, quando a condição é atingida, a câmera é rotacionada para uma nova posição.

## Fatores Dificuldades das Pistas

### Sol
```
public class Clarao : MonoBehaviour
{
    private Image img;
    void Start()
    {
        img = GameObject.FindGameObjectWithTag("flash").GetComponent<Image>();
        StartCoroutine(Flash());
    }

    public IEnumerator Flash()
    {
        yield return new WaitForSeconds(4f);

        img.color = new Vector4(1,1,1,1);
        Debug.Log("Bang");
        float dissipar = 1f;
        float mod = 0.01f;
        float espera = 0f;

        for (int i = 0; img.color.a > 0; i++) {
            img.color = new Vector4(1, 1, 1, dissipar);
            dissipar -= 0.025f;
            mod = mod * 1.5f;
            espera = 0.5f - mod;
            if (espera < 0.1f) {
                espera = 0.1f;
            }
            if (dissipar < 0f) { 
                Destroy(gameObject);
            }
            yield return new WaitForSeconds(espera);
        }
    }
}
```
- Ao se passar um tempo determinado, é instanciado um pequeno objeto com um EInumerator de tempo interno. Dado o tempo certo, o objeto é destruído e a tela fica branca, simulando um clarão. O efeito é criado aumentando o alfa de uma imagem branca em um canvas, diminuindo de pouco em pouco para voltar a deixar a tela visível.

### Neblina/Fumaça
```
public class Nevoa : MonoBehaviour
{
    public float velocidade;
    public float demora;
    public float duracao;
    public Color cor;
    float cooldown;
    bool avanco = false;

    void Start()
    {
        RenderSettings.fog = false;
        RenderSettings.fogColor = cor;
        cooldown = demora;
    }

    void FixedUpdate()
    {
        if(cooldown > 0f)
        {
            cooldown -= Time.deltaTime;
        }

        if (cooldown < 0f && RenderSettings.fogDensity <= 0f) {
            avanco = true;
            RenderSettings.fog = true;
        }


        if (RenderSettings.fogDensity > 0.09f) {
            avanco = false;
        }
    }

    private void Update()
    {
        if (avanco)
        {
           RenderSettings.fogDensity += Time.deltaTime / velocidade;
        }
        else if(!avanco && cooldown <= 0f)
        {
           RenderSettings.fogDensity -= Time.deltaTime / velocidade;
            if (RenderSettings.fogDensity < 0f) 
            {
                cooldown = demora;
            }
        }
    }

}
```
- Ao se passar um determinado tempo, a neblina começa a tomar conta da tela, limitando a visão do jogador. O efeito é feito ativando o `Fog` da cena e aumentando sua intensidade até um valor definido, invertendo seu avanço até 0 novamente.

### Vento
```
public class Vento : MonoBehaviour
{
    public float forca;
    float mod;
    GameObject carro;
    private void OnTriggerEnter(Collider other)
    {
        mod = Random.Range(1f, 1.5f);
    }

    private void OnTriggerStay(Collider other)
    {
        if (other.transform.parent.parent.CompareTag("Carro")){
            carro = other.transform.parent.parent.gameObject;
            Debug.Log("Força aplicada: " + forca * mod);
            carro.GetComponent<Rigidbody>().AddForce((transform.right - transform.up) * forca * mod, ForceMode.Impulse);
        }
    }
}
```
- Quando um carro entra no trigger de vento, é submetido a uma força externa que o empurra para as laterais da pista e atrapalha sua direção. A força utilizada cada vez que se entra muda aleatoriamente dentro de um intervalo determinado.

### Pista Molhada
```
public class PistaMolhada : MonoBehaviour
{
    public WheelCollider RodaRua;
    public WheelCollider RodaEscorrega;

    private GameObject Carro;

    private void OnTriggerEnter(Collider other)
    {
        Carro = other.gameObject.transform.parent.parent.gameObject;
        for(int i = 0; i <  Carro.transform.Find("pneus").childCount; i++)
        {
            //Muda os valores dos Pneus
            Carro.transform.Find("pneus").GetChild(i).GetComponent<WheelCollider>().sidewaysFriction = RodaEscorrega.sidewaysFriction;
        }
    }
    private void OnTriggerExit(Collider other)
    {
        Carro = other.gameObject.transform.parent.parent.gameObject;
        for (int i = 0; i < Carro.transform.Find("pneus").childCount; i++)
        {
            //Retorna os valores dos Pneus
            Carro.transform.Find("pneus").GetChild(i).GetComponent<WheelCollider>().sidewaysFriction = RodaRua.sidewaysFriction;
        }
    }
}
```
- Para simular a pista molhada, toda vez que um carro entra no colisão, os valores de física de suas rodas são alterados para que ele deslize com facilidade, simulando assim uma pista escorregadia.

## Habilidade dos Personagens
- 4(quatro) dos 6(seis) carros possuem habilidades únicas atreladas a si, com os dois excedentes sendo variações de valores de um carro mais rápido e instável e um carro mais lento e estável.
### E.V.A.
```
public class EVA : MonoBehaviour
{
    public GameObject carro;

    Rigidbody rb;
    Slider barra;
    float vapor = 5f;
    float cooldown = 10f;

    void Start()
    {
        rb = carro.GetComponent<Rigidbody>();
        barra = GameObject.Find("barra").GetComponent<Slider>();
        barra.maxValue = 5;
    }
    private void FixedUpdate()
    {
        barra.value = vapor;
    }
    void Update()
    {
        if(Input.GetKey(KeyCode.E) && vapor > 0)
        {
            rb.AddForce(transform.forward * 65f, ForceMode.Impulse);
            vapor -= Time.deltaTime;
            cooldown = 10f;
        }
        cooldown -= Time.deltaTime;
        if(cooldown < 0)
        {
            cooldown = 0;
        }
        if(vapor != 10f && cooldown <= 0)
        {
            vapor += Time.deltaTime / 2f;
            if(vapor > 5f){
                vapor = 5f;
            }
        }
    }
}
```
- E.V.A. usa um valor interno de combustível para se impulsionar para frente. O valor de combustível (vapor) é diminuído a cada segundo quando se aperta o botão definido. Após alguns segundos de inatividade, o combustível começa a se auto preencher.
- O Slider "barra" é um indicativo visual da interface que apresenta quanto o carro ainda possui em seu combustível.

### Raptor
```
public class Raptor : MonoBehaviour
{
    public GameObject carro;

    Rigidbody rb;
    RaycastHit Hit;
    Slider barra;

    float cooldown = 0;
    float hp = 100f;

    float fImpacto;
    public Animator animator;
    void Start()
    {
        rb = carro.GetComponent<Rigidbody>();
        barra = GameObject.Find("barra").GetComponent<Slider>();
        barra.maxValue = 100;
    }
    void FixedUpdate() {
        barra.value = hp
        //Limita para que o cooldown não passe de 0
        if(cooldown <= 0)
        {
            animator.SetBool("Batida", false);
            cooldown = 0;
        }
        //Limita o HP a 100
        if(hp > 100f)
        {
            hp = 100f;
        }
    }
    void Update()
    {
        fImpacto = 40f;
        cooldown -= Time.deltaTime;
        if(cooldown <= 0){
            hp += Time.deltaTime * 2.5f;
        }
    }
    void OnCollisionEnter(Collision other)
    {
       if(other.gameObject.CompareTag("Carro"))
       {
            animator.SetBool("Batida", true);
            float sent;
            if(hp >= 25.5f)
            {
                Rigidbody rbAlvo = other.gameObject.GetComponent<Rigidbody>();

                if(other.gameObject.transform.position.x > transform.position.x)
                {
                    sent = 1f;
                }
                else
                {
                    sent = -1f;
                }

                rbAlvo.AddForce(other.gameObject.transform.right * fImpacto * rbAlvo.Mass *  sent, ForceMode.Impulse);

                cooldown = 5f;
                hp -= 25.5f;
                rb.AddForce(transform.forward * fImpacto);
            }
            else
            {
                rb.AddForce(-transform.up * fImpacto * 6);
            }
       }
    }
}

```
- Raptor possui uma barra de vida que é desgastada quando é colidida com outro carro. Ao colidir, Raptor ganha um impulso de velocidade de acordo com sua força. Caso tente colidir com um carro e não possua pontos de vida o bastante, Raptor terá uma penalidade em seu movimento. Os pontos de vida se regeneram após alguns segundos de inatividade.
- Toda vez que o Raptor colide com outro carro, ele começa a executar sua animação de sua cauda, e somente cessando a animação ao fim de seu cooldown. O Slider "barra", mostra o quanto de HP o carro tem disponível.

### Apophis
```
public class Apophis : MonoBehaviour
{
    public GameObject eu;
    public GameObject rampa;
    Rigidbody rb;
    Collision colisorFrente;
    float cooldown = 8f;
    barra = GameObject.Find("barra").GetComponent<Slider>();
    barra.maxValue = 8;
    void Start(){
        rb = eu.GetComponent<Rigidbody>();
    }
    void FixedUpdate() 
    {
        cooldown -= Time.deltaTime;
        barra.Value = 8 - cooldown; //faz com que a barra seja preenchida quanto mais o cooldown avança
        if(cooldown <= 0){
            cooldown = 0;
            animator.SetBool("Desativando", false); //ativa a animação de ativação
        }
        
    }
    void OnCollisionEnter(Collision collision) 
    {
        if(collision.contacts[0].thisCollider.name == rampa.name && collision.gameObject.CompareTag("Carro") && cooldown <= 0f)
        {
            animator.SetBool("Desativando, true); //Ativa a animação de desativação

            Rigidbody rbAlvo = collision.gameObject.GetComponent<Rigidbody>();
            rbAlvo.mass = 600f; //diminui a massa do alvo
            rbAlvo.AddForce((-transform.forward * (rb.mass * Mathf.Pow(rb.velocity.magnitude * 3.6f, 2) / 2) + (rbAlvo.mass / 2f * transform.up)));
            rb.AddForce((transform.forward * rbAlvo.mass) + (-transform.up * rbAlvo.mass));
            cooldown = 8f;
            collision.gameObject.GetComponent<CarroIA>().passado = true; //ultrapassa o alvo
        }
    }
}
```
- Apophis funciona com base em seus colisores. Quando um carro colide com o colisor de sua rampa, é aplicada uma força direta ao carro alvo, o lançando para cima. Apophis ganha um aumento momentâneo de velocidade e só pode lançar carros após um determinado tempo.
- Quando Apophis ativa sua habilidade, sua animação faz com que a cobra se curve, impossibilitando que sua habilidade ative. O Slider "barra" informa quando o jogador pode ativar a habilidade novamente, também indicado pela animação da cobra se levantando.

### Caçador
```
public class Cacador : MonoBehaviour
{
    public GameObject carro;
    Rigidbody rb;
    public AnimationCurve impulso;

    barra = GameObject.Find("barra").GetComponent<Slider>();
    barra.maxValue = 45;

    float velAcumulada = 0; 
    bool noVacuo = false;

    void Start()
    {
        rb = carro.GetComponent<Rigidbody>();
    }

    void FixedUpdate()
    {
        barra.value = velAcumulada;
        if (Physics.Raycast(transform.position, transform.forward, out RaycastHit hit, 20f))
        {
            if(hit.collider.gameObject.transform.parent.parent.CompareTag("Carro")) 
            {
                noVacuo = true;
                velAcumulada += Time.deltaTime * 4.5f;
                if (velAcumulada > 45f) 
                {
                    velAcumulada = 45f;
                }
            }
        }
        else
        {
            noVacuo = false;
        }

        if (!noVacuo)
        {
            if (velAcumulada > 0)
            {
                rb.AddForce(transform.forward * impulso.Evaluate(velAcumulada), ForceMode.Acceleration);
                velAcumulada -= Time.deltaTime * 4.5f;
                if (velAcumulada < 0f)
                {
                    velAcumulada = 0f;
                }
            }
        }
    }
}
```
- O caçador identifica se existe um carro em sua frente, quando isso ocorrer, é acumulado um valor de velocidade interna. Após sair de trás de um carro, o valor de velocidade é descarregado por partes. O caçador não possui um tempo de espera para poder ativar sua habilidade.

## Extras
### Status dos Carros
- Os Status dos carros são mostrados através de 2 sliders inversamente proporcionais. São apresentados os potenciais de velocidade e controle de cada carro automaticamente.
```
public class carroStatus(){
   Slider velocidade;
   Slider controle;
   float acc;
   float ctrl;
   
   GameObject adm;
   void Start(){
      //busca as barras
      velocidade = GameObject.Find("velocidade").GetComponent<Slider>();
      controle = GameObject.Find("controle").GetComponent<Slider>();
   }
   void update(){
      adm = GameObject.Find("Scripts");

      //conseguindo os valores dos carros e definindo nas barras
      acc = adm.GetComponent<TrocarCar>().numC + 1;
      ctrl = 5 - adm.GetComponent<TrocarCar>().numC;

      velocidade.value = acc;
      controle.value = ctrl;
   }
}
```

### Spawn Trigger
```
public class CarroSpawn : MonoBehaviour
{
    [Tooltip("Pontos do mapa onde os carros serão invocados")]
    public Transform[] SpawnPoints;

    [Tooltip("GameObjects dos carros")]
    public GameObject[] Carros;

    [Tooltip("GameObject que vai guardar os carros instanciados")]
    public GameObject IAParent;

    [Tooltip("Qual o Waypoint atual para os carros seguirem")]
    public int atual;

    GameObject rotaAtual;
    private float Cooldown;

    private GameObject newCarro;
    private string[] rota = {"a", "b", "c", "d", "e", "f"}; //possíveis rotas para os carros

    

    private void FixedUpdate()
    {
        //para garantir que não sejam invocados carros repetidamente ao se passar no trigger
        if(Cooldown > 0)
        {
            Cooldown -= Time.deltaTime;
        }
    }
    private void OnTriggerEnter(Collider collision)
    {
        Transform parent = collision.gameObject.transform.parent.parent;
        if(parent.parent.name == "player" && Cooldown <= 0)
        {
            Cooldown = 15f;
            for (int i = 0; i < SpawnPoints.Length && IAParent.transform.childCount < 6; i++)
            {
                newCarro = Instantiate(Carros[i], SpawnPoints[i].transform.position,SpawnPoints[i].localRotation, IAParent.transform); //Instancia um novo carro na posição dos Spawn Points definidos
                newCarro.GetComponentInChildren<CarroIA>().atual = atual; //Define o passo atual em sua rota
                newCarro.GetComponentInChildren<CarroIA>().rota = rota[i]; //Define sua rota atual
            }
        }
    }
}   
```
- O SpawnTrigger é utilizado para recolocar os carros na cena. Toda vez que o jogador passa por esse trigger, é invocado um número de carros até que se chegue em um limite.

### Som dos carros
```
public class CarroSom : MonoBehaviour
{
    public float MaxPitch;
    public float MinPitch;

    public AudioSource AudioCarro;
    public Rigidbody Carro;
    void Start()
    {
        Carro = GetComponent<Rigidbody>();
    }

    void Update()
    {
        AudioCarro.pitch = MinPitch + (Carro.velocity.magnitude * 3.6f) / 300;
        if (AudioCarro.pitch > MaxPitch)
        {
            AudioCarro.pitch = MaxPitch;
        }
    }
}
```
- O som dos carros é tocado através de um componente `Audio Source`, tendo seu tom mudado em função de sua velocidade pelo script. O tom possui um valor mínimo e máximo que possa alcançar durante a corrida.

## Cenário
- Classe cenário é usada para gerenciar a cena com a fase selecionada e carro escolhido pelo jogador.

```
public class Cenario
{

    

    public GameObject[] carros { get; set; }
    public GameObject[] iconCarros { get; set; }
    public GameObject[] cena { get; set; }



    public void GerarCarro(int numCarros)
    {
        for (int i = 0; i < carros.Length; i++)
        {
            if (i == numCarros)
            {
                carros[i].SetActive(true);
                iconCarros[i].SetActive(true);
            }
            else
            {
                carros[i].SetActive(false);
                iconCarros[i].SetActive(false);
            }
        }

    }
    public void GerarCenario(int numCena)
    {

        for (int i = 0; i < cena.Length; i++)
        {
            if (i == numCena)
            {

                cena[i].SetActive(true);

            }
            else
            {
                cena[i].SetActive(false);

            }
        }
    }

}
```

## CicloDoDia
- Script usado no gerenciamento do ciclo do dia no jogo, calculando um tempo a partir de uma determinada duração definida. A partir disso ele vai girar a luz direcional da cena no ângulo X e modificar sua intensidade a partir de sua rotação.

```
public class CicloDoDIa : MonoBehaviour
{
    public Transform LuzDia;
    [SerializeField] private int duracao;

    public Light forca;
    private float segundos;
    private float multi;

    public float direcaoSolY;
    public float anguloSolZ;
    
    float MomentoDiaX;
    // Start is called before the first frame update
    void Start()
    {
  // calcula uma duração em segundos com base no tempo definido
        multi = 86400 / duracao;

    }

    // Update is called once per frame
    void Update()
    {
  // aumenta o tempo com base na duração multiplicada acima

        segundos += Time.deltaTime * multi;

        if(segundos >= 86400) {
            segundos = 0;
        }

        
        PassarDia();
    }

    private void PassarDia()
    {

        // Gira a Luz direcionnal da fase com base na nos valores dados acima
         MomentoDiaX = Mathf.Lerp(-90,270, segundos / 86400);
        LuzDia.rotation = Quaternion.Euler(MomentoDiaX,direcaoSolY,anguloSolZ);

 // Verifica o momento do dia para definir um valor para a  intensidade da luz 
        if(MomentoDiaX >= 195)
        {

            forca.intensity = 0.0f;
           
        } 
       else if(MomentoDiaX >= -19)
        {
            forca.intensity = 1.5f;
        }
    }
}
```

## RodaVirar
- É o Script usado para virar visualmente os pneus e rodas do carro a partir da direção do colisor de roda do carro.

```
public class RodaVirar : MonoBehaviour
{

    CarroJogador joga = new CarroJogador();
    public Transform[] pneu;



    public WheelCollider[] rodas;
    void Start()
    {

       joga.rodas = rodas;
      
    }

    // Update is called once per frame
    void Update()
    {

    // Identifica a roda e pneu correspondente ao colisor
        for (int i = 0; i < rodas.Length; i++)
        {
            Quaternion quat;
            Vector3 pos;
            rodas[i].GetWorldPose(out pos, out quat);
            pneu[i].rotation = quat;

        }

    }
}
```

## SliderConfig
- É o Script da configuração dos sliders na configuração, o valor do slider é passado para a variável e assim é modificado,. O mesmo guarda a informação para as outras fases assim mantendo-se sempre alterável em qualquer momento do jogo.

```
public class SliderConfig : MonoBehaviour
{
    public Slider audioJogo; 
    public Slider brilhoJogo;
    public Slider musicaJogo;

    float musica;
    float volume;
    float brilho = 1f;

    public PostProcessProfile profile;
    public PostProcessLayer layer;

    AutoExposure exposure;

    AudioSource soundTrack;

    void Start()
    {
        // procurando gameobject da soundtrack da fase
        soundTrack = GameObject.Find("SoundTrack").GetComponent<AudioSource>();

        // instanciando os valores que serão alterados do brilho
        profile.TryGetSettings(out exposure);
        AjustarBrilho();

        // mantendo valor do audio do jogo a partir da informação armazenada na maquina;

        volume = PlayerPrefs.GetFloat("audioJogo");

        audioJogo.value  = volume;

        AudioListener.volume = volume;


        // mantendo valor do brilho a partir da informação armazenada na maquina;
        brilho = PlayerPrefs.GetFloat("brilhoJogo");

        brilhoJogo.value = brilho;

        exposure.keyValue.value = brilho;

        // mantendo valor da música a partir da informação armazenada na máquina;
        musica = PlayerPrefs.GetFloat("musicaJogo");

        musicaJogo.value = musica;

        soundTrack.volume = musica;
    }

    // Update is called once per frame
    void Update()
    {
        // definindo valor do slider do volume do jogo
        volume = audioJogo.value;
        // guardando informação na maquina
        PlayerPrefs.SetFloat("audioJogo", volume);

        AudioListener.volume = volume;

        // definindo valor do slider do brilho do jogo
        brilho = brilhoJogo.value;

        PlayerPrefs.SetFloat("brilhoJogo", brilho);
        exposure.keyValue.value = brilho;

        // definindo valor do slider do volume da musica
        musica = musicaJogo.value;

        PlayerPrefs.SetFloat("musicaJogo", musica);

        soundTrack.volume = musica;


    }
    public void AjustarBrilho()
    {
        exposure.keyValue.value = brilho;
       
    }
   

    
}
```
<img width = "550" src="https://github.com/user-attachments/assets/94b991f9-554d-4a82-9846-1a8f4f925f10">


## TelaLoading
- Script da tela de loading. É ativado quando uma ação de mudar de cena é feita, como selecionar um veículo ou uma fase, ele ativa um canvas de Loading e desativa o canvas padrão com as outras informações. Todos os métodos de mudança de cena tem um método de loading antes da mudança de cena que faz com que o canvas de loading apareça enquanto determinada cena é carregada.

```
public class TelaLoading : MonoBehaviour
{
   

    public RectTransform RodaLoad;
    public TMPro.TMP_Text Porcentagem;
    public GameObject CanvasOff;
    public GameObject loadingOn;

    private bool loading;

    public AsyncOperation cena; 

  

    void Start()
    {
        loading = false;
        loadingOn = GameObject.Find("TelaLoading");
        loadingOn.SetActive(false);
        
    }
    void Update()
    { 
// Roda a imagem de pneu enquanto a cena carrega
            RodaLoad.localEulerAngles += new Vector3(0, 0, 75 * Time.deltaTime);

    }


    private void LoadingCenas()
    {
        loading = true;

 // Verifica se o bool de Loading é verdadeiro para ativar o canvas.
        if (loading)
        {


            loadingOn.SetActive(true);
            CanvasOff.SetActive(false);
          
            loading = false;
        }
        else if (!loading)
        {

            loadingOn.SetActive(false);
            CanvasOff.SetActive(true);
        }





        Debug.Log("CARREGOU");
        ;
    }

    private Quaternion Vector2(int v1, int v2, float progress)
    {
        throw new NotImplementedException();
    }
    public void ChamaLoad()
    {
        LoadingCenas();
    }
}
```


## TrocarCar
- É o Script que altera os carros na tela de seleção. É definido um valor que vai aumentando ou diminuindo de acordo com que o jogador vai escolhendo, assim que ele escolhe esse valor é armazenado na máquina para ser usado no momento de identificar o carro escolhido.

```
public class TrocarCar : MonoBehaviour
{
    Cenario Cen = new();

    public GameObject[] Carros;

    Slider velocidade;
    Slider controle;

    public GameObject[] Atributos;


    TelaLoading Load;

    public int numC;
    void Start()
    {
        numC = 0;
        Load = GetComponent<TelaLoading>();

        velocidade = GameObject.Find("velocidade").GetComponent<Slider>();
        controle = GameObject.Find("controle").GetComponent<Slider>();

// define os valores dos atributos para serem alterados
        velocidade.maxValue = 5;
        controle.maxValue = 5;

        
       Cen.iconCarros = Atributos;
        Cen.carros = Carros;

    }

    private void Update()
    {
  // altera os valores dos sliders de atributos dos carros com base em seu nível
        velocidade.value = numC + 1;
        controle.value = 5 - numC;
    }

  

    public void volta()
    {

 // diminui o valor  para mudar o carro exibido
       if(numC > -1)
        {

            numC--;
            Debug.Log("volta");
        }
        
        if (numC < 0)
        {
            numC = 5;
        }
    } 
    public void pass()
    {
  // aumenta o valor  para mudar o carro exibido
       if(numC < 6) { 
        
        numC++;
            Debug.Log("pass");
        }
        if (numC == 6)
        {
            numC = 0;
        }


    }

    public void troc()
    {


        Cen.GerarCarro(numC);
            
        }
    public void selec()
    {
  // salva o valor do carro escolhido e passa para a próxima fase
        PlayerPrefs.SetInt("ContCar", numC);
        Load.ChamaLoad();
        Load.cena = SceneManager.LoadSceneAsync("SeleFase");
    }
}
```
<img width = "550" src="https://github.com/user-attachments/assets/d4adb36f-b5b5-4f2e-b692-d80b33f9fda3">

## TrocarIMG

- É o Script que troca a imagem da fase exibida, funciona como seleção de veículos, temos um valor que se altera de acordo com a fase exibida, quando a fase é escolhida ele verifica esse valor e carrega a fase selecionada.

```
public class TrocarIMG : MonoBehaviour
{
    Cenario Cen = new();

    public GameObject[] fases;

    public GameObject faseAtual;

    public int num;

    TelaLoading Load;

    void Start()
    {
        Load = GetComponent<TelaLoading>();

        num = 0;

        Cen.cena = fases;
      
    }
    public void volt()
    {
// diminui o valor do cenario exibido
        if (num > -1)
        {

            num--;
            Debug.Log("abaixou");
        }
        if (num == -1)
        {
            num = 4;
        }
    }
    public void passar()
    {

// aumenta o valor do cenário exibido
        if (num < 5)
        {

            num++;
            Debug.Log("aumenta");
        }
        if (num == 5)
        {
            num = 0;
        }

    }
    
    public void mudar()
    {
      
        Cen.GerarCenario(num);

       
    }
    public void selecionar()
    {

  //  Verifica o valor da fase e carrega ela logo após.
        if (num == 0) {
            Load.ChamaLoad();
            Load.cena = SceneManager.LoadSceneAsync("ReinoUnido");

     // deixa o tempo da cena em 1, caso seja 0 a cena fica pausada
            Time.timeScale = 1;
        }

        if (num == 1)
        {
            Load.ChamaLoad();
            Load.cena = SceneManager.LoadSceneAsync("Australia");
            Time.timeScale = 1;
        }
        if (num == 2)
        {
            Load.ChamaLoad();
            Load.cena = SceneManager.LoadSceneAsync("Egito");
            Time.timeScale = 1;
        }
        
        if (num == 3)
        {
            Load.ChamaLoad();
            Load.cena = SceneManager.LoadSceneAsync("Japao");
            Time.timeScale = 1;
        } 
        
        if (num == 4)
        {
            Load.ChamaLoad();
            Load.cena = SceneManager.LoadSceneAsync("Brasil");
            Time.timeScale = 1;
        } 
    }
}
```
<img width = "550" src="https://github.com/user-attachments/assets/68a10df1-6d8e-4761-8648-7a785adcbc5f">

## SpawnarCarro
- É o Script que verifica o valor do carro salvo durante a seleção de personagem e aplica em uma lista onde estão os carros a partir do método da classe cenário. O número irá corresponder ao carro escolhido junto de seus ícones de capacetes.
```
public class SpawnarCarro : MonoBehaviour
{
    Cenario Cen = new();
    public GameObject[] carro;
    public GameObject[] iconCar;

    public GameObject CarroJogador;

 
     public int ContCar;
    // Start is called before the first frame update
    void Start()
    {
  // recebe o valor salvo na tela de seleção
        int numC = PlayerPrefs.GetInt("ContCar");
        ContCar = numC;

        Cen.carros =  carro;
        Cen.iconCarros = iconCar;
    }

    // Update is called once per frame
    void Update()
    {
 // instanciando o método da classe Cenário que verifica
        Cen.GerarCarro(ContCar);

        
        
    }
}
```

## ConfiVideo
- É o Script que passa da cena com video de início do jogo para o menu com base no tempo decorrente.

```

public class ConfiVideo : MonoBehaviour
{
    float tempo;
    void Start()
    {
        tempo = 0f;
    }

    // Update is called once per frame
    void Update()
    {
        tempo += Time.deltaTime;

        if(tempo > 14f) 
        {
            SceneManager.LoadScene("Menu");
        }
    }
}
```

## BotoesUI
- É o Script que gerência os botões de todo o jogo, desde o que inicia o jogo ao da tela de configurações. Sendo diversos métodos que são chamados por determinados botões, em sua grande maioria são para ativar alguma tela ou passar para uma cena diferente.

```
public class BotoesIU : MonoBehaviour
{
    TelaLoading Load;
    GameObject tela;
    

    public GameObject confi; 
    public GameObject pause;
    public GameObject credito;
    public GameObject TelaTutorial;
    private bool TutoTela;
    public bool confiTela;
    public bool crediTela;
   

    public int contC;

    private void Start()
    {
        Load = GetComponent<TelaLoading>();
        
  // bool definido com true para manter desativada a tela de configuração e crédito
        confiTela = true;
        crediTela = true;
       
        
    }
    void Update()
    {
       // chama os métodos
        Pause();
        Tutorial();
    }
    public void jogar()
    {

        Load.ChamaLoad();
        Load.cena = SceneManager.LoadSceneAsync("SelePerso" );
    }

    public void sair()
    {
        
        Application.Quit();
    }

    public void config()
    {
  // verifica o bool de configuração para exibir ou fechar a tela de configuração
        if (confiTela)
        {
            confiTela = false;
            confi.SetActive(true);
        }else if (!confiTela) { 
        
        confi.SetActive(false);
            confiTela = true;
        }
                
            
        
        
    }

    public void fechar()
    {
        // fecha a tela de pause e volta o jogo ao normal
        pause.SetActive(false);
        Time.timeScale = 1;
        AudioListener.pause = false;
    }
    
    public void Pause()
    {
 // pausa o jogo após o clique da tela Esc (Escape)
        if (Input.GetKey(KeyCode.Escape))
        {
            if (Time.timeScale == 1)
            {
                AudioListener.pause = true;
                pause.SetActive(true);
                Time.timeScale = 0;
                
            }
        }
    }
    public void creditos()
    {
  // verifica o bool de créditos para exibir ou fechar a tela de configuração
        if (crediTela)
        {
            crediTela = false;
            credito.SetActive(true);
        }
        else if (!crediTela)
        {

            credito.SetActive(false);
            crediTela = true;
        }
    }
    public void menu()
    {
       // volta para o menu reiniciando todos os valores definidos e o do carro escolhido
        Load.ChamaLoad();
        Load.cena =  SceneManager.LoadSceneAsync("Menu");
        int numC = PlayerPrefs.GetInt("ContC");
        contC = 0;
        AudioListener.pause = false;    
        Time.timeScale = 1;
    }
   public void Tutorial()
    {
 // exibe a janela de tutorial ao apertar Tab
        if (Input.GetKey(KeyCode.Tab))
        {
            if (!TutoTela)
            {
                TelaTutorial.SetActive(true);
                TutoTela = true;

            }
            else if (TutoTela)
            {

                TelaTutorial.SetActive(false);
                TutoTela = false;
            }

        }
      
    }
}
```
## Velocimetro
- É o Script do velocímetro do carro onde ele recebe os valores da classe Carro e do script do carro jogador, assim exibindo no canto inferior direito a velocidade e marcha do carro. O ponteiro ele rotaciona no eixo Z de acordo com o aumento do RPM (rotação por minuto).

```
public class Velocimetro : MonoBehaviour
{

  
    public CarroJogador jogador = new CarroJogador();

    public float rpmMaxPont;
   
  
    public float velocidade;
    float rpm;
    int marcha;

    public TMPro.TMP_Text NumMarcha;
    public TMPro.TMP_Text Veloci;

    public float velCar;
    public GameObject carro;

    public Transform pont;
    // Start is called before the first frame update
    void Start()
    {
   
        NumMarcha = GameObject.Find("marcha").GetComponent<TMP_Text>();
        Veloci  = GameObject.Find("velocidade").GetComponent<TMP_Text>();
        pont = GameObject.Find("PONT").transform;
    }
   
    void Update()
    {
   // recebe o rpm para mais a frente usar no calculo do rpm para rotacionar o ponteiro
            rpm = carro.GetComponent<CarroJogador>().Rpm;

   // recebe a marcha atual do carro
            marcha = carro.GetComponent<CarroJogador>().Marcha + 1;

   // identifica a velocidade do carro
            velCar = Mathf.Floor(GetComponent<Rigidbody>().velocity.magnitude * 3.6f);
        
        if (pont != null)
        {
            pont.localEulerAngles = new Vector3(0, 0, Mathf.Lerp(0, (rpm / rpmMaxPont) * (6000 / (2000 + (carro.GetComponent<CarroJogador>().lvlVel * 500))), 3));
            NumMarcha.text = marcha.ToString();
            Veloci.text = velCar.ToString(); 
        }

    }
}
```

## ConfiChuva
- Script que faz a ativação das partículas de chuva e da neblina gerada por ela. A chuva fica ativa com a entrada do jogador no trigger da área de chuva assim a ativando, após sair, a chuva é desativada.

```
public class ConfiChuva : MonoBehaviour
{
    public GameObject chuva;
    float cooldown;
     
   private bool AtChuva;
    void Start()
    {
        chuva.SetActive(false);
        AtChuva = false;
    }

    // Update is called once per frame
    void Update()
    {
  // verificando o valor do cooldown para o diminuir
        if(cooldown > 0)
        {
            cooldown -= Time.deltaTime;
        }
    }
    private void OnTriggerEnter(Collider other)
    {

        Debug.Log(other.gameObject.transform.parent.parent.gameObject.name);
  // Verifica se o carro a entrar no colisor trigger é o veiculo do jogador
        if (other.gameObject.transform.parent.parent.parent.name == "player")  
        {
  // verifica se a chuva esta ativa e o valor do cooldown para poder ser ativo
            if (!AtChuva && cooldown <= 0)
            {
                Debug.Log("passou");
                AtChuva = true;
                chuva.SetActive (true);
                cooldown = 2f;
                RenderSettings.fog = true;
            }


            
        }
    }

    private void OnTriggerExit(Collider other)
    {
        Debug.Log(other.gameObject.transform.parent.parent.gameObject.name);
        if (other.gameObject.transform.parent.parent.parent.name == "player")

            if (AtChuva && cooldown <= 0)
            {

            AtChuva = false;
            chuva.SetActive(false);
            cooldown = 2f;
            RenderSettings.fog = false;

            }

    }
}

```

## SeguirChuva
- É o Script que faz a chuva seguir o carro do player após a ativação. A chuva segue o jogador igualando seus valores X e Z, mantendo o valor Y padrão.

```
public class Seguirchuva : MonoBehaviour
{
    public Transform player;
    void Start()
    {
  // identifica o carro ativo
        player = GameObject.FindGameObjectWithTag("posicao").transform.parent;
    }

   
    void Update()
    {
   // faz com que os valores X e Z da chuva sejam os mesmo do carro.
        transform.position = new Vector3(player.position.x, 20 ,player.position.z);

    }
}
```
## FinalizarCorrida
- É o Script que gerência a corrida, fazendo a cronometragem do tempo, contando ultrapassagens e finalizando a corrida após o jogador alcançar o número máximo de ultrapassagem ou o cronômetro chegar a 0.
```
public class FinalizarCorrida : MonoBehaviour
{
   
    Corrida Cor = new();
    CamFimCorrida CamFim;
    SpawnarCarro Spa;
  

    public TMPro.TMP_Text posicao;
    public TMPro.TMP_Text pontos;
    public TMPro.TMP_Text ultrapassagens;
    public TMPro.TMP_Text tempoFinal;
    public TMPro.TMP_Text tempoAt;
    public TMPro.TMP_Text _conta;

    public GameObject fimTimeLine;
   
    public bool Terminar;

    float transicao;
    public float ResulFinal;
    public int ult;
    public int ultMi;
    public int ultMa;


    public GameObject[] Carros;
    public GameObject   Carro;
    public GameObject TelResultados;
    public GameObject hud;
    void Start()
    {
        _conta = GameObject.Find("Ultrapassagens").GetComponent<TMP_Text>();
        tempoAt = GameObject.Find("Tempo").GetComponent<TMP_Text>();
        tempoFinal = GameObject.Find("tempoRest").GetComponent<TMP_Text>();
        pontos = GameObject.Find("pontuacao").GetComponent<TMP_Text>();
        hud = GameObject.Find("EleHUD");

        TelResultados = GameObject.Find("Resultados");
        TelResultados.SetActive(false);

        Terminar = false;

        Spa = GetComponent<SpawnarCarro>();
        CamFim = GetComponent<CamFimCorrida>();

  // define um tempo a corrida
        Cor.Tempo = 721f;

  // Instancia os valores das variaveis ao script
        Cor.UltrapassagensMax = ultMa;
        Cor.UltrapassagensMin = ultMi;
        Cor.ComecarCorrida();
        InvokeRepeating("IniciaContagem", 1f, 1f);

        fimTimeLine.SetActive(false);

        transicao = 0f;
    }

    // Update is called once per frame
    void Update()
    {
  // Identifica o carro selecionado do player
        for(int i = 0; i< Carros.Length; i++)
        {
            if (i == Spa.ContCar)
            {
                Carro = Carros[i];
            }

        }
        Debug.Log(Cor.VerResultados(ult));

      

        if (_conta != null)
        {
            _conta.text = ult.ToString() + " / " + ultMi.ToString();

        }
        ult = Carro.GetComponent<CarroJogador>().ultrapassagens;
       
        Terminar = Cor.TerminarCorrida(ult);
        AcabarCorrida();

        ResulFinal = Cor.Resultados;
    }

    private void AcabarCorrida()
    {
        
       
        if (Terminar == true)
        {
    // Com a corrida terminada é feita uma transição de câmera e contando um tempo até seu fim
            fimTimeLine.SetActive(true);
            CamFim.AtivarCamFim();
            transicao += Time.deltaTime;

           hud.SetActive(false);
            

            if (transicao >= 5f)
            {
   // Após determinado tempo da transição, a cena pausa e a tela de resultados é exibida com as devidas informações sobre a corrida
                Time.timeScale = 0;
                AudioListener.pause = true;
                TelResultados.SetActive(true);
                pontos.text = Cor.VerResultados(ult).ToString();
                ultrapassagens.text = ult.ToString() + " / " + ultMi.ToString();



             // Verifica se o jogador ganhou ou não
                if (Cor.Ganhou == true)
                {
                    posicao.text = "Vitoria";

                }
                else if (Cor.Ganhou == false)
                {
                    posicao.text = "DERROTADO";
                }
            }

        }
    }
    public void IniciaContagem()
    {
  // Instância o método de contar tempo
        Cor.ContarTempo();

        Contador(Cor.TempoAtual, GetTempo(), GetTempoFinal());
    }
    public TMPro.TMP_Text GetTempo()
    {
        return tempoAt;
    }
    
    public TMPro.TMP_Text GetTempoFinal()
    {
        return tempoFinal;
    }

    private void Contador(float ContaTempo, TMPro.TMP_Text tempo, TMPro.TMP_Text tempoFinal)
    {

        if (ContaTempo < 0f)
        {
            ContaTempo = 0f;
        }

  // Transforma o valor em minutos
        float minutos = Mathf.FloorToInt(ContaTempo / 60);

  // Transforma o valor em segundos
        float segundos = Mathf.FloorToInt(ContaTempo % 60);

  // Define um formato para a exibição do tempo
        tempo.text = string.Format("{0:00}:{1:00}", minutos, segundos);
        tempoFinal.text = string.Format("{0:00}:{1:00}", minutos, segundos);

    }

}
```

## CamFimCorrida
- É o Script que identifica a câmera de finalização do carro ativo.
```
public class CamFimCorrida: MonoBehaviour
{
    int CamNum;
     public GameObject[] carros;

    public GameObject CamCarroAtivo;

    SpawnarCarro Spa;

    private void Start()
    {
        Spa = GetComponent<SpawnarCarro>();

    }
    public void AtivarCamFim()
    {
   
        for (int i = 0; i < carros.Length; i++)
        {
   // Verifica o carro ativado 
            if (i == Spa.ContCar)
            {
   // habilita câmera final do carro ativo 
                CamCarroAtivo = carros[i];
                CamCarroAtivo.SetActive(true);
            }else 
            {
                CamCarroAtivo = carros[i];
                CamCarroAtivo.SetActive(false);
            }

        }
    }
}
```