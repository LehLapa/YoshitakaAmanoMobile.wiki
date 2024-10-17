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

# Widgets 

## Icon 

É um widget gráfico que mostra ícones previamente definidos no armazenamento do Flutter. Na aplicação, esse widget está inserido na BottomNavigationBar

```
Icon(
  Icons., // define qual vai ser o ícone exibido
  color: // define a cor do ícone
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

O widget ListView ria uma lista rolável, ideal para exibir muitos itens de forma organizada, como textos ou imagens, quando o conteúdo não cabe todo na tela de uma vez.

```
child:ListView.builder(
  itemCount: 6,
  shrinkWrap: true,
  padding: const EdgeInsets.all(5),
  scrollDirection: Axis.vertical,
  controller: _controller,
  clipBehavior: Clip.antiAlias,
  itemBuilder: (BuildContext ctx, index){
    return Card( 
      child: ListTile(
        leading: CircleAvatar(backgroundImage: AssetImage(cenarios[index].img),),
        title: Text(cenarios[index].nome, style: const TextStyle(color: Color.fromARGB(255, 255, 187, 0)),),
        subtitle: Text(cenarios[index].nomeReal.toString(), style: const TextStyle(color: Color.fromARGB(255, 163, 119, 23)),),
        hoverColor: const Color.fromARGB(255, 15, 66, 107),
        selectedTileColor: const Color.fromARGB(255, 53, 0, 102),
        contentPadding: const EdgeInsets.all(5),
        tileColor: const Color.fromARGB(255, 0, 20, 49),
        onTap: () =>  Navigator.push(
          context,
          MaterialPageRoute(builder:
            (context) => const CenarioPag(),
            settings: RouteSettings(
            arguments:cenarios[index],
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

## Container 

É um widget altamente flexível que pode ser usado para criar layouts complexos. Ele é frequentemente utilizado para adicionar padding, margens, bordas, cor de fundo.

```
Container(
  height: 100, // define a altura do contêiner
  width: 100, // define a largura do contêiner
  decoration: BoxDecoration( // estiliza o contêiner
    color: Colors.blue, // define a cor de fundo
    borderRadius: BorderRadius.circular(10), // define as bordas arredondadas
  ),
  child: Center( // centraliza o filho dentro do contêiner
    child: Text('Texto'), // texto dentro do contêiner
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
