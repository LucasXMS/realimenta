# Site do projeto: desperdício de alimentos (ReAlimenta)

Site acadêmico da equipe da UCSal (Ciência, Natureza e Sociedade, Profa. Janine Melo) que apresenta o problema do desperdício de alimentos, os objetivos, a plataforma proposta e a metodologia. Ele tem duas páginas:

| Página | Para que serve |
|---|---|
| `index.html` | Apresentação do trabalho, em uma página só, para rolar |
| `prototipo.html` | Demonstração de como a plataforma funcionaria, com **dados fictícios** |

O site não usa internet, servidor nem instalação. Funciona direto do computador e também pode ser publicado de graça no GitHub Pages.

---

## 1. Como abrir

1. Abra a pasta do site.
2. Dê **dois cliques** em `index.html`. Ele abre no navegador.
3. Para ver a demonstração, clique em **Ver demonstração** no topo da página (ou abra `prototipo.html`).

**Sem internet também funciona.** Só as fontes de letra mudam: sem conexão, o navegador usa as fontes do próprio computador.

**Dicas para a apresentação no projetor**

- Use um navegador atualizado (Chrome, Edge ou Firefox).
- **F11** liga e desliga a tela cheia.
- **Ctrl +** e **Ctrl −** aumentam e diminuem o zoom. **Ctrl 0** volta ao normal.
- Antes de apresentar, abra a demonstração e clique em **Restaurar dados de exemplo** (veja a seção 6).

```

| Seção no site | Busque por |
|---|---|
| Início (título e frase de abertura) | `6.1 INÍCIO` |
| O problema (números, Brasil, cadeia) | `6.2 O PROBLEMA` |
| Da linha ao ciclo (economia circular, Meta 12.3, pergunta norteadora) | `6.3 DA LINHA AO CICLO` |
| Objetivos | `6.4 OBJETIVOS` |
| A plataforma proposta (inclui as dicas educativas) | `6.5 A PLATAFORMA PROPOSTA` |
| Metodologia (as seis etapas) | `6.6 METODOLOGIA` |
| Avaliação e viabilidade | `6.7 AVALIAÇÃO E VIABILIDADE` |
| Rodapé | `RODAPÉ` |

---

## 2. Dados da demonstração

- **Tudo na demonstração é fictício**: estabelecimentos, instituições, excedentes e descartes. Os bairros de Salvador foram usados só para dar contexto local.
- O que você cadastra fica salvo **só no navegador daquele computador**. Não vai para a internet nem aparece para outras pessoas.
- **Restaurar dados de exemplo** (faixa laranja no topo da demonstração) volta ao histórico fictício de 8 semanas, terminando no dia de hoje.
- **Apagar tudo** remove todos os excedentes e descartes. Os cadastros fictícios continuam.
- Se ninguém mexeu nos dados, eles são **gerados de novo automaticamente a cada dia**, para a demonstração nunca aparecer "vencida". Se alguém cadastrou algo, os dados ficam como estão até alguém clicar em **Restaurar dados de exemplo**.
- Os nomes dos estabelecimentos e instituições fictícios ficam em `js/dados-demo.js`, no início do arquivo. Se forem trocados, mantenha nomes obviamente inventados.

---


## 3. Estrutura de pastas

```
/
├── index.html          → página de apresentação
├── prototipo.html      → demonstração com dados fictícios
├── README.md           → este guia
├── css/
│   ├── base.css        → cores, fontes e ajustes gerais
│   ├── layout.css      → cabeçalho, seções e rodapé
│   ├── componentes.css → cartões, botões, diagramas etc.
│   └── prototipo.css   → visual da demonstração
├── js/
│   ├── config.js       → NOME DA PLATAFORMA e STATUS DAS ETAPAS (edite aqui)
│   ├── dados-demo.js   → cadastros fictícios e gerador do histórico
│   ├── graficos.js     → desenho dos gráficos
│   ├── main.js         → interações da página inicial
│   └── prototipo.js    → funcionamento da demonstração
└── assets/
    ├── icones/         → ícone da aba do navegador
    └── img/            → coloque aqui o logo-ucsal.png
