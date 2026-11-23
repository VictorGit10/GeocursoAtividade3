# Boletim semanal de acerto da previsão — Goiânia

**2026-11-23** · semana de 2026-11-16 a 2026-11-22 · 377 previsões no histórico

> Previsões conferidas: 359 recuperadas do arquivo de rodadas antigas do Open-Meteo e 18 coletadas pelo próprio robô, dia a dia. São previsões reais, emitidas antes da data que descrevem — nada aqui é simulado.

## Análise

Na semana de 2026-11-16 a 2026-11-22, o erro médio da temperatura máxima foi de 1.18 °C em 49 previsões conferidas — melhor que o acumulado, que está em 1.44 °C. No boletim anterior, de 2026-11-16, a semana havia fechado em 1.63 °C.

O viés de -0.56 °C indica que a previsão tende a ficar abaixo do que se observa. O acerto entre "vai chover" e "não vai" foi de 100.0%. O maior desacerto do histórico foi em 2026-11-07: previa 27.9 °C e foram 34.5 °C.

Na prática: com 1 dia de antecedência, conte com cerca de 0.98 °C de margem; com 7 dias, a margem sobe para perto de 2.3 °C. Para decisões que não podem errar, prefira confirmar na véspera.

<sub>texto automático (sem GEMINI_API_KEY). Os números são calculados em Python; a IA só redige, e o texto passa por uma auditoria que recusa qualquer número que não saia do cálculo.</sub>

## A semana, comparada

| Medida | Esta semana | Acumulado |
|---|---|---|
| Previsões conferidas | 49 | 377 |
| Erro médio da máxima | 1.18 °C | 1.44 °C |
| Erro médio da mínima | 0.54 °C | 1.07 °C |
| Viés da máxima | -0.56 °C | -0.19 °C |
| Acerto chove / não chove | 100.0% | 92.8% |

## Quanto a previsão erra, por antecedência

Sobre todo o histórico. É a regra central do boletim: a previsão de véspera é boa, a de uma semana é um palpite informado.

| Antecedência | Previsões | Erro médio máx. | Erro médio mín. | Viés máx. |
|---|---|---|---|---|
| 1 dia | 54 | 0.98 °C | 0.66 °C | +0.5 °C |
| 2 dias | 54 | 1.05 °C | 0.84 °C | +0.43 °C |
| 3 dias | 54 | 1.1 °C | 0.82 °C | +0.23 °C |
| 4 dias | 54 | 1.25 °C | 0.93 °C | -0.03 °C |
| 5 dias | 54 | 1.41 °C | 1.12 °C | +0.0 °C |
| 6 dias | 54 | 1.98 °C | 1.58 °C | -0.94 °C |
| 7 dias | 53 | 2.3 °C | 1.55 °C | -1.54 °C |

![Erro por antecedência](boletins/2026-11-23/erro_por_antecedencia.png)

E a mesma regra vista dia a dia: a previsão feita 1 dia antes acompanha o que aconteceu; a de 7 dias se descola.

![De longe e de perto](boletins/2026-11-23/de_longe_e_de_perto.png)

## Chuva: acertou o sim ou não?

Na semana. Considera-se que choveu a partir de 1.0 mm no dia.

| Situação | Dias |
|---|---|
| Previu chuva e choveu | 49 |
| Previu chuva e não choveu | 0 |
| Não previu e choveu | 0 |
| Previu seco e ficou seco | 0 |

## Maior desacerto do histórico

Em **2026-11-07**, com 6 dias de antecedência: previsto 27.9 °C, observado 34.5 °C (-6.6 °C).

---

<sub>Dados: Open-Meteo. O “observado” é a melhor estimativa da API para datas passadas (reanálise), não a leitura de uma estação específica. Gerado automaticamente por [GeocursoAtividade3](https://github.com/VictorGit10/GeocursoAtividade3).</sub>
