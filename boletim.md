# Boletim semanal de acerto da previsão — Goiânia

**2026-12-01** · semana de 2026-11-24 a 2026-11-30 · 384 previsões no histórico

> Previsões conferidas: 360 recuperadas do arquivo de rodadas antigas do Open-Meteo e 24 coletadas pelo próprio robô, dia a dia. São previsões reais, emitidas antes da data que descrevem — nada aqui é simulado.

## Análise

Na semana de 2026-11-24 a 2026-11-30, o erro médio da temperatura máxima foi de 1.77 °C em 49 previsões conferidas — pior que o acumulado, que está em 1.52 °C. No boletim anterior, de 2026-11-23, a semana havia fechado em 1.18 °C.

O viés de +0.39 °C indica que a previsão tende a ficar acima do que se observa. O acerto entre "vai chover" e "não vai" foi de 79.6%. O maior desacerto do histórico foi em 2026-11-07: previa 27.9 °C e foram 34.5 °C.

Na prática: com 1 dia de antecedência, conte com cerca de 1.11 °C de margem; com 7 dias, a margem sobe para perto de 2.31 °C. Para decisões que não podem errar, prefira confirmar na véspera.

<sub>texto automático (sem GEMINI_API_KEY). Os números são calculados em Python; a IA só redige, e o texto passa por uma auditoria que recusa qualquer número que não saia do cálculo.</sub>

## A semana, comparada

| Medida | Esta semana | Acumulado |
|---|---|---|
| Previsões conferidas | 49 | 384 |
| Erro médio da máxima | 1.77 °C | 1.52 °C |
| Erro médio da mínima | 0.53 °C | 0.85 °C |
| Viés da máxima | +0.39 °C | -0.24 °C |
| Acerto chove / não chove | 79.6% | 91.1% |

## Quanto a previsão erra, por antecedência

Sobre todo o histórico. É a regra central do boletim: a previsão de véspera é boa, a de uma semana é um palpite informado.

| Antecedência | Previsões | Erro médio máx. | Erro médio mín. | Viés máx. |
|---|---|---|---|---|
| 1 dia | 55 | 1.11 °C | 0.59 °C | +0.6 °C |
| 2 dias | 55 | 1.23 °C | 0.71 °C | +0.54 °C |
| 3 dias | 55 | 1.2 °C | 0.68 °C | +0.31 °C |
| 4 dias | 55 | 1.3 °C | 0.74 °C | +0.02 °C |
| 5 dias | 55 | 1.44 °C | 0.91 °C | -0.11 °C |
| 6 dias | 55 | 2.08 °C | 1.14 °C | -1.33 °C |
| 7 dias | 54 | 2.31 °C | 1.18 °C | -1.73 °C |

![Erro por antecedência](boletins/2026-12-01/erro_por_antecedencia.png)

E a mesma regra vista dia a dia: a previsão feita 1 dia antes acompanha o que aconteceu; a de 7 dias se descola.

![De longe e de perto](boletins/2026-12-01/de_longe_e_de_perto.png)

## Chuva: acertou o sim ou não?

Na semana. Considera-se que choveu a partir de 1.0 mm no dia.

| Situação | Dias |
|---|---|
| Previu chuva e choveu | 38 |
| Previu chuva e não choveu | 6 |
| Não previu e choveu | 4 |
| Previu seco e ficou seco | 1 |

## Maior desacerto do histórico

Em **2026-11-07**, com 6 dias de antecedência: previsto 27.9 °C, observado 34.5 °C (-6.6 °C).

---

<sub>Dados: Open-Meteo. O “observado” é a melhor estimativa da API para datas passadas (reanálise), não a leitura de uma estação específica. Gerado automaticamente por [GeocursoAtividade3](https://github.com/VictorGit10/GeocursoAtividade3).</sub>
