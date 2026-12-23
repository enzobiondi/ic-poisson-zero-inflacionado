# Modelo Poisson zero-inflacionado (ZIP) com algoritmo EM

Iniciação científica no ICMC-USP (orientador: Adriano K. Suzuki).

Estudo do modelo Poisson zero-inflacionado (ZIP), da estimação por EM e de sua
aplicação ao Campeonato Paulista A2 2026 (150 jogos). A aplicação estima a força
de ataque e defesa dos times e a probabilidade de zero estrutural de cada um,
prevê resultados e simula o campeonato por Monte Carlo.

## Conteúdo

- `relatorio/`: relatório final
- `notebooks/01_teoria_zip.ipynb`: propriedades da distribuição ZIP (PMF, CDF,
  momentos), efeito de π e λ, e EM sem covariáveis em uma amostra pequena
- `notebooks/02_aplicacao_paulista_a2.ipynb`: aplicação aos dados reais

## Modelo

Cada gol marcado pelo time *k* tem média λ dada por

    log λ = β0 + β_casa · 1(mandante) + α_ataque + γ_defesa,   Σα = Σγ = 0

e o time *k* tem probabilidade π_k de zero estrutural nos gols que marca. A parte
de força é o modelo de Dixon-Coles **sem** a correção τ para placares baixos, que
não foi implementada. O baseline é o modelo de Poisson (π = 0) estimado por
máxima verossimilhança nos mesmos dados.

**EM conjunto.** Para cada gol com y = 0, o passo E calcula a probabilidade de o
zero ser estrutural. No passo M, π_k é a média dessas probabilidades entre os gols
do time *k*, e os parâmetros de força maximizam a verossimilhança de Poisson
ponderada por (1 − γ). A log-verossimilhança observada é monitorada a cada
iteração e o código verifica que ela não decresce.

## Resultados

**Ajuste no campeonato completo (150 jogos).** Log-verossimilhança de −401,37,
β0 = 0,0814 e β_casa = 0,1406. Sete dos 16 times têm π̂ > 0: Monte Azul (0,188),
Grêmio Prudente (0,130), Juventus (0,124), Votuporanguense (0,100), Sertãozinho
(0,045), XV Piracicaba (0,030) e São Bento (0,007). Nos outros nove, π̂ = 0.
Placares 0-0 esperados: 16,8 (ZIP) e 15,5 (Poisson), contra 18 observados.

**Avaliação fora da amostra.** A cada rodada, o modelo é ajustado só com os jogos
anteriores e avaliado nos jogos da rodada (142 jogos, da rodada 2 em diante). O
escore de Brier usa as três classes (vitória, empate, derrota); o palpite
equiprovável tem Brier de 0,667. "Tardio" são os 102 jogos a partir da rodada 7 da
fase inicial.

| Modelo | Janela de estimação | Brier | Acerto | Brier tardio | Acerto tardio |
|---|---|---|---|---|---|
| Poisson | irrestrita | 0,7642 | 38,73% | 0,6668 | 39,22% |
| ZIP | irrestrita | 0,7511 | 42,25% | 0,6623 | 44,12% |
| Poisson | últimos 10 jogos por time | 0,7571 | 39,44% | 0,6569 | 40,20% |
| ZIP | últimos 10 jogos por time | 0,7470 | 42,96% | 0,6566 | 45,10% |

O ZIP fica melhor que o Poisson nas duas janelas e nas duas métricas. A diferença
é pequena (cerca de 0,01 de Brier e de 3 a 5 pontos percentuais de acerto, em 142
jogos), e não foi feito teste de significância. Nas rodadas tardias, o Brier
fica entre 0,657 e 0,667, perto do palpite equiprovável.

**Simulação.** Monte Carlo com N = 10.000 replicações em 21 cortes do campeonato,
reajustando o modelo só com os jogos até cada corte, para título, promoção,
classificação à segunda fase e rebaixamento. Os gráficos de evolução das
probabilidades estão no notebook 02.

## Limitações

- Poucos dados: 150 jogos e cerca de 19 gols por time para estimar cada π_k, que
  fica pouco identificado.
- Sem a correção τ de Dixon-Coles para placares baixos.
- Nas primeiras rodadas o histórico é curto, o que eleva o Brier médio geral.
- Os resultados dos jogos estão digitados no notebook 02.

## Como executar

```
pip install -r requirements.txt
jupyter notebook
```

Os dados dos jogos já estão no notebook 02, então não há arquivos externos.

## Autor

Enzo Biondi

## Referências

- Lambert, D. Zero-inflated Poisson regression, with an application to defects in
  manufacturing. Technometrics, 1992.
- Dixon, M. J.; Coles, S. G. Modelling association football scores and
  inefficiencies in the football betting market. JRSS Series C, 1997.
- Dempster, A. P.; Laird, N. M.; Rubin, D. B. Maximum likelihood from incomplete
  data via the EM algorithm. JRSS Series B, 1977.
