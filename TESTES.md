# Testes do Dimensionador de Frota CB

Este repositório tem testes automáticos que conferem, a cada mudança no `index.html`, se o site continua calculando certo e funcionando no Microsoft Edge.

## O que é testado

| Arquivo | O que confere | Precisa instalar algo? |
|---|---|---|
| `tests/calc.test.mjs` | As contas: 20 CBs em uma frente, 26 CBs (9 + 17) em duas frentes, divisão da frota 6 + 12, 2.520 t sem meta, DF/UF (35 rodando, escalar 42), formato Horas, reserva técnica e campos inválidos. Lê o cálculo direto do `index.html`. | Não, só o Node.js |
| `tests/site.test.mjs` | O site aberto no **Microsoft Edge**: tópicos do cabeçalho, documentação, comparar com a frota, formato Horas, ciclo por trecho, DF e UF, copiar resumo, tela de celular sem rolagem lateral e desempenho (abre rápido e não trava ao digitar). | Playwright (o GitHub instala sozinho) |
| `.github/workflows/testes.yml` | Manda o GitHub rodar os dois testes sozinho a cada commit: o cálculo no Linux e o site no Windows com Edge. | Não |

## Como ver o resultado

1. Abra o repositório no GitHub e clique na aba **Actions**.
2. Cada commit aparece com um ícone:
   - **✓ verde**: tudo certo, pode usar o site.
   - **✗ vermelho**: algum teste falhou. Clique no item, depois em **Cálculo** ou **Site no Microsoft Edge**, e abra o passo em vermelho. A mensagem diz qual teste falhou e o valor que apareceu.
   - **● amarelo**: ainda rodando (leva de 1 a 3 minutos).
3. Na página inicial do repositório, o último commit também mostra o ✓ ou ✗ ao lado da mensagem.

Para rodar de novo sem mudar nada: **Actions → Testes → Run workflow**.

## Quando mudar uma regra de cálculo

Se você mudar uma regra de propósito (por exemplo, a carga padrão do CB), o teste correspondente vai falhar porque o número esperado mudou. Abra `tests/calc.test.mjs`, ache o teste com o número antigo e atualize o valor esperado no mesmo commit.

## Rodar no seu computador (opcional)

1. Instale o Node.js (versão 22 ou mais nova) em https://nodejs.org.
2. Baixe o repositório, abra um terminal na pasta e rode:

```
node --test tests/calc.test.mjs
npm install
npm run test:site
```

O segundo teste usa o Edge instalado no seu computador.
