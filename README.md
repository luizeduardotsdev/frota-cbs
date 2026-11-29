# Dimensionador de Frota CB

[![Testes](https://github.com/luizeduardotsdev/frota-cbs/actions/workflows/testes.yml/badge.svg)](https://github.com/luizeduardotsdev/frota-cbs/actions/workflows/testes.yml)

Calculadora para a operação de transporte na mineração: diz **quantos CBs (caminhões basculantes) colocar na pista** para fechar a meta de toneladas dentro do prazo, a partir do tempo de ciclo. Funciona com uma frente ou com várias frentes abastecendo o mesmo destino e informa quantos CBs ficam em cada uma.

**Acesse:** https://luizeduardotsdev.github.io/frota-cbs/

---

## Para que serve

Na sala de controle, decidir quantos CBs escalar em cada frente precisa ser rápido e certo. O Dimensionador troca a conta de cabeça e a planilha improvisada por um número claro, que dá para conferir e passar para a equipe em segundos.

É uma ferramenta de planejamento: parte do ciclo informado e não enxerga fila, quebra de equipamento ou trânsito na rampa. Para cobrir essas variações, use a margem de erro, a DF e a UF.

## Funcionalidades

**Várias frentes**
- Meta de cada frente em toneladas ou em % da meta total (ex.: 50% rejeito, 50% estéril).
- Modo **Não tenho meta no prazo**: calcula quanto a frota produz mantendo os percentuais.
- CBs necessários por frente, até 8 frentes, cada uma com cor própria.

**Uma frente**
- CBs necessários, viagens por CB e comparação entre viagens completas e fracionadas.
- Acompanhamento do turno: ritmo atual, ritmo necessário, projeção e reforço.
- Indicadores, quanto vale cada minuto de ciclo e meta hora a hora.

**Em qualquer tópico**
- **Tempo de ciclo** em Decimal (1,5) ou em Horas (1:30).
- **Montar ciclo por trecho**: fila e manobra na carga, carregamento, viagem cheio, fila e basculamento na descarga e viagem vazio. Mostra o trecho que mais pesa.
- **Comparar com a minha frota** (opcional): diz se a frota fecha a meta, quanto falta e como dividir os CBs entre as frentes.
- **Ajustes avançados**: disponibilidade física (DF), utilização (UF), carga por CB (35 t por padrão), eficiência e reserva técnica.
- Margem de erro do ciclo e regra de cálculo (viagens completas ou fracionadas).
- **Copiar resumo** em texto simples, pronto para colar no WhatsApp, Teams ou e-mail.
- **Cenários**: guarda até 12 conjuntos de valores com nome (ex.: Turno A, Chuva).
- Documentação completa dentro do próprio site, com botões **?** que levam direto à explicação de cada item.
- Tema claro e escuro, funciona no computador, tablet e celular.

## Como o cálculo funciona

```
ciclo considerado   = ciclo × (1 + margem de erro)
viagens necessárias = meta ÷ carga por CB                     (arredonda para cima)
tempo útil          = prazo × 60 × eficiência × UF
viagens por CB      = tempo útil ÷ ciclo                      (completas: arredonda para baixo)
CBs necessários     = viagens necessárias ÷ viagens por CB    (arredonda para cima)
CBs a escalar       = CBs necessários ÷ DF + reserva técnica  (arredonda para cima)
frota rodando       = CBs disponíveis × DF                    (arredonda para baixo)
```

Com várias frentes, cada frente é calculada com o seu ciclo e a sua meta, e a necessidade total é a soma. A frota disponível é dividida na proporção da necessidade de cada frente.

**Exemplo:** ciclo de 1,4 h, margem de 5%, prazo de 8 h, meta de 3.500 t e CB de 35 t resultam em **20 CBs** (19 com viagens fracionadas).

## Privacidade

Os cálculos, os valores e os cenários ficam no navegador de quem usa. Nenhum dado da operação é enviado para servidor. A única conexão externa é o carregamento das fontes do Google Fonts; se ela for bloqueada, o site usa a fonte do sistema e continua funcionando.

## Tecnologia

- HTML, CSS e JavaScript puros, num único arquivo (`index.html`), sem frameworks nem bibliotecas.
- Abre em cerca de 0,1 s e recalcula a cada número digitado em menos de um quadro de tela.
- Otimizado e testado para o **Microsoft Edge**.
- Publicado com GitHub Pages.

## Estrutura do repositório

```
index.html                    o site completo
tests/calc.test.mjs           testes das contas
tests/site.test.mjs           testes do site aberto no Microsoft Edge
.github/workflows/testes.yml  roda os testes a cada commit
TESTES.md                     como os testes funcionam e como ler o resultado
package.json                  configuração dos testes
```

## Testes

A cada commit, o GitHub Actions roda automaticamente:

- **Cálculo** (Linux): confere as contas com os números de referência, como 20 CBs em uma frente, 26 CBs (9 + 17) em duas frentes, 2.520 t sem meta e DF/UF.
- **Site no Microsoft Edge** (Windows): abre o site no Edge e testa tópicos, documentação, comparação com a frota, formato Horas, ciclo por trecho, copiar resumo, tela de celular e desempenho.

O selo no topo desta página mostra se o último commit passou. Detalhes em [TESTES.md](TESTES.md).

Para rodar no seu computador (Node.js 22 ou mais novo):

```
node --test tests/calc.test.mjs
npm install
npm run test:site
```

## Como atualizar o site

1. Abra o `index.html` no GitHub e clique no lápis (Edit this file), ou use **Add file → Upload files** para enviar o arquivo novo.
2. Clique em **Commit changes**.
3. Confira a aba **Actions**: com o ✓ verde, o site em GitHub Pages é atualizado em 1 a 2 minutos.

## Criador

**Luiz Eduardo Teixeira Silva**, técnico de sala de controle na Vallourec.

Criei este site para melhorar a operação na mineração onde trabalho.

- GitHub: [luizeduardotsdev](https://github.com/luizeduardotsdev)
- LinkedIn: [luiz-eduardo-teixeiradev](https://www.linkedin.com/in/luiz-eduardo-teixeiradev/)
