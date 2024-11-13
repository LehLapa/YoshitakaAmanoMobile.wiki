# Finalidade da Página

Esta página tem o intuito de detalhar o desenvolvimento do aplicativo mobile sobre o artista japonês Yoshitaka Amano.

# Desenvolvimento

Como parte inicial do desenvolvimento, foram feitos o protótipo e o diagrama de classes, para conferir veja: <a href="https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Diagrama-de-Classes/"> Wiki sobre o Diagrama de Classes </a> e <a href="https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Protótipo/"> Wiki sobre o Protótipo </a>. Em seguida, foi criado o projeto no Visual Studio Code utilizando as extensões Flutter e Dart (linguagem usada no projeto).

## Main e Home

A "Main" é o arquivo principal do projeto, sento uma tela que exibe as páginas de "Home" e "Obras" por meio de um "IndexedStack" com ligação na "BottomNavigationBar" por meio de uma variável chamada "opcaoSelecionada", que muda conforme o usuário pressiona o botão da página desejada. Já a "Home" é a primeira página do "IndexedStack", consequentemente é a primeira que aparece ao abrir o aplicativo, e ela contém um "TextButton" com o nome do Yoshitaka que leva para a página de sua biografia, um "CarouselSlider" com fotos do artista, um widget "Text" com uma breve introdução e um "ElevatedButton" que encaminha para uma tela sobre Final Fantasy, o jogo pelo qual Yoshitaka ficou conhecido por colaborar.

### BottomNavigationBar

Este foi o método de navegação escolhido para ser o principal de nossa aplicação e, como explicado de maneira breve anteriormente, ele está conectado em um "IndexedStack" por meio de uma variável nomeada "opcaoSelecionada", de modo que existe uma alteração de estado ao que o usuário clica no ícone da tela desejada. Este widget possui um fundo gradiente, feito por meio de um "BoxDecoration" junto de um "LinearGradient" com tons amarelados.

```
bottomNavigationBar: Stack(
  children: [
    Container(
      height: 60,
      decoration: const BoxDecoration(
        gradient: LinearGradient(
          begin: Alignment.topCenter,
          end: Alignment.bottomCenter,
          colors: [
            Color.fromARGB(255, 127, 110, 71),
            Color.fromARGB(255, 215, 185, 116),
          ],
        ),
      ),
    ),
    BottomNavigationBar(
      backgroundColor: Colors.transparent,
      elevation: 0,
      type: BottomNavigationBarType.fixed,
      unselectedItemColor: Colors.black,
      fixedColor: const Color.fromARGB(255, 122, 69, 0),
      currentIndex: opcaoSelecionada,
      onTap: (opcao){
        setState((){opcaoSelecionada = opcao;});
      },
      items: const [
        BottomNavigationBarItem(
          icon: Icon(Icons.home),
          label: 'Home'
        ),
        BottomNavigationBarItem(
          icon: Icon(Icons.brush),
          label: 'Obras'
        )
      ]
    )
  ],
),
```

### IndexedStack

Como explicado anteriormente, quando o usuário aperta no ícone desejado na "BottomNavigationBar", a variável muda o seu valor e, portanto, o "IndexedStack" apresenta a tela que possui aquele valor de index.

```
body: IndexedStack(
  index: opcaoSelecionada,
  children: const <Widget>[
    HomePag(),
    ObrasPag()
  ],
)
```

### TextButton

```
TextButton(
  onPressed: () => Navigator.push(
    context,
    MaterialPageRoute(
      builder: (context) => const BioPag(),
      settings: RouteSettings(
        arguments: yAmano
      )
    ),
  ),
  child: Text(
    yAmano.nome,
    style: const TextStyle(
      color: Colors.black, 
      fontFamily: 'FinalFantasy',
      fontSize: 55,
    ),
    textAlign: TextAlign.center,
   ),
),
```
## Obras



##  Biografia



## Final Fantasy



## Empresas



# Alterações Implementadas ao Aplicativo

