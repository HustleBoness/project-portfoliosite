# Documentação — Atividade Prática: Meu Portfólio Web com IA + GitHub Pages

## 1. Planejamento

**Tema do site:** Portfólio profissional de estudante de Ciência da Computação com foco em tecnologia e interesse em Segurança da Informação.

**Objetivo do site:** Apresentar de forma organizada a formação, habilidades, interesses, projetos acadêmicos e canais de contato profissional.

**Público:** Recrutadores, professores, colegas de curso e profissionais da área de tecnologia.

**Estilo desejado:** Moderno, tecnológico, minimalista e responsivo, com referências visuais a interfaces de terminal.

**Cores principais:** Fundo escuro, tons neutros e verde como cor de destaque, com azul como cor secundária.

**Funcionalidades JavaScript:** Menu responsivo, modo claro/escuro, filtro de projetos, animações de entrada, botão voltar ao topo e armazenamento da preferência de tema.

---

## 2. Estrutura do projeto

- `index.html` — estrutura e conteúdo.
- `style.css` — identidade visual, layout, responsividade e animações.
- `script.js` — interatividade.
- `documentacao.md` — planejamento, registro do uso da IA e informações da entrega.

---

## 3. Três prompts utilizados

### Prompt 1 — Estrutura inicial

**Prompt:**
> Crie um site de portfólio utilizando HTML, CSS e JavaScript. O tema será um portfólio de estudante de Ciência da Computação com interesse em tecnologia e Segurança da Informação. Quero um design moderno, profissional e responsivo. O site deve possuir as seções Início, Sobre Mim, Projetos e Contato. Separe o código em index.html, style.css e script.js.

**Resposta da IA:**
A IA sugeriu uma estrutura inicial dividida em HTML para o conteúdo, CSS para a identidade visual e JavaScript para funcionalidades.

**Minha decisão:**
A estrutura foi aproveitada como base, mas os textos, cores, organização dos cards e elementos visuais foram personalizados.

### Prompt 2 — Responsividade e interação

**Prompt:**
> Melhore este portfólio para funcionar em celulares e computadores. Adicione um menu responsivo, modo claro/escuro e um botão para voltar ao topo. Mantenha o código separado em HTML, CSS e JavaScript e explique de forma simples o que cada funcionalidade faz.

**Resposta da IA:**
A IA sugeriu media queries para diferentes tamanhos de tela, um menu controlado por JavaScript, alternância de classes CSS para os temas e controle do scroll da página.

**Minha decisão:**
As sugestões foram aproveitadas e adaptadas. Também foi utilizado `localStorage` para manter a preferência de tema do usuário.

### Prompt 3 — Filtro de projetos e revisão

**Prompt:**
> Revise o código de um portfólio acadêmico e adicione um filtro de projetos por categoria. As categorias devem ser Web, Segurança e Dados. Verifique também possíveis problemas de responsividade e organização do código.

**Resposta da IA:**
A IA sugeriu utilizar atributos `data-category` nos cards e eventos de clique nos botões de filtro para ocultar ou mostrar os projetos correspondentes.

**Minha decisão:**
A funcionalidade foi implementada e integrada ao design existente. Também foram feitas alterações na apresentação dos cards e na experiência em dispositivos móveis.

---

## 4. Cinco personalizações realizadas

1. Alteração da identidade visual para um estilo tecnológico com interface semelhante a terminal.
2. Criação de uma seção de apresentação com destaque para Ciência da Computação e Segurança da Informação.
3. Criação de três cards de projetos acadêmicos com categorias diferentes.
4. Implementação de filtro de projetos por categoria.
5. Implementação de modo claro/escuro com preferência salva no navegador.
6. Implementação de menu responsivo para celulares.
7. Adição de animações de entrada e botão "voltar ao topo".

---

## 5. Problema encontrado e correção

**Problema:** O menu de navegação precisava funcionar corretamente em telas pequenas sem ocupar espaço permanentemente.

**Como resolvi:** Foi utilizado JavaScript para adicionar/remover a classe `open` no menu e CSS com media query para alterar seu comportamento em telas menores.

---

## 6. Funcionalidade JavaScript implementada

A aplicação possui várias funcionalidades JavaScript:

- menu responsivo;
- modo claro/escuro;
- persistência do tema com `localStorage`;
- filtro de projetos;
- animações de entrada com `IntersectionObserver`;
- botão voltar ao topo;
- atualização automática do ano no rodapé.

---

## 7. Texto para a entrega

**SITE:** https://SEUUSUARIO.github.io/meu-portfolio/

**REPOSITÓRIO:** https://github.com/SEUUSUARIO/meu-portfolio

**TEMA:** Portfólio profissional de estudante de Ciência da Computação com foco em tecnologia e interesse em Segurança da Informação.

**FUNCIONALIDADE:** Modo claro/escuro, menu responsivo, filtro de projetos, animações de entrada e botão voltar ao topo.

**IA UTILIZADA:** ChatGPT.

**PRINCIPAIS PROMPTS:**
1. Criação da estrutura inicial do portfólio em HTML, CSS e JavaScript.
2. Melhoria da responsividade e criação do menu e modo claro/escuro.
3. Criação do filtro de projetos e revisão do código.

**PRINCIPAL MODIFICAÇÃO QUE FIZ NO CÓDIGO:**
Personalizei a identidade visual, os textos, os projetos e a organização das seções, além de adicionar funcionalidades de filtro e persistência do tema.

**PRINCIPAL PROBLEMA QUE ENCONTREI:**
O menu precisava se adaptar corretamente a telas pequenas.

**COMO RESOLVI:**
Utilizei media queries no CSS e JavaScript para controlar a abertura e fechamento do menu responsivo.

---

## 8. Checklist antes da publicação

- [ ] Substituir `Seu Nome` pelo nome que será exibido publicamente.
- [ ] Substituir os links do GitHub e LinkedIn pelos links reais.
- [ ] Substituir `seuemail@example.com` por um e-mail profissional.
- [ ] Revisar os textos dos projetos para refletirem exatamente seus trabalhos.
- [ ] Criar o repositório `meu-portfolio` no GitHub.
- [ ] Enviar `index.html`, `style.css`, `script.js` e `documentacao.md`.
- [ ] Ativar o GitHub Pages.
- [ ] Abrir o endereço publicado e testar em outro navegador.
- [ ] Testar o menu, o modo claro/escuro, os filtros e o botão voltar ao topo.
- [ ] Testar a visualização em celular.
- [ ] Conferir se nenhuma informação pessoal sensível foi publicada.
- [ ] Colocar os links finais no texto de entrega.
