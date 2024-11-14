# Estudo de Casos 

**Descrição:**
Em primeiro plano, o aplicativo se inicia com o título, sendo o nome do artista e um carrossel de fotos do mesmo, a seguir é apresentado uma breve descrição e um botão, que redireciona o usuário para uma página que faz referência ao jogo mais conhecido e contribuído pelo profissional. De volta à tela principal, na parte inferior, são apresentados ícones interativos  que conduzem para a tela de Biografia e Obras Autorais do artista. 
Conseguinte, durante o aplicativo, o usuário conhece a biografia do artista e se preferir, pode ser redirecionado ao site oficial quando clicar no botão exibido. Desse modo, é apresentado às empresas que Yoshitaka Amano trabalhou ao longo de sua vida e os jogos da mesma empresa que foram agregados pelos conhecimentos de Amano. 
Por fim, será apresentado suas obras autorais, com suas respectivas nomenclaturas, descrições, artes, etc…, todos sendo exibidos de maneira dinâmica e consistente.

**Classes:**
A classe “Yoshitaka” armazena os textos que complementarão a tela, seu nome, biografia, imagens e um caminho externo que redireciona para o site oficial. Essa classe tem ligação direta com a classe “Obra” por ser o autor principal das artes (associação de composição), também, associação com a classe “Empresa” por ser contratado por elas e auxiliar no âmbito artístico nos projetos (associação de agregação) e por fim, ligação com a classe “Colab” que representa suas colaborações, jogos ao qual ele foi uma das chaves para produzir o jogo (associação binária). Ainda na classe Yoshitaka, os métodos “navegarCarrossel” representam vagar entre as imagens que estarão dispostas na tela principal e o método “abrirSite”, permitindo ao usuário clicar e direcioná-lo para o site oficial do artista.

A classe “Obra”, de maneira objetiva, apresenta as categorias das obras, imagens e descrição das mesmas. Sendo exibidas em formato de carrossel e possui um método para navegar entre as imagens.

A classe “Colab” apresentará todas as características que compõem os projetos de colaborações, sendo: O título do jogo, imagem da capa, descrições, a função exercida pelo artista Yoshitaka, data de lançamento, a desenvolvedora do jogo e os ícones na tela. Tendo como métodos, o “avançar” e “voltar” representado pelas setas em suas respectivas direções que avançam e retrocedem as imagens para análise.

A classe “Empresa” apresenta o nome da empresa, imagem da logo, as funções exercidas do artista na empresa, sua respectiva descrição e um botão que redireciona para o site oficial da companhia em destaque. Os métodos demonstram “navegarLista” navegação na lista existente e “abrirSiteEmpresa” que conduz o usuário para o site oficial.

# Diagrama de Classes

<img width="900" src="https://github.com/user-attachments/assets/a5963859-88b7-4e4b-83f2-a6dfd2fb91ce">




