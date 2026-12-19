# Atividade 1 — Comparação de Servidores Web com QUICompare

Avaliação comparativa de desempenho de servidores web (**Apache2**, **Caddy** e **Nginx**) sobre **HTTP/2 (H2)** e **HTTP/3 (H3/QUIC)** utilizando a ferramenta **QUICompare (v4.7.11)** em ambiente VirtualBox (`QUICOMPARE-TG` e `QUICOMPARE-DUT`), com ranqueamento via **DEA (`SUPER_CCR`)** e **análise exploratória em R**.

- **Instituição:** IF Sertão-PB — Campus Cajazeiras
- **Curso / Disciplina:** ADS — Laboratório de Redes de Computadores (4º Período)
- **Professor:** Daladier Júnior, PhD

---

## 1. Desenho Experimental e Recorte

- **Fatores avaliados:** 3 servidores (`apache`, `caddy`, `nginx`) × 2 protocolos (`h2`, `h3`) × 4 algoritmos TCP no host DUT (`bic`, `cubic`, `westwood`, `hybla`) × 4 algoritmos TCP nos contêineres (`bic`, `cubic`, `westwood`, `hybla`) = **96 condições (DMUs)**.
- **Parâmetros fixos:** `10` clientes simultâneos (`--scenario mixed-av`, `--traffic-mode curl-ffmpeg`), janela estrita de `60 s`, amostragem a `20 Hz`, captura de pacotes (`--packet-capture --zero-multiscale`), offloads TSO/GSO/GRO desligados (`--offload-profile controlled`), TG fixa em `cubic`.
- **Qualidade das medições:** `96/96` executadas (`90 PASS_EXPLORATORY`, `6 REVIEW`, `0 FAIL`), com **`0` perdas de pacote no kernel (`dropped_by_kernel = 0`) em todas as 96 condições**.

---

## 2. Estrutura do Repositório

```text
.
├── 01_dea_super_ccr_planilha.ipynb            # Sanitização, cálculo DEA (SUPER_CCR) e geração do Excel
├── 02_analise_exploratoria_melhor_pior.ipynb  # Estatísticas, gráficos e ajuste de distribuições (Melhor vs Pior)
├── data/
│   ├── DEA_DMU_ROWS.csv                       # Matriz bruta oficial gerada pelo QUICompare (96 DMUs)
│   ├── melhor_DMU_0088_timeseries.csv         # Séries temporais da melhor DMU (DMU_0088)
│   ├── pior_DMU_0071_timeseries.csv           # Séries temporais da pior DMU (DMU_0071)
│   └── resultados/
│       ├── Planilha_DEA_Atividade1.xlsx       # Planilha final (azul = melhor, vermelho = pior)
│       ├── Planilha_DEA_Atividade1.csv        # Versão CSV da planilha final
│       ├── resumo_estatistico_melhor_vs_pior.csv
│       └── imgs/                              # Gráficos gerados em alta resolução (.png)
└── README.md
```

---

## 3. Resultados do DEA (`SUPER_CCR`)

- **Modelo:** Andersen-Petersen Super-CCR (`RTS = "crs"`, orientação a entrada — minimizar custos mantendo o desempenho), executado sobre as **90 DMUs `PASS_EXPLORATORY`** com dados completos nas 7 variáveis principais:
  - **Entradas (4):** `D_throughput`, `first_payload_mean_ms`, `cpu_seconds`, `zero_bin_percent` *(deslocamento `+0,01` apenas no solver para tratar valores `0`, preservando `0` na planilha)*.
  - **Saídas (3):** `packet_l2_mbps_60s`, `hurst_throughput`, `alpha_tail_shape_throughput`.
- **Regra de ausências:** células `N/A` nunca foram substituídas por zero; todas as 96 DMUs (incluindo as 6 `REVIEW`) permanecem listadas na planilha final.

| Métrica | Melhor (Azul): `DMU_0088` (`BIC/HYBLA APACHE - H2`) | Pior (Vermelho): `DMU_0071` (`WESTWOOD/HYBLA APACHE - H3`) |
|---|---:|---:|
| **Escore `SUPER_CCR`** | **`1,4267`** (1º / 90) | **`0,6967`** (90º / 90) |
| **Throughput L2 médio (`packet_l2_mbps_60s`)** | **`36,32 Mbps`** | **`12,45 Mbps`** |
| **Delay médio (`first_payload_mean_ms`)** | **`92,28 ms`** | **`951,73 ms`** |
| **Consumo de CPU (`cpu_seconds`)** | **`3,75 s`** | **`29,14 s`** |
| **Zero bins (`zero_bin_percent`)** | **`20,42%`** | **`32,33%`** |
| **Cauda α (`alpha_tail_shape_throughput`)** | **`7,97`** | **`4,66`** |
| **Dimensão Fractal / Hurst (Throughput)** | `1,8863` / `1,1829` | `1,8813` / `1,1560` |
| **Dimensão Fractal / Hurst (CPU)** | `1,3891` / `0,8485` | `1,1216` / `0,9358` |

![Distribuição dos escores SUPER_CCR por servidor e protocolo](data/resultados/imgs/fig6_super_ccr_servidor_protocolo.png)

---

## 4. Análise Exploratória (Melhor vs Pior DMU)

### Estatísticas descritivas das séries temporais

| Sinal | DMU | n | Zeros (%) | Média | Mediana | Desvio Padrão | CV (%) | Assimetria | Curtose |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Throughput (Mbps)** | Melhor (`DMU_0088`) | 1200 | 20,42% | **36,32** | 36,57 | 28,07 | 77,28% | 0,48 | 3,09 |
| **Throughput (Mbps)** | Pior (`DMU_0071`) | 1200 | 32,33% | **12,45** | 10,55 | 13,49 | 108,42% | 1,43 | 5,65 |
| **CPU (% de 1 núcleo)** | Melhor (`DMU_0088`) | 600 | 0,00% | **6,23%** | 4,43% | 6,74% | 108,19% | 2,55 | 14,48 |
| **CPU (% de 1 núcleo)** | Pior (`DMU_0071`) | 600 | 0,00% | **47,74%** | 47,18% | 36,50% | 76,45% | -0,10 | 1,57 |

### Ajuste de distribuições (`fitdistrplus`, valores positivos de throughput)

- **Melhor (`DMU_0088`, `n = 955`):** melhor aderência pela distribuição **Normal** (`KS = 0,0520`, `AD = 4,40`, `AIC = 8763,97`), evidenciando tráfego mais estável e simétrico.
- **Pior (`DMU_0071`, `n = 812`):** melhor aderência pela distribuição **Weibull** (`AIC = 6224,94`, `AD = 17,52`, `KS = 0,1304`), seguida por **Gamma** (`AIC = 6267,32`), refletindo forte assimetria positiva e maior variabilidade.

![Série temporal de throughput](data/resultados/imgs/fig1_serie_throughput.png)
![Boxplot comparativo de throughput e CPU](data/resultados/imgs/fig3_boxplot_throughput_cpu.png)

---

## 5. Notas e Limitações do Ambiente

- **Recursos das VMs:** `QUICOMPARE-TG` (`4 vCPUs`, `4 GB RAM`) e `QUICOMPARE-DUT` (`1 vCPU`, `4 GB RAM`, ajustada para evitar pressão de memória pelo acúmulo de RAM do `apache-quic` ao longo das ~5 h de campanha).
- **Captura sem perdas:** diretório temporário de capturas da DUT montado em `tmpfs` (RAM) com limpeza verificada por SHA-256 (`QC_RC2_CLEANUP=1`), eliminando perdas de pacote no kernel (`0/96` com drops).
- **TLS no Nginx:** criada CA/vhost local temporário para `nginx.ads-cz.br:8443` com `VERIFY_CA` (removido após a campanha).
- **Variáveis com lacunas:** `D_delay`/`Hurst_delay` (`8/96`), `D_CPU`/`Hurst_CPU` (`68/96`) e `goodput` (`71/96`) possuem ausências esperadas pela janela estrita de 60 s e foram preservadas como `N/A` na planilha.

---

## 6. Como Reproduzir

1. Abra os notebooks no **Google Colab** usando o runtime **R** (**Ambiente de execução → Alterar o tipo de ambiente de execução → R**).
2. Execute `01_dea_super_ccr_planilha.ipynb` para gerar a planilha `Planilha_DEA_Atividade1.xlsx` e identificar o ranking `SUPER_CCR`.
3. Execute `02_analise_exploratoria_melhor_pior.ipynb` para gerar as tabelas descritivas, os gráficos e os testes de aderência de distribuições.
