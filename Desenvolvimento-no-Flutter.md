# Finalidade da Página

Esta página tem o intuito de detalhar o desenvolvimento do aplicativo mobile sobre o artista japonês Yoshitaka Amano.

# Vídeo do Funcionamento do App

Para mostrar o funcionamento do app, foi gravado um vídeo: <a href="https://drive.google.com/file/d/1qTPvvtZeGFYiZK7v0wupg53wTCtjrklW/view?usp=drive_link"> Vídeo do App </a>.

# Desenvolvimento

Como parte inicial do desenvolvimento, foram feitos o protótipo e o diagrama de classes, para conferir veja: <a href="https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Diagrama-de-Classes/"> Wiki sobre o Diagrama de Classes </a> e <a href="https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Protótipo/"> Wiki sobre o Protótipo </a>. Em seguida, foi criado o projeto no Visual Studio Code utilizando as extensões Flutter e Dart (linguagem usada no projeto).

## Main e Home

A "Main" é o arquivo principal do projeto, sento uma tela que exibe as páginas de "Home" e "Obras" por meio de um "IndexedStack" com ligação na "BottomNavigationBar" por meio de uma variável chamada "opcaoSelecionada", que muda conforme o usuário pressiona o botão da página desejada. Já a "Home" é a primeira página do "IndexedStack", consequentemente é a primeira que aparece ao abrir o aplicativo, e ela contém um "TextButton" com o nome do Yoshitaka que leva para a página de sua biografia, um "CarouselSlider" com fotos do artista conectado com um "DotsIndicator", um widget "Text" com uma breve introdução e um "ElevatedButton" que encaminha para uma tela sobre Final Fantasy, o jogo pelo qual Yoshitaka ficou conhecido por colaborar.

### Imagem da Tela

![home](https://github.com/user-attachments/assets/2faf8d82-3394-4370-bf6b-c910d9c13503)

### BottomNavigationBar

Este foi o método de navegação escolhido para ser o principal de nossa aplicação e, como explicado de maneira breve anteriormente, ele está conectado em um "IndexedStack" por meio de uma variável nomeada "opcaoSelecionada", de modo que existe uma alteração de estado ao que o usuário clica no ícone da tela desejada. Este widget possui um fundo gradiente, feito por meio de um "BoxDecoration" junto de um "LinearGradient" com tons amarelados.

Como foi implementado:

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

Como foi implementado:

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

Como citado anteriormente, este widget é utilizado para encaminhar o usuário para a tela "Biografia", passando argumentos para a tela seguinte (neste caso, o argumento passado é a instância "yAmano" da classe Yoshitaka.

Como foi implementado:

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

### CarouselSlider

Como dito anteriormente, o "CarouselSlider" possui imagens do artista Yoshitaka Amano e o usuário pode interagir com este carrossel, passando manualmente cada imagem, assim como também pode apenas deixar as fotos passarem.

Como foi implementado:

```
CarouselSlider(
  options: CarouselOptions(
    autoPlay: true,
    autoPlayAnimationDuration: const Duration(seconds: 3),
    autoPlayInterval: const Duration(seconds: 6),
    aspectRatio: 1.7,
    enlargeCenterPage: true,
    onPageChanged: (index, reason){
      setState((){
        currentIndex = index;
      });
    }
  ),
  items: [
    Image.asset(yAmano.img[2], height: 300, width: 300,),
    Image.asset(yAmano.img[3], height: 1000, width: 1000,),
    Image.asset(yAmano.img[4], height: 300, width: 300,),
    Image.asset(yAmano.img[5], height: 300, width: 300,),
  ],
),
```

### DotsIndicator

O "DotsIndicator" está conectado com o "CarouselSlider" por meio de uma variável nomeada "currentIndex" que, em uma função vazia no "onPageChanged" do widget de carrossel, se iguala a uma variável "index" e altera seu numero, assim, também mudando o valor de "currentIndex" juntamente do ponto do "DotsIndicator".

Como foi implementado:

```
DotsIndicator(
  dotsCount: 4,
  position: currentIndex.toDouble(),
),
```

### Text

Na página "Home", este widget contextualiza o usuário sobre o artista que baseia a aplicação, além de compor a "child" do "TextButton" e do "ElevatedButton".

Exemplo de implementação:

```
Text(
  yAmano.textosPags[5],
  textAlign: TextAlign.center,
  style: TextStyle(
    fontFamily: 'Ledger',
  ),
),
```

### ElevatedButton

O "ElevatedButton" é usado nesta página para direcionar o usuário para a tela que fala sobre Final Fantasy.

Como foi implementado:

```
ElevatedButton(
  onPressed: () => Navigator.push(
    context,
    MaterialPageRoute(
      builder: (context) => FinalFantasyPag(),
      settings: RouteSettings(
        arguments: yAmano,
      )
    )
  ),
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
  ),
  child: Text(
    yAmano.textosPags[7],
    style: TextStyle(
      color: Colors.black,
      fontFamily: 'Lora',
      fontWeight: FontWeight.w700,
    ),
  ),
),
```

## Obras

Esta página é a segunda página da aplicação (seguindo a "BottomNavigationBar") e tem a intensão de explicar e expor as obras de Yoshitaka, ela um título e subtítulo (os dois são widgets "Text"), possui diversos "CarouselSlider" com título e descrição (ambos também são widgets "Text").

### Imagem da Tela

![obras](https://github.com/user-attachments/assets/2f4a6138-2bdc-41f5-a9ab-373c7b60c54a)

### Text

Este widget é usado para títulos e explicações nesta página.

Exemplo de título:

```
Text(
  obras[0].categoria.toUpperCase(),
  style: TextStyle(
    fontFamily: 'FinalFantasy',
    fontSize: 35,
  ),
),
```

Exemplo de texto de explicação:

```
Text(
  obras[0].descricao,
  textAlign: TextAlign.justify,
  style: TextStyle(
    fontFamily: 'FacultyGlyphic',
    fontSize: 15,
  ),
),
```

### CarouselSlider

Nesta página, estão diversos carrosséis com imagens selecionadas das "divisórias" que o site do Yoshitaka possui, e assim como o carrossel da "Home", o usuário pode tanto mexer, quanto deixar ele rodar sozinho.

Exemplo de uso:

```
CarouselSlider(
  items: [
    Image.asset(obras[0].img[0]),
    Image.asset(obras[0].img[1]),
    Image.asset(obras[0].img[2]),
    Image.asset(obras[0].img[3]),
  ],
  options: CarouselOptions(
    autoPlay: true,
    autoPlayAnimationDuration: const Duration(seconds: 3),
    autoPlayInterval: const Duration(seconds: 6),
  ),
),
```

### ElevatedButton

Nesta página, o "ElevatedButton" direciona o usuário para a "divisória" daquela categoria específica.

```
ElevatedButton(
  onPressed: obras[0].abrirCategoria, 
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
  ),
  child: Text(
    obras[0].textosPag[2],
    textAlign: TextAlign.center,
    style: TextStyle(
      color: Colors.black,
      fontFamily: 'Lora',
      fontWeight: FontWeight.w700,
    ),
  )
),
```

##  Biografia

Esta tela tem o intuito de se aprofundar na história de Yoshitaka Amano, sendo separada em dois "setores": sua história e empresas com as quais ele trabalhou. Na parte que se refere à história do desenhista, são quatro widgets de texto, dois para os títulos, um para a biografia e um para a carreira, e um "ElevatedButton" que encaminha para o site oficial do artista. Já a parte que retrata as empresas onde Yoshitaka trabalhou, são um widget de texto com o título e um "CarouselSlider" que exibe todas as empresas com a logo da empresa e, ao clicar, direciona o usuário para a tela sobre a empresa específica. Além disso, no topo da página está localizado um "IconButton" e o título da página.

### Imagens da Tela

![biografia1](https://github.com/user-attachments/assets/10fcf35c-ff68-4c53-9234-769c2b1e645c)
![biografia2](https://github.com/user-attachments/assets/469d03ab-66c3-4607-9c21-7d7cd7415980)
![biografia3](https://github.com/user-attachments/assets/6fc444f5-1bd1-499b-8e15-c97ed53a2aba)

### IconButton

Ao interagir com o botão, o usuário irá retornar para a "Home".

Como foi implementado:

```
IconButton(
  onPressed: () => Navigator.pop(context), 
  icon: Icon(colabs[0].icons[0], color: Colors.black,),
),
```

### Text

Este widget exibe as informações biográficas e os títulos da página.

Exemplo de implementação:

```
Text(
  yAmano.bio,
  textAlign: TextAlign.justify,
  style: TextStyle(
    fontFamily: 'FacultyGlyphic',
    fontSize: 15,
  ),
),
```

### ElevatedButton

Ao clicar no botão, o usuário é redirecionado para o site oficial do artista.

Como foi implementado:

```
ElevatedButton(
  onPressed: yAmano.abrirSite,
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
  ),
  child: Text(
    yAmano.textosPags[11],
    textAlign: TextAlign.center,
    style: TextStyle(
      color: Colors.black,
      fontFamily: 'Lora',
      fontWeight: FontWeight.w700,
    ),
  ),
),
```

### CarouselSlider

Nesta página, este widget exibe as empresas com as quais Yoshitaka colaborou, mostrando a logo e permitindo o usuário clicar.

Como foi implementado:

```
CarouselSlider(
    options: CarouselOptions(
    autoPlay: true,
    autoPlayAnimationDuration: const Duration(seconds: 3),
    autoPlayInterval: const Duration(seconds: 10),
    onPageChanged: (index, reason) {
      setState((){
        currentIndex = index;
      });
    },
  ),
  items: [
    IconButton(
      onPressed: () => navegacao(pags[0]),
      icon: Image.asset(empresas[0].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[1]),
      icon: Image.asset(empresas[1].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[2]),
      icon: Image.asset(empresas[2].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[3]),
      icon: Image.asset(empresas[3].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[4]),
      icon: Image.asset(empresas[4].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[5]),
      icon: Image.asset(empresas[5].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[6]),
      icon: Image.asset(empresas[6].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[7]),
      icon: Image.asset(empresas[7].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[8]),
      icon: Image.asset(empresas[8].imgLogo)
    ),
    IconButton(
      onPressed: () => navegacao(pags[9]),
      icon: Image.asset(empresas[9].imgLogo,)
    ),
    IconButton(
      onPressed: () => navegacao(pags[10]),
      icon: Image.asset(empresas[10].imgLogo)
    ),
  ],
),
```

## Final Fantasy

A página "Final Fantasy" se refere à famosa franquia da Square Enix de mesmo nome e possui o intuito de se aprofundar em tal, isso se dá pela utilização de widgets "Text", "Image", "ElevatedButton", "VideoPlayer" e "IconButton".

### Imagens da Tela

![finalfant1](https://github.com/user-attachments/assets/4cfb49fe-16b2-4386-b360-41f31f9e9105)

![finalfant2](https://github.com/user-attachments/assets/8aad96c0-4330-4032-8e66-1c40fae8cd57)

![finalfant3](https://github.com/user-attachments/assets/116c4b84-ab7c-4160-91c7-e90eac040059)

### Text

Este widget exibe textos, neste caso é o título da página, mas ao longo de todo o aplicativo este widget tem os mais variados usos.

Exemplo de implementação:

```
Text(
  yAmano.textosPags[8],
  style: TextStyle(
    fontSize: 35,
    fontFamily: 'FinalFantasy'
  ),
),
```

### Image

Este widget exibe imagens locais por meio de assets definidos no pubspec.yaml, é definido também o seu tamanho.

Exemplo de implementação:

```
Image.asset(
  finalFant[i].imgs[0],
  height: 300,
  width: 300,
),
```

### ElevatedButton

Este widget tem a função de mudar o conteúdo dos textos e imagens específicos conforme uma variável nomeada "i" e o botão vc verifica, ao pressioná-lo, se a variável bool é verdadeira e se for, o botão é desabilitado, caso contrário o usuário ainda pode o apertar.

Como foi implementado:

```
ElevatedButton(
  onPressed: isVoltarDisable ? null : () => voltar(),
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
),
ElevatedButton(
  onPressed: isAvancarDisable ? null : () => avancar(),
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
),
```

### VideoPlayer

Este widget exibe o vídeo sobre Final Fantasy, que pode ser controlado pelo IconButton abaixo.

Como foi implementado:

```
AspectRatio(
  aspectRatio: _videoPlayerController.value.aspectRatio,
  child: VideoPlayer(_videoPlayerController)
),
```

### IconButton

Este widget tem a função de pausar e dar play no vídeo sobre Final Fantasy, também mudando o ícone conforme uma variável do tipo bool, verificando se o vídeo está tocando ou não (se estiver tocando, o ícone de pause é exibido, e se não estiver, o ícone mostrado é o de play).

Como foi implementado:

```
IconButton(
  icon: Icon(
    isTocando
      ? finalFant[0].icons[2]
      : finalFant[0].icons[1],
    color: Colors.black,
  ),
  onPressed: (){
    _playVideo();
  },
),
```

## Empresas

São um total de 11 telas, cada uma se referindo a uma empresa específica com a qual Yoshitaka já trabalho. Inicialmente, essas 11 páginas seriam uma única tela, no entanto, houveram complicações técnicas em relação ao conteúdo da tela (o qual mudaria dependendo de qual empresa o usuário iria escolher), logo a solução acabou sendo criar diversas telas.

A base de todas as telas é a mesma, o nome da empresa ao lado de um "IconButton" que retorna para a "Home", a logo da empresa, a descrição dela, como Yoshitaka colaborou com ela e, em seguida, o(s) trabalho(s) que tiveram colaboração de Yoshitaka.

### Exemplos de Imagens da Tela

![ksk1](https://github.com/user-attachments/assets/3a78949b-678a-493f-ad65-449344dfcbab)

![ksk2](https://github.com/user-attachments/assets/80a686e8-a4bb-4dcf-a48f-e7f4755552ab)

![ksk3](https://github.com/user-attachments/assets/83bd7df1-ab2b-4f09-845a-46036fcc7ee2)

### IconButton

Ao interagir com o botão, o usuário irá retornar para a "Home".

Como foi implementado:

```
IconButton(
  onPressed: () => Navigator.pop(context), 
  icon: Icon(colabs[0].icons[0], color: Colors.black,),
),
```

### Text

Este widget exibe textos, neste caso é o título da página e o detalhamento sobre as empresas e os projetos.

Exemplo de implementação:

```
Text(
  empresa.nome,
  style: TextStyle(
    fontFamily: 'FinalFantasy'
    fontSize: 35,
  ),
),
```

### Image

Este widget exibe imagens locais por meio de assets definidos no pubspec.yaml, é definido também o seu tamanho.

Exemplo de implementação:

```
Image.asset(
  finalFant[i].imgs[0],
  height: 300,
  width: 300,
),
```

### ElevatedButton

Este widget tem a função de mudar o conteúdo dos textos e imagens específicos conforme uma variável nomeada "i" e o botão vc verifica, ao pressioná-lo, se a variável bool é verdadeira e se for, o botão é desabilitado, caso contrário o usuário ainda pode o apertar. Este botão é só usado nas páginas de 3 empresas (Square, KSK e Compile Heart), as outras não possuem, pois só tem um projeto que teve colaboração do Amano.

Como foi implementado:

```
ElevatedButton(
  onPressed: isVoltarDisable ? null : () => voltar(),
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
),
ElevatedButton(
  onPressed: isAvancarDisable ? null : () => avancar(),
  style: ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 215, 185, 116),),
),
```

# Alterações Implementadas ao Aplicativo

Algumas escolhas feitas na prototipagem acabaram sofrendo alterações por diversos motivos.

## Main e Home

Por conta de erros de passagem de argumentos e outros problemas técnicos, a tela de biografia de Yoshitaka saiu da "BottomNavigationBar" e passou a ter um caminho pela Home, a qual também teve alteração em decorrência desses fatores, visto que o nome do artista deixou de ser um widget simples de texto, passando a ser um "TextButton".

## Obras

Esta tela teve duas alterações: adição de um botão para cada carrossel que encaminha para a parte do site daquela categoria e adição de um container branco atrás da descrição de cada carrossel para facilitar a leitura.

## Final Fantasy

Na tela "Final Fantasy" só ouve uma mudança, que foi a troca da lista para um "carrossel manual", por conta de todas as instâncias da classe Colab para a franquia Final Fantasy terem sido feitas em uma única lista.

## Biografia

A tela "Biografia" foi a que mais sofreu com alterações, foi adicionado um texto contando sobre toda a carreira de Yoshitaka, a lista que constava com as empresas com as quais ele colaborou foi substituída por um "CarouselSlider" com itens clicáveis que redirecionam, a razão foi um erro que a tela não carregava sob hipótese alguma e a solução foi remover a lista.