Nessa guia, será apresentado os widgets que vamos utilizar, suas respectivas descrições e parâmetros.

- (1) IconButton  
- (2) Text 
- (3) Image 
- (4) TextButton
- (5) BottomNavegationBar
- (6) Container
- (7) CarouselView
- (8) SingleChildScrollView
- (9) ElevatedButton
- (10) Video
# Widgets 

## IconButton

O IconButton no Flutter é um widget que cria um botão com um ícone. 

```
IconButton(
  icon: Icon(Icons.<icon_name>), // Ícone que será exibido
  onPressed: () { 
    // Ação que será executada ao pressionar o botão
  },
  color: Colors.<cor_desejada>,   // Cor do ícone
  iconSize: 24.0,                // Tamanho do ícone
  tooltip: 'Descrição do botão', // Texto que aparece ao manter o botão pressionado
)
```

## Text 

Esse widget armazena uma sequência de texto simples com uma estilização específica, que pode ser configurada por meio da propriedade "style". O widget será utilizado em todo o aplicativo e conterá textos provenientes de um objeto.

```
Text(
  exemplo.nome, // puxa o texto do atributo nome do objeto exemplo
  textAlign: , // define o alinhamento do texto
  style: TextStyle( // estiliza o texto
    fontFamily: , // define a fonte do texto
    fontSize: , // define o tamanho do texto
    color: , // define a cor do texto
  ),
),
```

## Image 

Esse widget exibe imagens, tanto da internet via URL quanto imagens locais. No aplicativo, ele será responsável por carregar imagens locais e estará presente em toda a aplicação.

```
Image.asset(
  exemplo.img, // caminho do local da imagem, neste caso está pegando pelo atributo do objeto
  width: , // define a largura
  height: , // define a altura da imagem
),
```

## TextButton
```
TextButton( // Cria um botão de texto interativo
  onPressed: () => Navigator.push( // Define a ação ao pressionar o botão, que é navegar para uma nova página
    context, // Passa o contexto atual necessário para o Navigator
    MaterialPageRoute( // Cria uma rota para a nova página com uma transição material
      builder: (context) => const BioPag(), // Especifica que o destino é a página BioPag e a torna constante
      settings: RouteSettings( // Define configurações adicionais da rota
        arguments: yAmano // Passa o objeto yAmano como argumento para a nova página
      ),
    ),
  ),
  child: Text( // Define o conteúdo do botão como um texto
    yAmano.nome.toUpperCase(), // Mostra o nome de yAmano em letras maiúsculas
    style: const TextStyle( // Define o estilo do texto
      color: Colors.black, // Define a cor do texto como preto
      fontFamily: 'FinalFantasy', // Define a "família" de fonte como 'FinalFantasy'
      fontSize: 55, // Define o tamanho da fonte como 55
    ),
    textAlign: TextAlign.center, // Centraliza o texto dentro do botão
  ),
),

```
## BottomNavigationBar

Esse widget fica na parte inferior da tela e é responsável pela navegação. Na aplicação, a BottomNavigationBar é o principal meio de navegação entre as telas, mostrando o nome e ícones utilizados, ele terá um gradiente em dourado e seguindo para tons mais escuros na mesma paleta.

```
bottomNavigationBar: Stack( // faz com que a BottomNavigationBar possa ter o fundo como gradiente e que os itens apareçam na frente
  children: [
    Container(
      decoration: const BoxDecoration(
        gradient: LinearGradient(
          begin: , // define o início do gradiente
          end: , // define o fim do gradiente
          colors: [
            // define as cores do gradiente
          ],
        ),
      ),
            ),
            height: // define altura do container para ser a mesma da BottomNavigationBar
          ),
    BottomNavigationBar(
      backgroundColor: , // define a cor de fundo 
      elevation: , // define a elevação
      type: , // define o tipo da BottomNavigationBar
      fixedColor: , // define a cor do item selecionado
      unselectedItemColor: , // define a cor dos itens não selecionados
      currentIndex: , // define o index/opçao atual
      onTap: (){}, // define qual ação será feita quando clicar no item
      items: const [ // itens da BottomNavigationBar
        BottomNavigationBarItem(
          icon: // define o ícone
          label: // define a "etiqueta"/o nome do item
        ),
      ], 
    ),
  ]
),
```

## Container 

É um widget altamente flexível que pode ser usado para criar layouts complexos. Ele é frequentemente utilizado para adicionar padding, margens, bordas, cor de fundo.

```
Container(
  height: , // define a altura do contêiner
  width: , // define a largura do contêiner
  decoration: BoxDecoration( // estiliza o contêiner
    color: , // define a cor de fundo
    borderRadius: BorderRadius.circular(10), // define as bordas arredondadas
  ),
  child: Center( // centraliza o filho dentro do contêiner
    child: Text(exemplo.texto), // texto dentro do contêiner
  ),
),
```

## CarouselView

O CarouselView é um widget que exibe uma série de itens em um formato de carrossel, permitindo que os usuários deslizem horizontalmente entre eles. Seu objetivo é mostrar imagens ou textos de forma interativa.

```
CarouselSlider(
  items: [ // lista de itens a serem exibidos
    Image.asset(exemplo.img), // imagem do primeiro item
    Image.asset(exemplo.img2), // imagem do segundo item
  ],
  options: CarouselOptions( // opções de configuração do carrossel
    autoPlay: true, // ativa a reprodução automática
    enlargeCenterPage: true, // destaca o item do centro
  ),
),
```
## SingleChildScrollView

É um contêiner único que permite ao usuário rolar a tela para visualizar todo o conteúdo dentro do widget. No aplicativo, a SingleChildScrollView será utilizado em todas as telas que possuem mais informações.

```
SingleChildScrollView(
  child: Column( // permite rolar o conteúdo verticalmente
    children: [ // lista de widgets filhos
      Text(exemplo.titulo), // primeiro item
      Text(exemplo.descricao), // segundo item
      // adicione mais itens aqui
    ],
  ),
),
```

## ElevatedButton

O widget ElevatedButton é usado para criar botões com destaque, como "Enviar", "Salvar" e "Compartilhar". Sua função é permitir que o usuário seja redirecionado para o site oficial do artista. 

```
ElevatedButton(
  onPressed: () { // ação a ser realizada quando o botão for pressionado
    print('Botão pressionado!'); // exemplo de ação
  },
  child: Text(exemplo.botao), // texto exibido no botão
  style: ElevatedButton.styleFrom( // estilo do botão
    primary: , // define a cor de fundo do botão
    onPrimary: , // define a cor do texto no botão
  ),
),
```

## Video 

O widget de vídeo no Flutter é o VideoPlayer, usado para reproduzir vídeos de arquivos locais ou URLs. Ele precisa de um VideoPlayerController, que controla o vídeo (play, pause, etc.). Para funcionar, o vídeo deve ser inicializado com o controlador.

```
late VideoPlayerController _videoPlayerController;

@override
void initState(){
  super.initState();
  _videoPlayerController = VideoPlayerController.asset(
    'video/enduro.mp4'
    )..initialize().then((_){
      setState((){

      });
    });
} //define o estado do vídeo
```