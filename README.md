# mini-noc-monitoramento-infra

🖥️ Mini-NOC — Monitoramento de Infraestrutura em Laboratório
📌 Visão Geral do Projeto

Este projeto tem como objetivo simular um ambiente de NOC (Network Operations Center) em laboratório local, utilizando VirtualBox com Ubuntu, para praticar monitoramento de infraestrutura, gestão de incidentes e análise de indicadores operacionais por meio de um dashboard no Power BI.

O projeto foi desenvolvido como iniciativa pessoal para consolidar conhecimentos em Infraestrutura de TI, Linux, troubleshooting, métricas operacionais e visualização de dados.

🎯 Objetivos

Criar um ambiente de laboratório de infraestrutura virtualizado

Coletar métricas de saúde do ambiente (disponibilidade, latência, CPU e RAM)

Simular falhas reais (queda de link e falha de DNS)

Registrar e analisar incidentes (MTTR, severidade e tipo de falha)

Construir um dashboard para apoio à tomada de decisão operacional

🖥️ Ambiente do Laboratório (VM)

Infraestrutura:

Host: Windows

Virtualização: VirtualBox

Sistema Operacional da VM: Ubuntu LTS

Rede: NAT

Configuração da VM:

1 VM Linux para simulação de servidor

Coleta de métricas realizada a partir do próprio sistema operacional

Testes de conectividade realizados com ping

Simulação de falhas:

Queda de acesso à internet (Link)

Falha de resolução de nomes (DNS)

Metodologia de Coleta:
As métricas foram coletadas nos dias 13, 16 e 20, em três períodos (manhã, tarde e noite), para observar variações ao longo do dia e gerar uma base mínima de análise.

📊 Estrutura dos Dados
🔹 Métricas de Saúde (metricas_lab.csv)

DataHora

Host

Status (Up/Down)

Latencia_ms

CPU_pct

RAM_pct

🔹 Incidentes (incidentes_lab.csv)

Incidente_ID

DataHora_Inicio

DataHora_Fim

Tipo_Falha (DNS, Link)

Severidade (Alta, Média)

Impacto

Tempo_Resolucao_Min (MTTR)

📈 Dashboard (Power BI)

O dashboard foi construído para oferecer visão operacional da infraestrutura, com os seguintes indicadores:

Indicadores principais (cards):

MTTR (tempo médio de resolução, em minutos)

Latência média (ms)

Uso médio de CPU (%)

Uso médio de RAM (%)

Análises visuais:

Incidentes por tipo de falha

Incidentes por severidade

MTTR por tipo de falha

Latência ao longo do tempo

Objetivo do Dashboard:
Apoiar a priorização de incidentes, identificar pontos críticos da infraestrutura e fornecer uma visão executiva da saúde do ambiente.

🧠 Principais Insights (exemplo)

Incidentes de Link geram maior impacto operacional por causarem indisponibilidade total de conectividade.

Falhas de DNS apresentam impacto parcial, mas afetam o acesso por nome de domínio.

A análise do MTTR por tipo de falha ajuda a identificar quais problemas exigem maior esforço técnico para resolução.

A latência média ao longo do tempo permite observar estabilidade e possíveis variações de conectividade.

🛠️ Tecnologias e Ferramentas

VirtualBox — Virtualização

Ubuntu LTS — Sistema operacional da VM

Power BI Desktop — Visualização e análise de dados

Excel/CSV — Armazenamento das métricas e incidentes

Python (em evolução) — Automação da coleta de métricas

GitHub — Versionamento e documentação
