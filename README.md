# 📚 OpenShelf

Biblioteca virtual feita só com **HTML, CSS e JavaScript**, com busca, listas pessoais, filtro por gênero, preferências de leitura, modo claro e escuro e leitor de PDF.

> Projeto acadêmico da disciplina de Desenvolvimento de Interfaces. A interface foi inspirada na Biblioteca Virtual da Pearson e desenvolvida com apoio de IA (Vibe Coding).

![Tela inicial do OpenShelf](https://carlosfarias-2954.github.io/OpenShelf---Desenvolviemnto-de-Interface/)

## ✨ Funcionalidades

- **Navegação lateral:** Início, Acervo, Gêneros, Minhas Listas, Continuar Lendo, Sugestões de Leitura e Livros Lidos.
- **Busca** por título ou autor, com resultados na hora.
- **Carrosséis** de livros (Sugestões de leitura, Adicionados Recentemente e Trending), com setas que rolam a lista.
- **Minha Lista:** o ícone de coração ao lado de cada livro salva e remove o título.
- **Explorar por gênero:** botões de filtro com a quantidade de livros de cada gênero.
- **Janela do livro:** mostra os dados do livro, o gênero e os formatos, com os botões *Ler agora*, *Adicionar à lista* e *Marcar como lido*.
- **Preferências de leitura** em duas etapas (Estilo Profissional e Estilo Literário). Ao salvar, as sugestões passam a priorizar as áreas escolhidas.
- **Citação do dia:** compartilhar (copia o link), curtir e ir para a página do livro.
- **Leitor de PDF:** em *Ana Karenina*, o botão *Ler agora* abre o livro em uma janela, com opção de abrir em nova aba. O livro vai automaticamente para *Continuar Lendo*, com o mais recente no topo.
- **Modo claro e escuro:** começa pelo tema do sistema e guarda a sua escolha.
- **Responsivo:** o layout se adapta a computador, tablet e celular.
- **Dados salvos no navegador** (`localStorage`): lista, livros em leitura, lidos, preferências e tema.

## 🛠️ Tecnologias

- **HTML5:** estrutura da página, janelas com o elemento `<dialog>` e leitor de PDF com `<iframe>`.
- **CSS3:** variáveis, função `light-dark()` para os temas, flexbox, grid e media queries.
- **JavaScript:** dados dos livros em um array de objetos, renderização das telas, busca, filtros, janelas e `localStorage`.

## 📁 Estrutura

```
openshelf/
├── index.html      # estrutura da página
├── style.css       # estilos, temas e responsividade
├── script.js       # dados dos livros e toda a lógica
├── capas/          # capas dos livros (.jpg, um arquivo por livro)
└── livros/         # PDFs disponíveis para leitura
```

## 🚀 Como executar

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` no navegador.

Não precisa instalar nada. As pastas `capas/` e `livros/` precisam ficar ao lado do `index.html`, senão as capas não aparecem e o PDF não abre.

## ➕ Como adicionar um livro

No `script.js`, acrescente um objeto na lista de livros (`B`) com os campos `id`, `t` (título), `a` (autor), `c` e `f` (cores da capa), `fm` (formatos), `r` e `n` (nota e quantidade de avaliações) e `s` (seção onde aparece: `sug`, `new`, `trend` ou `acervo`). Depois:

- Coloque a capa em `capas/<id>.jpg`.
- Defina o gênero do livro na lista `G`.
- Para liberar a leitura, coloque o PDF em `livros/` e registre-o em `PDF`.

## ⚠️ Observações

- O site não tem login nem servidor: os dados do usuário ficam só no navegador de cada pessoa.
- As capas e o PDF são materiais de exemplo, usados apenas para fins educacionais.
- Só o livro *Ana Karenina* tem PDF. Nos demais, o botão *Ler agora* avisa que ainda não há arquivo.

## 🔮 Próximos passos

- Login de usuários e lista salva em um servidor.
- PDFs para todos os livros e controle da página em que o usuário parou.
- Tradução real dos textos ao trocar o idioma.
- Avaliações por estrelas feitas pelo usuário.

## 👥 Autores

- [Nome(s) do(s) aluno(s)]

Professor(a): [Nome do professor]

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE`. As capas e o PDF não estão cobertos por essa licença.
