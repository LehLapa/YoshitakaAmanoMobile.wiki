# Finalidade da Página

Esta página tem o intuito de detalhar o desenvolvimento do aplicativo mobile sobre o artista japonês Yoshitaka Amano.

# Desenvolvimento

Como parte inicial do desenvolvimento, foram feitos o protótipo e o diagrama de classes, para conferir veja: <a href="https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Diagrama-de-Classes/"> Wiki sobre o Diagrama de Classes </a> e <a href="https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Protótipo/"> Wiki sobre o Protótipo </a>.

## Telas Principais

### Main e Home

#### Main

A "Main" é a página principal do aplicativo, ela exibe as páginas de "Home" e "Obras" por meio de um "IndexedStack" com ligação na "BottomNavigationBar" por meio de uma variável chamada "index", que muda conforme o usuário pressiona o botão da página desejada.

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

```
body: IndexedStack(
  index: opcaoSelecionada,
  children: const <Widget>[
    HomePag(),
    ObrasPag()
  ],
)
```

#### Home

A "Home" é a primeira página que aparece ao abrir o aplicativo, 

### Obras



##  Telas Secundárias e Terciárias

### Biografia



### Final Fantasy



### Empresas

