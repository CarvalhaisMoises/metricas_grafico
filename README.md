# Simulador de Métricas de Conteúdo

Projeto web simples para registrar três tipos de interação de uma publicação e visualizar os resultados em um gráfico.

## Funcionalidades

- Formulário para informar curtidas, comentários e compartilhamentos.
- Validação de valores inteiros não negativos.
- Cálculo do total de interações.
- Cálculo da média entre as três categorias informadas.
- Gráfico de barras responsivo com Chart.js.
- Mensagem de orientação quando os dados estão ausentes ou inválidos.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- [Chart.js](https://www.chartjs.org/) para visualização dos dados

## Como executar

1. Baixe ou clone este repositório.
2. Abra a pasta `Projeto Métricas`.
3. Abra o arquivo `index.html` em um navegador.
4. Preencha os três campos e selecione **Calcular engajamento**.

É necessária uma conexão com a internet para carregar a biblioteca Chart.js pelo CDN.

## Estrutura

```text
metricas_grafico/
├── README.md
└── Projeto Métricas/
    ├── index.html
    └── metrica.html
```

## Observação sobre o cálculo

A média exibida é a média aritmética entre as quantidades de curtidas, comentários e compartilhamentos. Ela não representa uma taxa percentual de engajamento, pois o projeto não recebe o número de visualizações ou alcance da publicação.

## Melhorias futuras

- Permitir comparar mais de uma publicação.
- Salvar ou exportar os resultados.
- Adicionar filtros por período.
