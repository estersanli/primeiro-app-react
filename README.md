# Primeiro App React

Aplicação desenvolvida como atividade prática de introdução ao React com Vite. O projeto apresenta componentes funcionais, JSX, passagem de propriedades (props) e renderização de listas.

## Tecnologias

- React
- JavaScript
- JSX
- Vite
- CSS

## Estrutura de pastas

```text
primeiro-app-react/
├── index.html
├── package.json
├── README.md
└── src/
    ├── main.jsx
    ├── styles.css
    └── components/
        ├── App/
        │   └── App.jsx
        ├── Card/
        │   └── Card.jsx
        ├── Footer/
        │   └── Footer.jsx
        ├── Header/
        │   └── Header.jsx
        └── Lista/
            └── Lista.jsx
```

## Como executar

É necessário ter Node.js e npm instalados.

1. Clone o repositório:
   ```bash
   git clone https://github.com/estersanli/primeiro-app-react.git
   ```
2. Entre na pasta:
   ```bash
   cd primeiro-app-react
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```
5. Para verificar a versão de produção:
   ```bash
   npm run build
   ```

## Conceitos aplicados

- **Componentes funcionais:** Header, Footer, Card, Lista e App foram criados como funções que retornam JSX.
- **JSX:** permite descrever a estrutura da interface usando uma sintaxe semelhante ao HTML dentro do JavaScript.
- **Props:** o componente Card recebe `title`, `description` e `tag`; o componente Lista recebe um array pela propriedade `itens`.
- **Renderização de listas:** Lista utiliza `.map()` para transformar cada elemento do array em um item `<li>`, com uma propriedade `key` para identificar cada elemento.

## Reflexão: abordagem imperativa e declarativa

Na abordagem imperativa, o programador descreve passo a passo como a interface deve ser modificada, manipulando elementos diretamente. Já na abordagem declarativa, utilizada pelo React, descrevemos como a interface deve aparecer de acordo com os dados e estados da aplicação. Isso facilita a organização, a manutenção e a reutilização do código, pois o React cuida das atualizações necessárias quando os dados mudam.

## Virtual DOM

O Virtual DOM é uma representação da estrutura da interface mantida pelo React em memória. Quando ocorre uma atualização, o React compara a nova representação com a anterior e identifica quais partes precisam ser atualizadas na interface real. Esse processo ajuda a organizar as atualizações e evita que o desenvolvedor precise manipular manualmente cada elemento do DOM.

---

Atividade acadêmica de introdução ao desenvolvimento de aplicações com React.
