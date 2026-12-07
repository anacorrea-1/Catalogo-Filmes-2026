# 🎬 Catálogo de Filmes 2026

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Acessibilidade](https://img.shields.io/badge/Acessibilidade-ARIA-005A9C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-2EA44F?style=for-the-badge)

## 👨‍💻 Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento web front-end no curso de **Desenvolvimento de Sistemas**.

Meu objetivo aqui foi construir uma interface clara, bem estruturada e acessível para exibir informações multimídia sobre filmes, aplicando na prática conceitos fundamentais de organização de código, semântica na web e estilização escalável.

---

## 📋 O que o Projeto Faz

A página apresenta um catálogo interativo de filmes dividido em duas seções principais: **Filmes** (*Obsessão*, *Atividade Paranormal* e *Corra!*) e **Lançamento** (*Pinóquio*), com dados consultados no **TMDB (The Movie Database)**.

Para cada obra, o usuário encontra:
* **Cartaz oficial** e **sinopse completa**.
* **Trailer oficial** incorporado diretamente na tabela via player do YouTube.
* **Elenco principal**, **data de lançamento** e **período em cartaz**.
* **Player de áudio nativo** com a narração da sinopse de cada filme.

---

## 🛠️ Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (com variáveis CSS e metodologia **BEM**)

### Por que escolhi construir com base nativa?
Optei por desenvolver este projeto utilizando **HTML5 e CSS3 puros, sem frameworks ou bibliotecas externas**, porque acredito que um bom desenvolvedor precisa dominar os fundamentos da web antes de adotar ferramentas de abstração. Essa decisão técnica traz vantagens diretas:

* **Domínio dos fundamentos:** Controle total sobre a estrutura do DOM, tabelas de dados, reprodução de mídia nativa e arquitetura de estilos.
* **Código leve e performático:** Carregamento imediato no navegador, sem dependências ou scripts pesados de terceiros.
* **Manutenibilidade:** Uso da metodologia **BEM (Block, Element, Modifier)** e variáveis CSS (`:root`), facilitando a leitura e futuras alterações visuais.

---

## ♿ Boas Práticas: HTML Semântico e `aria-label`

Durante o desenvolvimento, priorizei padrões que melhoram tanto a indexação em buscadores (**SEO**) quanto a experiência de pessoas que utilizam tecnologias assistivas:

* **HTML Semântico:** Estruturei o documento utilizando tags com significado real (`<header>`, `<main>`, `<section>`, `<footer>`) e empreguei elementos próprios de tabela (`<table>`, `<caption>`, `<thead>`, `<tbody>`, `<th scope="col">`, `<td>`) exclusivamente para organizar dados tabulares, evitando o uso genérico de `<div>`.
* **Acessibilidade com `aria-label`:** Além de textos alternativos (`alt`) descritivos nos cartazes, apliquei o atributo **`aria-label`** nas seções principais, nos players de vídeo (`<iframe>`) e nos controles de áudio (`<audio>`). Isso garante que leitores de tela informem com precisão ao usuário a qual filme cada trailer ou narração pertence.

---

## 📁 Estrutura do Projeto

```text
📦 Catalogo-Filmes-2026
 ┣ 📂 src
 ┃ ┣ 📂 audio
 ┃ ┃ ┣ 📜 Sinopse_ATIVIDADE_PARANORMAL.mp3
 ┃ ┃ ┣ 📜 Sinopse_CORRA.mp3
 ┃ ┃ ┣ 📜 Sinopse_OBSESSAO.mp3
 ┃ ┃ ┗ 📜 Sinopse_PINOQUIO.mp3
 ┃ ┣ 📂 css
 ┃ ┃ ┗ 📜 main.css
 ┃ ┗ 📂 img
 ┃   ┗ 📂 cartaz
 ┃     ┣ 📜 ATIVIDADE_PARANORMAL.png
 ┃     ┣ 📜 corra.png
 ┃     ┣ 📜 OBSESSAO.png
 ┃     ┗ 📜 pinoquio.png
 ┣ 📜 index.html
 ┣ 📜 package.json
 ┗ 📜 README.md
```

---

## 🚀 Como Executar Localmente

Siga os passos abaixo para rodar o projeto na sua máquina:

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/anacorrea-1/Catalogo-Filmes-2026.git](https://github.com/anacorrea-1/Catalogo-Filmes-2026.git)
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd Catalogo-Filmes-2026
   ```

3. **Abra no Visual Studio Code e instale a extensão Live Server:**
   * Abra a pasta do projeto no **VS Code**.
   * No menu lateral esquerdo, clique no ícone de **Extensões** (ou pressione `Ctrl + Shift + X`).
   * Pesquise por **Live Server** (publicada por *Ritwick Dey*) e clique em **Install**.

4. **Execute no navegador:**
   * No explorador de arquivos do VS Code, clique com o botão direito sobre o arquivo `index.html` e selecione **"Open with Live Server"** (ou clique em **"Go Live"** no canto inferior direito).
   * O projeto abrirá automaticamente no seu navegador padrão.

---

## 📬 Contato

Estou aberta a oportunidades de estágio e posições júnior em desenvolvimento web. Vamos nos conectar!

* **LinkedIn:** [Ana Corrêa](https://www.linkedin.com/in/anaclaracorreaoliveira/)
* **GitHub:** [@anacorrea-1](https://github.com/anacorrea-1)