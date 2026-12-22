# Eixo suspenso em pedágios free flow

Trabalho de Conclusão de Curso em **Ciência da Computação** na **PUC Goiás**. Em andamento.

**Título:** Contagem de Eixos e Detecção de Eixo Suspenso em Veículos de Carga em Sistemas Free Flow por Visão Computacional a Partir de Imagens de Pórtico

![Caminhão de três eixos em um pórtico free flow, com o eixo traseiro em vermelho (suspenso), o do meio em verde (apoiado) e o da direção em azul](img/exemplo-suspenso.jpg)

*Vermelho: eixo suspenso. Verde: eixo apoiado. Azul: eixo da direção, que não é suspenso.*

## O problema

No pedágio em livre passagem, o *free flow*, não há praça nem cancela. Um pórtico sobre a pista registra a passagem do veículo sem que ele pare, e a cobrança é feita depois, a partir desse registro.

Para caminhões, a tarifa depende do número de eixos. Muitos deles têm um eixo que pode ser erguido, deixando os pneus sem contato com o asfalto: é o **eixo suspenso**. A [Lei nº 13.103/2015](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13103.htm) isenta de pedágio os eixos suspensos dos veículos de carga que circulam vazios.

Sem um operador na praça para olhar o caminhão, o próprio sistema precisa saber quantos eixos ele tem e quais estão suspensos.

## Por que isso importa

| Erro | Consequência |
|---|---|
| Tratar um eixo suspenso como apoiado | O transportador pode pagar a mais e contestar a cobrança |
| Tratar um eixo apoiado como suspenso | A concessionária deixa de receber por um eixo que deveria ser cobrado |

## Objetivo

Desenvolver e avaliar uma solução de visão computacional que identifique, nas imagens do pórtico, quantos eixos um veículo de carga tem e quais estão suspensos, com um resultado que possa ser conferido depois.

## Exemplos

Passagens reais em um pórtico, com a marcação feita pelo sistema, nas mesmas cores da imagem acima. São exemplos escolhidos para ilustrar o tema, não uma medida de acerto. Textos que identificam os veículos e o motorista foram cobertos.

| Três eixos, nenhum suspenso | Seis eixos, nenhum suspenso |
|---|---|
| ![Caminhão baú com três eixos, nenhum suspenso](img/exemplo-bau.jpg) | ![Carreta prancha com seis eixos, nenhum suspenso](img/exemplo-prancha.jpg) |

## O que há neste repositório

Este repositório apresenta o tema do trabalho, com algumas imagens de exemplo. O método, o código, os dados e os resultados não estão publicados aqui enquanto o TCC está em andamento.

## Como citar

> CASTRO, Mateus Gomes Teixeira de. **Contagem de Eixos e Detecção de Eixo Suspenso em Veículos de Carga em Sistemas Free Flow por Visão Computacional a Partir de Imagens de Pórtico**. 2026. Trabalho de Conclusão de Curso (Graduação em Ciência da Computação) – Pontifícia Universidade Católica de Goiás, Goiânia, 2026. Em andamento. Disponível em: https://github.com/mateusgomst/tcc-eixo-suspenso-free-flow.

O botão **Cite this repository**, na lateral da página, gera a citação em APA e BibTeX.

## Autor

**Mateus Gomes Teixeira de Castro** · [GitHub](https://github.com/mateusgomst) · [LinkedIn](https://linkedin.com/in/mateusgomst)
