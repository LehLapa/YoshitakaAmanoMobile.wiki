Nessa guia, será apresentado os widgets que vamos utilizar, suas respectivas descrições e parâmetros.

- (1) Icon  
- (2) Text 
- (3) Image 
- (4) ListView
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

## ListView

O widget ListView cria uma lista rolável, ideal para exibir muitos itens de forma organizada, como textos ou imagens, quando o conteúdo não cabe todo na tela de uma vez.

```
child:ListView.builder(
  itemCount: , // define a quantidade de itens da lista
  shrinkWrap: ,
  padding: , // define o espaçamento da lista
  scrollDirection: , // define a direção da lista
  controller: , // define o controle da lista
  clipBehavior: ,
  itemBuilder: (BuildContext ctx, index){
    return Card( 
      child: ListTile(
        leading: CircleAvatar(backgroundImage: AssetImage(exemplo[index].img),), // define uma imagem para ficar na frente do card
        title: Text(exemplo[index].nome, style: const TextStyle(color: ),), // define o título do item com cor
        subtitle: Text(exemplo[index].descricao.toString(), style: const TextStyle(color: ),), // define o subtítulo do item com cor
        hoverColor: , // muda a cor do item ao passar o mouse por cima
        selectedTileColor: , // define a cor do item selecionado
        tileColor: , // define a cor de cada item da lista
        contentPadding: const EdgeInsets.all(5), // define o espaçamento entre o conteúdo do card
        onTap: () =>  Navigator.push( // quando clica em um dos cards, muda para outra página
          context,
          MaterialPageRoute(builder:
            (context) => const ExemploPag(),
            settings: RouteSettings( // define configurações para a navegação
            arguments:exemplo[index], // como argumentos, pega os itens do mesmo index do card da lista exemplo e manda para a página
            ),
          ),
        ),
      ),
    );
  },
)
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