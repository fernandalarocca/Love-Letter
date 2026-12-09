
<!-- HEADER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=Love%20Letter&fontSize=50&fontColor=F8FAFC&animation=fadeIn&fontAlignY=35&desc=Interface%20Interativa%20com%20Animações%20CSS%20e%20JavaScript&descAlignY=55&descSize=17"/>

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-3.5.1-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

![Tipo](https://img.shields.io/badge/Projeto-Pessoal-2563EB?style=flat-square)
![Categoria](https://img.shields.io/badge/Categoria-Front--end-7C3AED?style=flat-square)
![Interface](https://img.shields.io/badge/Interface-Interativa-06B6D4?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Vercel-22C55E?style=flat-square)

<br/>

[![Acessar projeto](https://img.shields.io/badge/Acessar_Projeto-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://love-letter-pi.vercel.app/)

</div>

## 📖 Sobre o projeto

O **Love Letter** é um projeto front-end que simula a abertura e o fechamento de uma carta digital por meio de uma interface interativa e animada.

A aplicação apresenta um envelope construído com elementos HTML e propriedades CSS, acompanhado de animações que simulam a abertura da aba, o deslocamento da carta e o movimento de corações.

A interação é controlada por JavaScript e jQuery, utilizando eventos de clique e manipulação de classes CSS para alternar entre os estados da interface.

O projeto foi desenvolvido a partir de uma referência visual e possui caráter experimental, permitindo explorar técnicas de animação, composição de elementos gráficos e interatividade no navegador.

## 🌐 Demonstração

O projeto está disponível online por meio da Vercel.

**Acesse:** [Love Letter](https://love-letter-pi.vercel.app/)

## 🎯 Objetivos

- Explorar técnicas de desenvolvimento front-end.
- Construir elementos gráficos utilizando HTML e CSS.
- Implementar animações e transições visuais.
- Trabalhar com manipulação do DOM.
- Utilizar eventos de interação com JavaScript e jQuery.
- Controlar estados de componentes por meio de classes CSS.
- Explorar conceitos de microinterações.
- Publicar uma aplicação web estática.

## ⚙️ Principais funcionalidades

### Envelope interativo

- Representação visual de um envelope.
- Abertura animada da aba superior.
- Deslocamento vertical da carta.
- Fechamento animado do envelope.
- Alternância entre estados aberto e fechado.
- Abertura por meio de clique no próprio envelope.

### Animações de corações

- Exibição de três elementos animados.
- Movimento vertical ascendente.
- Oscilação horizontal.
- Diferentes escalas e durações de animação.
- Controle da visibilidade conforme o estado do envelope.

### Controles de interação

- Botão para abertura do envelope.
- Botão para fechamento do envelope.
- Eventos de clique.
- Manipulação dinâmica de classes CSS.
- Reinicialização visual da interface.

### Interface visual

- Paleta de cores em tons de rosa e vermelho.
- Elementos gráficos construídos com CSS.
- Bordas arredondadas.
- Sombras e gradientes.
- Transições suaves.
- Efeitos visuais de hover.
- Composição de elementos em diferentes camadas.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estruturação da interface |
| CSS3 | Estilização e construção dos elementos gráficos |
| JavaScript | Controle das interações |
| jQuery 3.5.1 | Manipulação do DOM e gerenciamento de eventos |
| CSS Animations | Implementação de animações |
| CSS Transitions | Transições entre estados visuais |
| CSS Keyframes | Definição dos movimentos animados |
| Git | Controle de versão |
| GitHub | Gerenciamento do código-fonte |
| Vercel | Hospedagem da aplicação |
| CDNJS | Distribuição da biblioteca jQuery |

## 🎨 Construção da interface

Um dos aspectos técnicos do projeto é a construção dos elementos gráficos utilizando propriedades CSS, sem depender de arquivos de imagem para representar o envelope, a carta ou os corações.

### Envelope

O envelope é construído utilizando combinações de bordas, posicionamento absoluto e sobreposição de elementos.

### Carta

A carta utiliza propriedades de dimensionamento, posicionamento, sombras, bordas arredondadas e gradientes para representar um documento dentro do envelope.

### Corações

Os corações são construídos por meio dos pseudo-elementos `::before` e `::after`, combinados com transformações, rotações e bordas arredondadas.

### Propriedades CSS exploradas

| Propriedade | Aplicação |
|---|---|
| `position` | Posicionamento dos elementos |
| `z-index` | Controle das camadas visuais |
| `transform` | Rotação, deslocamento e escala |
| `transform-origin` | Definição do ponto de origem das transformações |
| `transition` | Transições entre estados |
| `animation` | Execução das animações |
| `animation-delay` | Sincronização dos movimentos |
| `animation-fill-mode` | Controle do estado final da animação |
| `border-radius` | Arredondamento dos elementos |
| `box-shadow` | Aplicação de profundidade visual |
| `linear-gradient` | Composição de gradientes |
| `opacity` | Controle de visibilidade |
| `pointer-events` | Controle da interação com elementos |

## ✨ Animações CSS

A interface utiliza animações e transições CSS para simular movimentos físicos e criar uma experiência visual interativa.

### Abertura do envelope

A abertura é realizada por meio da rotação da aba superior utilizando `rotateX()`.

### Deslocamento da carta

A carta é movimentada verticalmente utilizando `translateY()`, com um atraso que sincroniza seu deslocamento com a abertura do envelope.

### Movimento dos corações

O projeto utiliza duas animações principais:

| Animação | Responsabilidade |
|---|---|
| `slideUp` | Movimento vertical ascendente |
| `sideSway` | Movimento horizontal alternado |

A combinação dessas animações com diferentes escalas e durações cria movimentos visualmente distintos para cada coração.

### Sequência de interação

```mermaid
flowchart TD
    A[Envelope fechado] --> B[Interação do usuário]
    B --> C[Alteração das classes CSS]
    C --> D[Abertura da aba]
    D --> E[Deslocamento da carta]
    E --> F[Animação dos corações]
    F --> G[Envelope aberto]
    G --> H[Clique no botão Fechar]
    H --> I[Retorno da carta]
    I --> J[Fechamento da aba]
    J --> A
```

## 🧩 Gerenciamento de estados

A lógica JavaScript controla dois estados principais da interface por meio de classes CSS.

| Estado | Comportamento |
|---|---|
| `open` | Abre o envelope, desloca a carta e permite as animações dos corações |
| `close` | Fecha o envelope, reposiciona a carta e oculta os corações |

A alteração dessas classes é realizada por meio dos métodos de manipulação do DOM disponibilizados pelo jQuery.

Essa abordagem mantém a lógica de interação separada das definições visuais e das animações.

### Organização da interação

```mermaid
flowchart LR
    A[Usuário] --> B[Eventos de clique]
    B --> C[JavaScript e jQuery]
    C --> D[Manipulação de classes]
    D --> E[Estados CSS]
    E --> F[Animações e transições]
    F --> G[Atualização da interface]
```

## 📂 Estrutura do projeto

```text
Love-Letter/
├── index.html
├── style.css
├── script.js
└── README.md
```

### Responsabilidade dos arquivos

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Estrutura dos elementos da interface |
| `style.css` | Estilização, composição gráfica, animações e transições |
| `script.js` | Gerenciamento de eventos e estados da interface |
| `README.md` | Documentação do projeto |

## 🏗️ Organização da aplicação

O projeto utiliza uma arquitetura front-end estática, organizada em três camadas principais.

| Camada | Responsabilidade |
|---|---|
| Estrutura | Organização dos elementos com HTML |
| Apresentação | Estilização e animações com CSS |
| Comportamento | Controle das interações com JavaScript e jQuery |

Não há necessidade de um servidor back-end ou banco de dados para o funcionamento da aplicação.

A lógica é executada diretamente no navegador.

## 💡 Aspectos técnicos

- Desenvolvimento de interfaces web estáticas.
- Construção de elementos gráficos utilizando CSS.
- Utilização de pseudo-elementos.
- Composição de animações simultâneas.
- Sincronização de transições.
- Manipulação do DOM.
- Gerenciamento de eventos.
- Controle de estados por classes CSS.
- Separação entre estrutura, apresentação e comportamento.
- Utilização de dependências externas por CDN.
- Publicação de aplicações estáticas na Vercel.

## 📚 Conhecimentos explorados

O projeto permitiu explorar conceitos relacionados a:

- Desenvolvimento front-end.
- HTML5 e CSS3.
- JavaScript.
- jQuery.
- Manipulação do DOM.
- Event Handling.
- CSS Animations.
- CSS Transitions.
- CSS Keyframes.
- CSS Transforms.
- Pseudo-elementos.
- Posicionamento de elementos.
- Composição de camadas.
- Microinterações.
- Design de interfaces.
- Hospedagem de aplicações web.
- Versionamento de código.

## 🚀 Execução local

O projeto não necessita de instalação de dependências por meio de npm ou de configuração de um servidor back-end.

### Clonagem do repositório

```bash
git clone https://github.com/fernandalarocca/Love-Letter.git
cd Love-Letter
```

### Inicialização

Abra o arquivo `index.html` diretamente em um navegador.

Também é possível utilizar a extensão Live Server do Visual Studio Code para executar a aplicação em um servidor local.

> A biblioteca jQuery é carregada por meio de uma CDN externa. Portanto, a execução completa da aplicação depende de conexão com a internet, salvo se a biblioteca for disponibilizada localmente.

## ☁️ Deploy

A aplicação está publicada na Vercel como um site estático.

| Informação | Detalhe |
|---|---|
| Plataforma | Vercel |
| Tipo de aplicação | Site estático |
| Back-end | Não aplicável |
| Banco de dados | Não aplicável |
| Build | Não necessário |

**URL:** https://love-letter-pi.vercel.app/

## 🔮 Possibilidades de evolução

- Substituição do jQuery por JavaScript Vanilla.
- Implementação de layout responsivo.
- Aprimoramento da acessibilidade.
- Suporte à navegação por teclado.
- Implementação de `prefers-reduced-motion`.
- Personalização do conteúdo da carta.
- Criação de diferentes temas visuais.
- Utilização de variáveis CSS.
- Padronização da nomenclatura das classes.
- Refatoração das animações.
- Aprimoramento da organização do código.
- Implementação de testes de interface.
- Otimização do carregamento de dependências.

## 🙏 Créditos e inspiração

O projeto possui como referência a interface identificada no código original como **Heart Letter**, de **alexx_deev**.

- Referência: [@alexx_deev](https://www.instagram.com/alexx_deev/)

Este repositório possui finalidade pessoal, educacional e demonstrativa, preservando os créditos da referência original.

## 👩‍💻 Responsável pelo repositório

**Fernanda Larocca**

Desenvolvedora de Software | Analista de Sistemas

[![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fernandalarocca)
[![Portfólio](https://img.shields.io/badge/Portfólio-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-nu-steel-35.vercel.app/)

---

<div align="center">

  <sub>Projeto disponibilizado por Fernanda Larocca.</sub>

  <br/>

  <sub>HTML5 • CSS3 • JavaScript • jQuery • CSS Animations</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=120&section=footer"/>
