# Estudo de Casos 

**Descrição:**
Em primeiro plano, o aplicativo se inicia com o título, sendo o nome do artista e um carrossel de fotos do mesmo, a seguir é apresentado uma breve descrição e um botão, que redireciona o usuário para uma página que faz referência ao jogo mais conhecido e contribuído pelo profissional. De volta à tela principal, na parte inferior, são apresentados ícones interativos que conduzem entre a tela Home (página inicial) e Obras Autorais do artista. 
Conseguinte, ao interagir com o nome “Yoshitaka Amano” representado, o usuário conhece a biografia do artista e se preferir, pode ser redirecionado ao site oficial quando clicar no botão exibido. Desse modo, é apresentado às empresas que Yoshitaka Amano, em formato de carrossel de imagens interativas, que ao pressionar, pode navegar entre as empresas que o artista trabalhou ao longo de sua vida e os jogos da mesma distribuidora que foram agregados pelos conhecimentos de Amano. 
Por fim, será apresentado suas obras autorais, com suas respectivas nomenclaturas, descrições, artes, etc…, todos sendo exibidos de maneira dinâmica e consistente.

**Classes:**
A classe “Yoshitaka” armazena os textos que complementarão a tela, seu nome, biografia, imagens, sua carreira e um caminho externo que redireciona para o site oficial. Essa classe tem ligação direta com a classe “Obra” por ser o autor principal das artes (associação de composição), também, associação com a classe “Empresa” por ser contratado por elas e auxiliar no âmbito artístico nos projetos (associação binária), e por fim, ligação com a classe “Colab” que representa suas colaborações, jogos ao qual ele foi uma das chaves para produzir o jogo (associação composição). Ainda na classe Yoshitaka, o método  “abrirSite”, permite ao usuário clicar no botão representado na tela e direcioná-lo para o site oficial do artista.

A classe “Obra”, de maneira objetiva, apresenta as categorias das obras, imagens, descrição das mesmas, caminho externo que redireciona o usuário para a coleção em destaque no site oficial do artista e textos que complementam a tela. Sendo exibidas em formato de carrossel e possui um método “abrirSiteCategoria” que reorienta o usuário para a área da coleção no site já mencionado.

A classe “Colab” apresentará todas as características que compõem os projetos de colaborações, sendo: O título do jogo, imagens e vídeo, descrições, a função exercida pelo artista Yoshitaka, data de lançamento, a desenvolvedora do jogo e os ícones na tela. Tendo como métodos, o “avançar” e “voltar” representado pelas setas em suas respectivas direções que avançam e retrocedem as imagens para análise seguindo de suas descrições.

A classe “Empresa” apresenta o nome da empresa, imagem da logo, as funções exercidas do artista na empresa, sua respectiva descrição, um botão que redireciona para o site oficial da companhia em destaque e os textos que complementarão a tela. O método “abrirSiteEmpresa” conduz o usuário para o site oficial da empresa ao qual o usuário está.


# Diagrama de Classes

<img width="900" src="https://github.com/user-attachments/assets/a5963859-88b7-4e4b-83f2-a6dfd2fb91ce">




