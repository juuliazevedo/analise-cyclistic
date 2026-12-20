# analise-cyclistic
Análise de dados e visualização no Tableau sobre o comportamento de usuários da Cyclistic (Case Google Data Analytics).

## Contexto
Empresa fictícia, Cyclistic, uma empresa de compartilhamento de bicicletas em Chicago, no qual o diretor de marketing acredita que o sucesso futuro da empresa depende da maximização do número de planos anuais contratados. Portanto, o objetivo da análise é entender **como os ciclistas casuais e os membros anuais usam as bicicletas da Cyclistic de forma diferente.** A partir desses insights, será criada uma nova estratégia de marketing para converter passageiros casuais em membros anuais.

## Principais Descobertas

- **Volume oposto:** Membros concentram o uso nos dias úteis (pico terça e quarta, ~1,3 milhão de corridas/dia). Casuais quase dobram o volume de pedaladas nos fins de semana (sábado e domingo).
- **Duração:** Membros pedalam de **11 a 14 min** (perfil de deslocamento diário). Casuais pedalam de **15 a 23 min** (perfil de lazer).
- **Clássica vs. Elétrica:** Casuais em bikes clássicas têm média de **39,8 min** — quase 3x os 14 min dos membros. Em e-bikes, a diferença cai para **15,2 vs 11,0 min**.
- **E-bike domina:** Mais de 5,5 milhões de corridas são em e-bike, majoritariamente por membros.
- **Horários de pico:** Membros concentram picos em horários de rush (8h e 17h). Casuais têm curva mais suave, com maior uso à tarde e à noite.

## Recomendações

1. **Campanha de fim de semana:** focar em usuários casuais, quando o volume e a duração de corridas são maiores. Mostrando a economia de ter um plano de membro, ou oferecer descontos para uso em dias de semana.
2. **Upgrade no app da Cyclistic:** oferecer desconto para virar membro após corridas longas de fim de semana em bike clássica.

## Ferramentas
- **R (linguagem):** com o uso de bibliotecas (`tidyverse`, `lubridate`, `ggplot2`, `scales`) e utilização de 12 arquivos csv mensais, de 11/2025 até 10/2026. Realizadas a limpeza, cálculo de duração, criação de variáveis (mês, dia da semana, hora, estação) e exportação de resumos.
- **Tableau Public:** usado para a criação do dashboard, com gráficos de volume de corridas, duração, tipo de bicicleta, separando entre usuários membros e casuais.
- **Git/GitHub:** versionamento e documentação do projeto.

## Arquivos do Repositório

| Arquivo | Descrição |
|---|---|
| `script_analyze_cyclistic` | Script principal em R (ingestão, limpeza, análise, exportação) |
| `dashboard_cyclistic.png` | Imagem do dashboard exportado do Tableau |
| `tableau_completo_cyclistic.twbx` | Pacote completo do Tableau (dashboard + planilhas) |
| `resumo_contagens.csv` | Contagem de corridas por tipo de usuário e dia da semana (usado no dashboard/tableau) |
| `resumo_duracoes.csv` | Duração média por tipo de usuário e dia da semana (usado no dashboard/tableau) |
| `resumo_tipo_bike.csv` | Contagem e proporção por tipo de bicicleta (usado no dashboard/tableau)|
| `resumo_duracao_bike.csv` | Média e mediana de duração por tipo de bike e usuário (usado no dashboard/tableau) |
| `resumo_volume_hora.csv` | Volume de corridas por hora do dia e tipo de usuário (análise exploratória no R) |
| `resumo_picos_hora.csv` | Top 3 horários de pico por tipo de usuário (análise exploratória no R) |
| `grafico 5 - corridas por hora do dia.jpeg` | Gráfico **extra** em R: volume de corridas por hora do dia |

## Dashboard 

<p align="center">
  <img src="./dashboard_cyclistic.png" alt="Dashboard Cyclistic" width="700">
</p>

[Acesse o dashboard diretamente no Tableau Public](https://public.tableau.com/views/Cyclistic-AnlisedeMembrosvs_Casuais/Painel1?:language=pt-BR&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Análises Extras (R)

<p align="center">
  <img src="./grafico 5 - corridas por hora do dia.jpeg" alt="Volume de corridas por hora do dia" width="520">
</p>

**Leitura:** Membros (member) têm seu movimento claro em horários de pico (8h e 17h), confirmando o perfil de deslocamento diário. Casuais (casual) distribuem o uso à tarde e à noite, reforçando o perfil de lazer.

## Fonte dos Dados

- **Conjunto:** Dados históricos de trajetos da Cyclistic (Divvy), 12 arquivos CSV mensais (nov/2025 – out/2026), totalizando **6.294.451 registros**.
- **Origem:** Motivate International Inc., disponibilizados publicamente para o estudo de caso Cyclistic. [Link do dataset](https://divvy-tripdata.s3.amazonaws.com/index.html)
- **Licença:** Dados públicos, sem informações pessoais identificáveis (PII).
- **Limitações:** Sem identificação de usuários; não é possível determinar residência na área de serviço ou compras de passes múltiplos.

