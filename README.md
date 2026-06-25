# Horizonte Viagens — Projeto de exemplo: Container Queries

Projeto desenvolvido como exemplo prático para o artigo **"Container Queries: condições CSS baseadas no espaço do componente"**, publicado na plataforma [DevMedia](https://www.devmedia.com.br).

---

## Sobre o projeto

A Horizonte Viagens é uma página de agência de viagens com layout de duas colunas. Ela é usada para demonstrar o funcionamento do **container queries**, recurso do CSS que permite definir condições de exibição com base no espaço disponível no elemento pai de um componente.

Na página, o card de destino aparece na coluna da esquerda com mais espaço e na coluna da direita com menos espaço. Os dois cards usam o mesmo HTML e o mesmo CSS. O container queries é o que permite que cada um tenha um layout diferente sem a necessidade de classes ou seletores adicionais.

---

## Demonstração

**Card na coluna da esquerda — layout horizontal**
O `card-wrapper` tem espaço suficiente para atender a condição `min-width: 420px`. O card exibe a imagem ao lado das informações.

**Card na coluna da direita — layout vertical**
O `card-wrapper` tem menos de `420px`. A condição não é atendida e o card permanece com a imagem acima das informações.

---

## Tecnologias

- HTML5
- CSS3
- Container Queries (`container-type` e `@container`)
- Google Fonts (Playfair Display e Inter)

---

## Estrutura de arquivos

```
horizonte-viagens/
├── index.html
├── style.css
└── assets/
    ├── Lisboa.jpg
    ├── Tokyo.jpg
    ├── Cancun.jpg
    └── Santorini.jpg
```

---

## Como executar

Faça o download ou clone o repositório e abra o arquivo `index.html` diretamente no navegador. Nenhuma dependência ou instalação é necessária.

```bash
git clone https://github.com/seu-usuario/horizonte-viagens.git
```

---

## O recurso em destaque

```css
/* Declaração do container de referência */
.card-wrapper {
  container-type: inline-size;
}

/* Condição baseada no espaço do container */
@container (min-width: 420px) {
  .card-destino {
    display: flex;
    flex-direction: row;
  }
}
```

O `container-type: inline-size` informa ao navegador que o `.card-wrapper` será usado como referência de largura. O `@container` define a condição: quando o `.card-wrapper` tiver pelo menos `420px`, o card passa para o layout horizontal.

---

## Suporte nos navegadores

O container queries está disponível no Chrome, Firefox, Safari e Edge desde 2023, com suporte estável em todos os navegadores modernos.

---

## Artigo relacionado

[Container Queries: condições CSS baseadas no espaço do componente — DevMedia]([https://www.devmedia.com.br](https://www.devmedia.com.br/container-queries-condicoes-css-baseadas-no-espaco-do-componente/44891))
