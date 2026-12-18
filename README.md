# Frontend Mentor - Solução do componente Product preview card

Esta é uma solução para o [desafio Product preview card component do Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Os desafios do Frontend Mentor ajudam você a melhorar suas habilidades de programação construindo projetos realistas.

## Índice

- [Frontend Mentor - Solução do componente Product preview card](#frontend-mentor---solução-do-componente-product-preview-card)
  - [Índice](#índice)
  - [Visão geral](#visão-geral)
    - [O desafio](#o-desafio)
    - [Captura de tela](#captura-de-tela)
    - [Links](#links)
  - [Meu processo](#meu-processo)
    - [Construído com](#construído-com)
    - [O que eu aprendi](#o-que-eu-aprendi)
    - [Desenvolvimento contínuo](#desenvolvimento-contínuo)
    - [Recursos úteis](#recursos-úteis)
    - [Colaboração com IA](#colaboração-com-ia)
  - [Autor](#autor)

## Visão geral

### O desafio

Os usuários devem ser capazes de:

- Ver o layout ideal de acordo com o tamanho da tela do dispositivo
- Ver os estados de hover e focus dos elementos interativos

### Captura de tela

**Desktop**

![Captura de tela do Product preview card no desktop](./src/assets/images/screenshot-desktop.jpg)

**Mobile**

![Captura de tela do Product preview card no mobile](./src/assets/images/screenshot-mobile.jpg)

### Links

- URL da solução: [Repositório no GitHub](https://github.com/bruno-b-neves/product-preview)
- URL do site no ar: [bruno-b-neves.github.io/product-preview](https://bruno-b-neves.github.io/product-preview/)

## Meu processo

### Construído com

- Marcação semântica em HTML5
- Propriedades personalizadas do CSS (design tokens em um arquivo `tokens.css` separado)
- Flexbox
- Fluxo de trabalho mobile-first
- Tipografia fluida com `clamp()`
- Fontes variáveis locais (Montserrat e Fraunces) com `@font-face`
- Imagens responsivas com `srcset`
- [Lucide](https://lucide.dev/) - Ícone do carrinho em SVG
- [GitHub Actions](https://github.com/features/actions) + [GitHub Pages](https://pages.github.com/) - Deploy automático a cada push na `main`

### O que eu aprendi

Neste projeto separei os valores de design (cores, tamanhos de fonte, espaçamentos e bordas) em um arquivo `tokens.css`. Assim o `styles.css` só usa variáveis, e mudar uma cor ou um espaçamento passa a ser alterar uma linha só:

```css
:root {
    --color-primary-500: hsl(158, 36%, 37%);
    --color-primary-700: hsl(158, 42%, 18%);

    --space-16: 1rem;
    --radius-lg: 0.75rem;
}
```

Também pratiquei tipografia fluida com `clamp()`, que faz o título crescer junto com a tela sem precisar de vários breakpoints:

```css
.title {
    font-size: clamp(var(--font-size-3xl), 1.25rem + 0.8333vw, var(--font-size-5xl));
    line-height: 1.05;
}
```

E usei a sintaxe de intervalo nas media queries, que acho bem mais legível que `min-width`. No mobile o card fica empilhado em coluna e, a partir de `48em`, vira uma linha com a imagem ao lado do conteúdo:

```css
@media (width >= 48em) {
    .card {
        flex-direction: row;
        max-width: 37.5rem;
    }
}
```

Por fim, aprendi a publicar o projeto no GitHub Pages com um workflow do GitHub Actions, de modo que cada push na `main` atualiza o site automaticamente.

### Desenvolvimento contínuo

Em projetos futuros quero focar em:

- **Estados de foco:** adicionar um `:focus-visible` bem visível no botão, e não só o `:hover`, para quem navega pelo teclado.
- **Imagens responsivas:** usar o elemento `<picture>` com `<source media="...">` para trocar a imagem do mobile pela do desktop, já que o `srcset` sozinho deixa a escolha para o navegador.
- **Acessibilidade:** escrever textos alternativos mais descritivos e marcar ícones decorativos com `aria-hidden="true"`.
- **HTML mais enxuto:** evitar elementos vazios e escolher melhor entre `section`, `article` e `div` dentro de um componente pequeno.

### Recursos úteis

- [MDN - clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Me ajudou a entender como montar a tipografia fluida com valor mínimo, ideal e máximo.
- [MDN - Usando propriedades personalizadas do CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - Usei como base para organizar os design tokens.
- [MDN - O elemento picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) - Referência para trocar a imagem entre mobile e desktop, que quero aplicar nos próximos projetos.
- [Documentação do GitHub Pages](https://docs.github.com/en/pages) - Me ajudou a configurar a publicação do site.

### Colaboração com IA

- **Ferramenta usada:** Claude.
- **Como usei:** para descobrir por que o GitHub Pages estava retornando 404 logo depois de ativado, para traduzir o template do README para o português e para tirar a captura de tela do site publicado.
- **O que funcionou bem:** o diagnóstico do 404, que apontou que o repositório estava certo e que faltava o deploy terminar, e a organização do README.
- **O que não funcionou tão bem:** a IA não tinha acesso ao meu editor, então precisei copiar os arquivos gerados para o projeto manualmente.

## Autor

- GitHub - [@bruno-b-neves](https://github.com/bruno-b-neves)
