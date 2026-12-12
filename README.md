# BI-RPA-Bradesco

> **This is a project based on a real business problem from Safe Care, a company I was part of.**

<table>
<tr>
<td>

**Central de Monitoramento — Desempenho do Robô Bradesco**
Dashboard em Power BI para a Gestão Médica Estratégica da **Safe Care** acompanhar, quase em tempo real, a captação de bases feita pelos robôs (RPA).

</td>
<td align="right">
<img src="BI-RPA-Bradesco/images/00_zoom_header.png" alt="Detalhe do cabeçalho: Competência, Defasagem e Início de recepção" width="380">
</td>
</tr>
</table>

---

## 📌 0 — Dashboard completo

![Dashboard completo](BI-RPA-Bradesco/images/00_dashboard_completo.jpeg)

> 📌 0 *(escreva aqui a descrição da imagem)*

### 🔍 Detalhe — canto superior direito

![Zoom no cabeçalho](BI-RPA-Bradesco/images/00_zoom_header.png)

> **Competência**, **Defasagem** e **Início de recepção**: indicam a qual mês de referência os dados pertencem, quanto tempo de atraso a operadora tem para disponibilizar as bases e em que dia a recepção dos arquivos começa.

---

## 📌 1 — Projeto: Central de Monitoramento

![Projeto](BI-RPA-Bradesco/images/01_projeto.png)

Monitoramento da captação de bases para a Gestão Médica Estratégica, com visibilidade sobre o circuito da operação, as regras de cada operadora e o desempenho da recepção de arquivos.

---

## 📌 2 — Passo 1: Problema de negócio

![Problema de negócio](BI-RPA-Bradesco/images/02_problema_de_negocio.png)

Cada operadora tem regras, prazos e datas próprios para disponibilizar as bases. O desafio era dar visibilidade a todo o circuito e responder três perguntas: **status dos clientes**, **documentos faltantes** e **quanto falta** para a recepção completa.

---

## 📌 3 — Passo 2: Status dos clientes

![Status dos clientes](BI-RPA-Bradesco/images/03_status_dos_clientes.png)

Mostra quais clientes estão concluídos, parcialmente concluídos ou pendentes.

---

## 📌 4 — Passo 2: Documentos faltantes

![Documentos faltantes](BI-RPA-Bradesco/images/04_documentos_faltantes.png)

Percentual geral de documentos recebidos e pendências por tipo de documento (**PC**, **SN** e **EX**).

---

## 📌 5 — Passo 2: Quanto falta

![Quanto falta](BI-RPA-Bradesco/images/05_quanto_falta.png)

Percentual de recepção por cliente até alcançar 100%, permitindo priorizar quem tem maior pendência.

---

## 📌 6 — Passo 3: Como é feito

![Como será feito](BI-RPA-Bradesco/images/06_como_sera_feito.png)

**Robôs → Relatórios → Tratamento dos dados → Power BI → Telão**

---

## 📌 7 — Visualização final: Bradesco

![Telão Bradesco](BI-RPA-Bradesco/images/07_telao_bradesco.png)

---

## 📌 8 — Visualização final: Visão geral

![Telão visão geral](BI-RPA-Bradesco/images/08_telao_visao_geral.png)

---

## 📌 9 — Onde podemos aplicar

![Onde podemos aplicar](BI-RPA-Bradesco/images/09_onde_aplicar.png)

A mesma lógica pode ser expandida para Amil, Bradesco ZenKlub, SulAmérica, Bradesco Senhas e outros processos.

---

## 🛠️ Tecnologias

Power BI Desktop · Power Query (M) · DAX · RPA

## Destaques técnicos

O Power Query lê automaticamente o arquivo `.xlsx` mais recente da pasta de rede (caminho UNC), ignora arquivos temporários (`~$`), substitui vazios por "não" e transforma as colunas `SN`, `PC` e `EX` em linhas (`Documento` / `Disponibilidade`). Medidas DAX calculam total de clientes, concluídos, pendentes e percentuais, considerando 3 documentos por cliente.

---

<p align="center"><b>Safe Care — Gestão Médica e Saúde</b></p>
