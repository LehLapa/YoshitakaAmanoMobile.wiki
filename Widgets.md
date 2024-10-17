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
  '',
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
  '', // caminho do local da imagem
  width: , // define a largura
  height: , // define a altura da imagem
),
```

## ListView

O widget ListView ria uma lista rolável, ideal para exibir muitos itens de forma organizada, como textos ou imagens, quando o conteúdo não cabe todo na tela de uma vez.

## BottomNavegationBar

Esse widget fica na parte inferior da tela e é responsável pela navegação. Na aplicação, a BottomNavigationBar é o principal meio de navegação entre as telas, mostrando o nome e ícones utilizados, ele terá um gradiente em dourado e seguindo para tons mais escuros na mesma paleta.

## Container 

É um widget altamente flexível que pode ser usado para criar layouts complexos. Ele é frequentemente utilizado para adicionar padding, margens, bordas, cor de fundo.

## CarouselView

O CarouselView é um widget que exibe uma série de itens em um formato de carrossel, permitindo que os usuários deslizem horizontalmente entre eles. Seu objetivo é mostrar imagens ou textos de forma interativa.

## SingleChildScrollView

É um contêiner único que permite ao usuário rolar a tela para visualizar todo o conteúdo dentro do widget. No aplicativo, a SingleChildScrollView será utilizado em todas as telas que possuem mais informações.

## ElevatedButton

O widget ElevatedButton é usado para criar botões com destaque, como "Enviar", "Salvar" e "Compartilhar". Sua função é permitir que o usuário seja redirecionado para o site oficial do artista. 
