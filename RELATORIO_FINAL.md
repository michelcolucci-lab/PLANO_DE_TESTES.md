
# 1. Resumo Executivo

Este relatório consolida os resultados das auditorias de **Performance, Acessibilidade, Usabilidade e Design Responsivo** realizadas na aplicação **Loja Super Tech** via GitHub Pages.  

Durante a fase inicial de testes, foram identificadas falhas críticas de contraste de cores, corte horizontal de elementos, inconsistência visual nos botões de compra e ausência de dimensões explícitas nas imagens. Após o registro das *Issues* no GitHub, a equipe realizou correções estruturais no HTML e CSS, incluindo o ajuste das barras de navegação/layout e a adição e configuração adequada das imagens dos produtos.

-

# 2. Comparativo de Indicadores — Google Lighthouse (Antes vs. Depois)

As auditorias foram executadas utilizando o **Google Lighthouse (Chrome DevTools)** nos ambientes **Mobile** e **Desktop**.

# 2.1. Ambiente Mobile

| Métrica / Categoria | Antes das Correções | Depois das Correções | Evolução / Observação |
| :--- | :---: | :---: | :--- |
| **Performance** | `75` | `[Insira a nota]` | Redução de deslocamento de layout (CLS) e ajuste de imagens |
| **Accessibility** | `93` | `[Insira a nota]` | Correção de contraste no menu e botões + adição de `alt` e `lang` |
| **Best Practices** | — | `[Insira a nota]` | Padronização semântica HTML5 |
| **SEO** | — | `[Insira a nota]` | Inclusão de meta `viewport` e estruturação de títulos |

#2.2. Ambiente Desktop

| Métrica / Categoria | Antes das Correções | Depois das Correções | Evolução / Observação |
| :--- | :---: | :---: | :--- |
| **Performance** | `89` | `[Insira a nota]` | Otimização de carregamento e dimensões de mídia |
| **Accessibility** | `93` | `[Insira a nota]` | Contraste ajustado para padrão WCAG AA/AAA |
| **First Contentful Paint (FCP)** | `0.2 s` | `[Insira o tempo]` | Renderização inicial rápida |
| **Largest Contentful Paint (LCP)** | `1.9 s` | `[Insira o tempo]` | Carregamento do elemento principal otimizado |
| **Total Blocking Time (TBT)** | `0 ms` | `[Insira o tempo]` | Sem bloqueio da thread principal |
| **Cumulative Layout Shift (CLS)** | `0.088` | `[Insira o valor]` | Estabilidade visual garantida com `width` e `height` |

-

# 3. Matriz de Bugs e Melhorias Encontrados (Issues)

| ID | Título da Issue | Categoria | Ambiente | Severidade | Status |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **#01** | `[Acessibilidade] Baixo contraste nos links do menu superior e no botão "Clique Aqui"` | Acessibilidade | Mobile / Desktop | Alta | Resolvida |
| **#02** | `[Design] Barra superior e tabela "Comparativo de Modelos" cortadas na lateral direita` | Design / Responsividade | Mobile / Desktop | Alta | Resolvida |
| **#03** | `[UX] Inconsistência visual e de fluxo entre os botões de compra dos cards de produtos` | Usabilidade / UX | Mobile / Desktop | Média | Resolvida |
| **#04** | `[Performance/UI] Imagens dos produtos sem atributos width/height e falhas de exibição` | Performance / UI | Mobile / Desktop | Média | Resolvida |
| **#05** | `[Conteúdo] Texto em inglês ("continuous heavy usage") misturado com português na tabela` | UX / Conteúdo | Mobile / Desktop | Baixa | Resolvida |

-

# 4. Detalhamento das Correções Aplicadas

1. *Ajuste das Barras e Responsividade (`style.css`):**
   - Aplicação de `box-sizing: border-box` e ajuste na barra de navegação superior (`.top-bar`) para evitar sobreposição do conteúdo e estouro da largura da tela em dispositivos móveis.
   - Implementação de contêiner com rolagem horizontal segura (`.tabela-responsiva`) na tabela *Comparativo de Modelos*, eliminando o corte da coluna *Garantia*.
   - Substituição de larguras fixas nos cards por layout flexível (`flex-wrap: wrap`).

2. *Adição e Otimização de Imagens (`index.html`):**
   - Inclusão e correção das imagens dos produtos (*Notebook Ultra Pro* e *Fone Bluetooth Noise Cancelling*) com caminhos válidos.
   - Definição explícita dos atributos `width`, `height` e descrições `alt` para melhorar a acessibilidade em leitores de tela e zerar o deslocamento de layout (CLS).

3. *Padronização de Contraste e Interface (UI/UX):**
   - Alteração das cores da barra de navegação, subtítulos e botões de ação para garantir legibilidade completa.
   - Padronização dos botões de compra nos cards de produtos e tradução integral dos textos da tabela comparativa para o português.

-

# 5. Conclusão

Os testes realizados permitiram identificar gargalos reais de usabilidade, acessibilidade e layout responsivo que comprometiam a experiência do usuário, principalmente em telas menores. Com o ajuste das barras de navegação/layout, a correção das imagens e a melhoria no contraste visual, a aplicação atingiu os critérios de aceitação definidos no `PLANO_DE_TESTES.md`.
