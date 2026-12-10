# Relume Kit Standards

Projeto desenvolvido durante o curso de front-end, focado na construção de componentes de marketing padronizados com **HTML5** e **CSS3** (Flexbox), inspirados na biblioteca de layouts **Relume Kit**.

## Componentes Implementados

| Categoria | Componente | Arquivo | Descrição |
| :--- | :--- | :--- | :--- |
| **Navbars** | Navbar One | `marketing-components/navbars/one.html` | Barra de navegação com logo à esquerda, links com dropdown e dois botões de ação à direita. |
| **Navbars** | Navbar Two | `marketing-components/navbars/two.html` | Barra de navegação com logo à esquerda, menu centralizado com dropdown e botão CTA à direita. |
| **Hero Headers** | Hero Header One | `marketing-components/hero-headers/one.html` | Seção hero temática (*Pokémon Legends: Z-A*) com imagem de fundo, efeito `backdrop-filter: blur`, textos e botões CTA. |
| **Contact** | Contact Sixteen | `marketing-components/contact/sixteen.html` | Seção de contato com título, descrição, canais de atendimento (e-mail, telefone e endereço) e imagem ilustrativa. |
| **Footers** | Footer Seven | `marketing-components/Footers/seven.html` | Rodapé com logo, menu de navegação superior centralizado e barra inferior com copyright e links legais. |

## Estrutura do Projeto

```text
relume-kit-standards/
├── README.md
└── marketing-components/
    ├── Footers/
    │   ├── seven.html
    │   ├── assets/images/
    │   └── styles/
    │       ├── reset.css
    │       └── seven.css
    ├── contact/
    │   ├── sixteen.html
    │   ├── assets/images/
    │   └── styles/
    │       ├── reset.css
    │       └── sixteen.css
    ├── hero-headers/
    │   ├── one.html
    │   ├── assets/images/
    │   └── styles/
    │       ├── reset.css
    │       └── one.css
    └── navbars/
        ├── one.html
        ├── two.html
        └── assets/images/
```

## Tecnologias Utilizadas

- **HTML5** (estrutura semântica com `header`, `nav`, `main`, `aside`, `section` e `footer`)
- **CSS3** (Flexbox, reset global, `backdrop-filter` e estilização modular)
- **Google Fonts** (família tipográfica *Roboto*)

## Como Visualizar

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   ```
2. Acesse a pasta do projeto e abra qualquer arquivo `.html` diretamente no navegador (ou utilize a extensão **Live Server** no VS Code).
