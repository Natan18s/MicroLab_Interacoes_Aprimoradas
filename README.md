# MicroLab — Microinterações & Scroll Moderno <sup><strong>v14</strong></sup>

O MicroLab é um laboratório interativo de componentes e padrões de interface. Explore demonstrações que mostram como pequenas respostas visuais e animações podem tornar uma experiência web mais clara, expressiva e agradável.

O projeto é uma página estática e responsiva: o HTML, CSS e JavaScript estão reunidos em [`index.html`](index.html), sem dependências de frameworks ou processo de build.

## O que você encontra

As demonstrações seguem a jornada de descoberta e uso de um produto:

1. **Primeira impressão e interações visuais** — movimento, gestos e detalhes responsivos que apresentam a experiência.
2. **Acesso, cadastro e autenticação** — um atalho para o login completo e exemplos de formulários, entrada e validação.
3. **Navegação e menus** — abas, busca expansível, command palette, paginação e navegação lateral.
4. **Botões e ações** — toggles, confirmações, ripple, estados de envio, desfazer e menus de ação.
5. **Feedback e carregamento** — skeletons, indicadores de digitação, validação, progresso e estados vazios.
6. **Layout, listas e tipografia** — Bento Grid, masonry, árvore hierárquica e revelação de conteúdo.
7. **Scroll e storytelling** — parallax, elementos sticky, rolagem horizontal e animações acionadas pela rolagem.
8. **Dados e gamificação** — visualizações e feedback para dados e progresso.
9. **E-commerce** — interações de compra, carrinho, filtros e visualização rápida.

O índice técnico apresenta **Total: 116 termos técnicos**, com busca e ordenação, e leva diretamente à demonstração relacionada. O total é calculado automaticamente a partir da quantidade de cards da página, começando com `Total:` e mostrando os termos encontrados. A página também inclui navegação entre capítulos, uma paleta de comandos e controles que respondem a mouse, teclado e toque. Em dispositivos móveis, o layout se adapta à largura da tela; as animações respeitam a preferência do sistema por movimento reduzido.

## Padrão dos cards e inclusão de novos termos

Cada card apresenta, nesta ordem, a localização no site (capítulo e aba), o número do card junto ao termo técnico e uma descrição breve do que o termo faz. O índice técnico usa a mesma numeração e é gerado a partir desses dados no HTML.

Ao criar um card:

1. Escolha o capítulo cujo título melhor corresponde à demonstração e adicione o card ao final da lista desse capítulo. Não insira cards no meio da lista, para preservar a numeração dos cards existentes.
2. Conte os cards daquele capítulo e use o próximo número disponível no formato `capítulo.card` (por exemplo, `1.26` para o 26º card do capítulo 1).
3. Preencha a localização com o capítulo correto, o título do termo no formato `1.26 · Nome do termo` e uma descrição curta. Mantenha esses dados dentro de `.demo-meta` no card.
4. Use o mesmo número no atributo `data-card-number`. O índice, a busca, a ordenação e os links para os cards são montados automaticamente; não é necessário adicionar uma entrada manual ao índice.

Numeração atual por capítulo:

| Capítulo | Cards |
| --- | --- |
| 1. Primeira impressão e interações visuais | `1.1`–`1.26` |
| 2. Acesso, cadastro e autenticação | `2.1`–`2.20` |
| 3. Navegação e menus | `3.1`–`3.10` |
| 4. Botões e ações | `4.1`–`4.21` |
| 5. Feedback e carregamento | `5.1`–`5.13` |
| 6. Layout, listas e tipografia | `6.1`–`6.7` |
| 7. Scroll e storytelling | `7.1`–`7.3` |
| 8. Dados e Gamificação | `8.1`–`8.11` |
| 9. E-commerce | `9.1`–`9.5` |

## Novos padrões técnicos

Esta versão cobre os seguintes padrões:

- **State Transitions** — `transition`, `cubic-bezier`, `transform` e `opacity`.
- **Focus Ring / Focus-Visible** — `:focus-visible` e box-shadow glow.
- **Floating Labels** — `transform: translateY() scale()`.
- **Password Visibility Toggle** — alternância de `type="password"` para `type="text"`.
- **Inline Validation** — feedback em tempo real com `onBlur` / `onInput`.
- **Hover Lift / Elevation** — `transform: translateY(-1px)`.
- **Active Press / Tactile Feedback** — `transform: scale(0.98)`.
- **Loading State & Spinner** — `@keyframes spin`, bloqueio de envio e debounce.
- **Staggered Reveal** — `opacity`, `translateY` e `animation-delay`.
- **Shake Animation** — `@keyframes shake` para feedback de erro.
- **Toast / Error Banner** — alerta dinâmico com `aria-live`.
- **Reduced Motion** — `@media (prefers-reduced-motion: reduce)`.

## Como abrir

Não é necessário instalar nada. Baixe ou clone o repositório e abra `index.html` em um navegador moderno, no computador ou celular. Para servir a página localmente, qualquer servidor estático pode usar a pasta raiz do projeto.

Algumas demonstrações usam imagens do serviço externo [Picsum Photos](https://picsum.photos), então essas imagens precisam de conexão com a internet. O restante do site está no próprio arquivo.

## Publicar com GitHub Pages

O arquivo `index.html` na raiz pode ser usado como página inicial do GitHub Pages:

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/(root)`, depois salve.

Após a publicação, o GitHub Pages fornecerá o endereço do site na própria seção Pages.

## Tecnologias

- HTML semântico
- CSS moderno, animações e layouts responsivos
- JavaScript nativo para as demonstrações interativas
- Sem dependências externas de bibliotecas ou etapa de compilação

## Histórico resumido das últimas versões

- **v14** — Reorganiza os capítulos na ordem de descoberta e uso de um site, inclui um card de acesso ao login completo e remove o resumo ilustrativo da tela de login.
- **v13** — Adiciona navegação institucional no rodapé da página principal e da página de login, com links legais, Octocat, copyright de 2026 e opção de cookies.
- **v12** — Adiciona à navegação principal um link para acessar `login.html`.
- **v11** — Atualiza o índice para mostrar o total automático de cards e inclui os padrões recentes de estados, foco, formulários, feedback e movimento reduzido.
- **v10** — Padroniza a numeração dos cards por capítulo e documenta como incluir novos termos no índice.

Ao atualizar o projeto, a LLM deve revisar as alterações feitas, aumentar a versão no cabeçalho e neste README e atualizar esta lista para manter apenas as cinco versões mais recentes.
