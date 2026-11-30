# Plano de Testes Web

## Escopo
* **O que será testado:** Páginas principais, fluxos de navegação, formulários/botões, responsividade e desempenho.
* **O que não será testado:** Funcionalidades externas fora do código do repositório, testes de carga em larga escala ou banco de dados de produção.

## Critérios de Aceitação
* **Aprovado:** Sem erros críticos no console, layout sem quebra em desktop e mobile, e melhoria ou manutenção saudável nos indicadores do Lighthouse.
* **Reprovado:** Botões ou links quebrados, sobreposição/corte de elementos em telas menores, contraste insuficiente ou lentidão crítica.

## Ambiente de Testes
* **Navegadores:** Google Chrome e Mozilla Firefox (versões atuais).
* **Dispositivos:** Desktop (ex.: 1366x768 / 1920x1080) e Mobile (ex.: 375x812 via Device Mode no DevTools).

## Tipos de Testes
* **Usabilidade e Acessibilidade:** Navegação intuitiva, contraste de cores e estrutura de tags/semântica.
* **Design / Responsividade:** Adaptação de layout e fontes em resoluções mobile e desktop.
* **Performance:** Métricas de carregamento e otimização (Lighthouse).
