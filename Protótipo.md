# Finalidade 

Todas as páginas a seguir, exibiram suas respectivas finalidades e widgets que serão utilizados para o desenvolvimento do aplicativo.

# Widgets 

- (1) IconButton
- (2) Text 
- (3) Image 
- (4) ListView
- (5) BottomNavegationBar
- (6) Container
- (7) CarouselView
- (8) SingleChildScrollView
- (9) ElevatedButton
- (10) Video

Quer saber mais sobre os widgets, suas implementações e parâmetros no aplicativo? Acesse: [Widgets do Aplicativo](https://github.com/LehLapa/YoshitakaAmanoMobile/wiki/Widgets)

# Tela - Home

<img width="500" src="https://github.com/user-attachments/assets/409bf717-acb9-425d-92d7-08f21306c715">

## Finalidade da Tela

Na tela home, de forma simples, o título será acompanhado pelo nome do artista em destaque e também apresentará um carrossel de imagens de Yoshitaka Amano, incluindo fotos que retratam sua vida e trajetória. A seguir, também é apresentado um breve texto sobre Amano que logo após, é exibido um botão, redirecionando para página "Tela - Final Fantasy" (Tela será descrita no tópico abaixo). Na parte inferior, será possível visualizar a barra de navegação, com ícones que conduz o usuário para outras telas, onde serão contadas sua história e suas obras. 

## Identificação de Associação entre Classes e Atributos

A tela Home recebe apenas as informações da instância da classe Yoshitaka, recebendo os seguintes atributos:
- "textosPags": ele é o responsável por alimentar o título da página, o texto que fica logo abaixo do carrossel e o texto do ElevatedButton (todos utilizando o widget de Text);
- "img": responsável por guardar os caminhos das imagens que são itens do widget CarouselSlider;
- "icon": uma lista de icons que guarda os ícones da barra de navegação.
- "navegarCarrossel" (método da classe Yoshitaka): este método é responsável pela rolagem do carrossel junto de pontos indicando quantas imagens tem.

# Navegação - Tela Final Fantasy

<img width="500" src="https://github.com/user-attachments/assets/867db52e-0171-452a-897a-76c52563d376">

## Finalidade da Tela

Na tela sobre Final Fantasy, será exibida a capa do jogo acompanhada de uma descrição mais detalhada. Além disso, serão apresentados outros títulos da franquia que complementam a saga, em formato de tópicos. Ao final da página, haverá a exibição de um vídeo que retrata a evolução de Final Fantasy, desde seu lançamento (1987) até o ano atual (2024).

## Identificação de Associação entre Classes e Atributos

A tela Final Fantasy recebe a instância da classe Yoshitaka e da classe Colab com os seguintes atributos:
- "textosPags" (atributo da classe Yoshitaka): é o atributo responsável por alimentar o título e os subtítulos (ambos com widget Text);
- "imgCapa" (atributo da classe Colab): alimenta todas as imagens da página (com o widget Image), incluindo as imagens das listas;
- "descricao" (atributo da classe Colab): alimenta a parte principal da descrição de Final Fantasy;
- "funcaoDev" (atributo da classe Colab): alimenta parte da descrição de Final Fantasy e a lista dos jogos da franquia;
- "lancamento" (atributo da classe Colab): alimenta parte da descrição de Final Fantasy;
- "video" (atributo da classe Colab): alimenta o caminho do vídeo falando sobre a saga de jogos Final Fantasy.

# Tela - Biografia 

<img width="500" src="https://github.com/user-attachments/assets/a8403139-14d7-4ac7-9e8b-4b63b0a5d2f9">

## Finalidade da Tela

Na tela de biografia, será apresentada a história de Yoshitaka Amano. Em seguida, um botão estará disponível para redirecioná-lo ao site oficial do artista. Ao longo da página, serão exibidas as empresas às quais o profissional contribuiu, juntamente com uma breve descrição dos trabalhos realizados por Amano. Como mencionado anteriormente, na parte inferior da tela há uma barra de navegação que permite transitar entre as diferentes telas. Por fim, nessa tela, o avaliador poderá utilizar o "scroll" (deslizar a tela para visualizar conteúdo adicional).

## Identificação de Associação entre Classes e Atributos

A respectiva tela recebe os argumentos da instância da classe Yoshitaka por meio da navegação e recebe as informações das instâncias da classe Empresa, usando os seguintes atributos e método:
- "textosPags" (atributo da classe Yoshitaka): é o atributo responsável por alimentar os títulos e o ElevatedButton "Abrir Site" (ambos com o widget Text);
- "bio" (atributo da classe Yoshitaka): alimenta o texto da história de Yoshitaka;
- "icon" (atributo da classe Yoshitaka): uma lista de icons que guarda os ícones da barra de navegação.
- "nome" (atributo da classe Empresa): alimenta o title do widget ListView usando um Text;
- "funcao" (atributo da classe Empresa): alimenta o subtitle do widget ListView usando um Text;
- "imgLogo" (atributo da classe Empresa): alimenta o leading do widget ListView usando um Image.asset;
- "abrirSite" (método da classe Yoshitaka): método que abre o site oficial de Yoshitaka, o qual a url está guardada no atributo "urlSite".


# Navegação - Sobre a empresa

<img width="500" src="https://github.com/user-attachments/assets/c76a8449-f7b7-43af-a61a-def15a6436fd">

## Finalidade da Tela

Como mencionado, na lista que aborda as empresas e cargos ocupados pelo artista, será possível clicar na área específica para ser redirecionado a uma tela que apresentará informações sobre os jogos ao qual Yoshitaka Amano contribuiu, incluindo sua respectiva descrição. O mesmo se aplica para as empresas, com detalhes sobre sua história.

## Identificação de Associação entre Classes e Atributos

A atual página recebe instâncias das classes Empresa e Colab, sendo preenchida dos seguintes jeitos:
- "nome" (atributo da classe Empresa): alimenta o texto "Empresa" (widget Text);
- "imgLogo" (atributo da classe Empresa): está associado com o widget de imagem que exibe a logo da empresa;
- "descricao" (atributo da classe Empresa): trata-se do atributo que alimenta a descrição da empresa;
- "funcao" (atributo da classe Empresa): trata-se do atributo que alimenta a descrição falando sobre as funções que Yoshitaka assumiu nos projetos da empresa;
- Todos os textos que tratam sobre as colaborações de Yoshitaka são alimentados pelos atributos da classe Colab (exceto pelos atributos: "video" e "icon");
- "icon" (atributo da classe Colab): alimenta a child dos ElevatedButtons com ícones;
- "avancar" e "voltar" (métodos da classe Colab): métodos resposáveis por controlar qual jogo estará visível, mudando sempre que o usuário apertar o botão;
- "abrirSiteEmpresa" (método da classe Empresa): método que abre o site oficial de Yoshitaka, o qual a url está guardada no atributo "urlSiteEmpresa".
- "textosPags" (atributo herdado da classe Yoshitaka na classe Empresa): alimenta o título "Jogos Colaborados" e o texto do ElevatedButton "Site Oficial".

# Tela - Obras 

<img width="500" src="https://github.com/user-attachments/assets/edb5dcb3-7787-4297-b5bc-e7ffec49fbc7">

## Finalidade da Tela

Na tela "Obras", damos prioridade à exibição das obras autorais de Yoshitaka Amano, apresentadas em um carrossel e organizadas por coleções nomeadas e criadas pelo próprio artista, como Devaloka, Final Fantasy, Costume Design & Fashions, For Children, entre outras. Além disso, para enriquecer o projeto, será adicionado um carrossel com fotos tiradas por Letícia Lapa na exposição Yoshitaka Amano - Além da Fantasia, realizada no Farol Santander em 2024.

## Identificação de Associação entre Classes e Atributos

Esta tela recebe a instância da classe Yoshitaka e as informações atribuídas à classe Obra das seguintes formas:
- "textosPags" (atributo da classe Yoshitaka): é o atributo responsável por alimentar o título e subtítulo (ambos com widget Text);
- "categoria" (atributo da classe Obra): é responsável por alimentar os títulos de cada categoria dos carrosséis (exemplo: "Devaloka", "Design Book Cover" etc);
- "img" (atributo da classe Obra): este atributo (uma lista) alimenta as imagens dos itens do widget CarouselSlider;
- "descricao" (atributo da classe Obra): alimenta as descrições de cada categoria;
- "navegarCarrossel" (método da classe Obra): este método é responsável pela rolagem do carrossel junto de pontos indicando quantas imagens tem.
