<h1 align="center">💜 Portfólio V1</h1>

<p align="center">
  Meu primeiro portfólio: uma página com uma apresentação sobre mim, minhas redes sociais e os cards dos projetos que eu tinha feito até então.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Portfolio-V1/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: a apresentação com o título 'Olá! Sou Luccas Alberto', os ícones das redes sociais e a foto num círculo com borda animada" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

O **Portfólio (Versão 1)** é um site feito com HTML, CSS e JavaScript. A base dele veio de um projeto do canal [Dev em Dobro](https://www.youtube.com/@DevemDobro), feito durante a **Semana do Zero ao Programador Contratado**, e foi o meu primeiro portfólio.

Depois das aulas, eu personalizei ele do meu jeito: troquei os textos e a foto pelos meus, coloquei minhas redes sociais e preenchi a seção de projetos com os meus projetos pessoais e da escola, como a [Alloy](https://luccas03x.github.io/Alloy/), o [Andrade 3 Park](https://luccas03x.github.io/Andrade-3-Park/) e o [ASA](https://luccas03x.github.io/ASA/). Cada card leva para o site do projeto no GitHub Pages.

Usei esse site como meu portfólio por um tempo, em 2024. Hoje eu mudaria muitas coisas nele, então ele fica aqui como registro de onde eu comecei: a aula foi só a base, por um tempo, até eu partir para as próximas versões.

<p align="center">
  <img alt="Seção 'Meus projetos', com os cards Clima Tempo, Tour de Florestas, Carro e Calculadora IMC e o botão 'Mostrar mais'" src="./readme/projetos.jpg" width="100%">
</p>

Como usar:

- 👋 Na primeira tela, leia a apresentação e use os ícones para ir ao LinkedIn, WhatsApp, GitHub ou Instagram
- 🖱️ Passe o mouse em cima de um card para ver a descrição e a data do projeto, e clique para abrir
- ➕ Clique em **Mostrar mais** para ver o resto dos projetos

## ✨ Funcionalidades

- **Apresentação** com título, texto sobre mim e foto com uma borda em degradê animada.
- **Ícones das redes sociais** que aumentam e mudam de cor quando o mouse passa por cima.
- **Menu com rolagem suave** até a seção de projetos.
- **Cards de projetos** com imagem e nome, que mostram a descrição e a data ao passar o mouse.
- **Botão "Mostrar mais"**: a página mostra só os quatro primeiros projetos e o botão revela os outros e some em seguida.
- **Layout responsivo**, que empilha a apresentação e a foto em telas menores e diminui os textos no celular.

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- [Font Awesome](https://fontawesome.com/) (ícones das redes sociais)
- [Google Fonts](https://fonts.google.com/) (Poppins e Raleway)
- Git e GitHub
- GitHub Pages (hospedagem)

## 🧠 O que eu aprendi

- Montar o layout da página com **Flexbox** (`display: flex`, `gap`, `justify-content`, `flex-wrap`)
- Zerar o estilo padrão do navegador com um arquivo de **reset** do CSS
- Fazer um fundo em **degradê** com `linear-gradient`
- Criar uma **animação** com `@keyframes`, mexendo na posição do degradê para a borda da foto "andar"
- Usar `transition` e `transform: scale()` para dar efeito nos ícones e botões no `:hover`
- Sobrepor a descrição em cima da imagem do card com `position: absolute` e mostrar ela mudando a `opacity`
- Navegar até uma seção com um link de **âncora** (`href="#projetos"`) e `scroll-behavior: smooth`
- Deixar o site **responsivo** com `@media` queries
- Selecionar elementos no JavaScript com `querySelector` e `querySelectorAll`, inclusive com o seletor `:not(.ativo)`
- Ouvir o clique do botão com `addEventListener`
- Mostrar e esconder elementos adicionando classes com `classList.add`
- Percorrer uma lista de elementos com `forEach`
- Separar o código em **funções** com nomes que explicam o que elas fazem

## 🙏 Créditos

A base desse portfólio é um projeto do canal [**Dev em Dobro**](https://www.youtube.com/@DevemDobro), dos irmãos Ricardo e Roberto, feito durante a **Semana do Zero ao Programador Contratado**. Eu fiz acompanhando as aulas e depois personalizei com as minhas informações e os meus projetos. O layout e o código base vieram do material da aula.

Esse é um projeto de estudo, com o intuito de divulgar meus projetos pessoais sem fins comerciais.
