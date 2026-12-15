<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_Português-atual-1F6FEB?style=for-the-badge" alt="Português (atual)"/>
  <a href="README.md"><img src="https://img.shields.io/badge/English-read_in_English_→-2EA043?style=for-the-badge" alt="Read in English"/></a>
</p>

<div align="center">

<img width="100%" src="docs/img/rp_pt_hero.svg" alt="Automação do Plano de Corte"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Do+PDF+do+plano+%C3%A0+OF+sem+redigitar%3BLeitura+de+todos+os+campos+do+plano%3BRPA+preenchendo+a+tela+do+ERP%3BAlertas+de+prazo+autom%C3%A1ticos" alt=""/>
</p>


![Power Automate](https://img.shields.io/badge/Power_Automate_Desktop-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![RPA](https://img.shields.io/badge/RPA-Robô_de_tela-8A2BE2?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Status](https://img.shields.io/badge/status-em_estudo-FFD54F?style=for-the-badge)

**Robôs que leem o plano de corte em PDF, organizam todas as informações e — o objetivo —
digitam no ERP para gerar a ordem de fabricação sozinhos.**

</div>

---

## 🧭 Navegação

- [🎯 Visão Geral](#-visão-geral)
- [⚙️ O que já funciona](#️-o-que-já-funciona)
- [🤖 Como o robô lê o plano](#-como-o-robô-lê-o-plano)
- [🏗️ Arquitetura planejada](#️-arquitetura-planejada)
- [🧰 Tecnologias](#-tecnologias)
- [🗺️ Roteiro](#️-roteiro)
- [📁 Estrutura do repositório](#-estrutura-do-repositório)

---

<img width="100%" src="docs/img/rp_pt_sec_1.svg" alt=""/>

## 🎯 Visão Geral

| ❌ Problema | 💡 Solução | ✅ Resultado esperado |
|---|---|---|
| O plano de corte chega em PDF e é **redigitado à mão** no ERP para gerar a OF | Um robô (RPA) **lê o PDF** e **preenche a tela do ERP** | Fim da digitação dupla, menos erro, OF criada em minutos |
| Ninguém vê de uma vez **o status de cada plano** × data de entrega | Cada plano lido vira registro com status (gerou OF? cortou? pesou?) | Painel 🔴 atrasado / 🟡 em risco / 🟢 em dia |
| Avisos e cobranças dependem de **alguém lembrar** | Fluxos automáticos mandam e-mail/Teams | O que dependia de memória passa a acontecer sozinho, com registro (ISO 9001 / IATF) |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((RPA do plano de corte))
    Entrada
      Plano de corte em PDF
      E-mail do Outlook
    Leitura
      Extrair texto do PDF
      Todos os campos do plano
      Planilha dos planos lidos
    RPA no ERP
      Abrir a tela de OF
      Preencher campos
      Ler o número da OF
    Avisos
      E-mail diário de prazos
      Conferência humana
    Visão
      Painel de status
      Power BI
```

---

<img width="100%" src="docs/img/rp_pt_sec_2.svg" alt=""/>

## ⚙️ O que já funciona

- [x] **Robô no Power Automate Desktop** lê todos os PDFs de uma pasta, extrai o texto e grava
      **todos os campos** do plano numa planilha (uma linha por corte).
- [x] **Treino de RPA** (Calculadora do Windows): abrir o programa, clicar, **ler a tela**,
      limpar o dado, mostrar e fechar — a mesma receita que vai para o ERP.
- [x] **Teste no n8n**: o fluxo dispara sozinho quando um PDF cai numa pasta vigiada e extrai os
      dados do plano.
- [x] **Análise da tela de OF do ERP**: os campos batem com o que o plano traz — dá para o robô
      preencher.

<details>
<summary>📋 Campos extraídos do plano de corte</summary>

| Do plano | De cada corte | Totais |
|---|---|---|
| data, material, espessura, largura da bobina, bobina, lote, OV-Benef, peso da bobina | código, largura, descrição, espessura ± tolerância, largura ± tolerância, qtd. de rolos, %, peso líquido, entregas (data e quantidade) | cortes (mm e kg), sobra (mm e kg), aproveitamento, observações |

</details>

---

<img width="100%" src="docs/img/rp_pt_sec_3.svg" alt=""/>

## 🤖 Como o robô lê o plano

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    A[📂 PDF na pasta<br/>entrada] --> B[📄 Extrair texto<br/>de PDF]
    B --> C[⚙️ Script PowerShell<br/>regras de busca]
    C --> D[📊 planos_lidos.csv<br/>uma linha por corte]
    D -. próximo .-> E[🖱️ RPA preenche<br/>a tela de OF]
    E -. próximo .-> F[📧 Aviso para<br/>conferência]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class C cor2
    class D cor3
    class E cor4
    class F cor5
```

1. O PDF é transformado em texto e as quebras de linha são juntadas.
2. **Expressões regulares** acham cada informação pelo rótulo vizinho (ex.: o lote vem logo depois
   do código da bobina) e cada linha de corte pelo padrão *código · largura · descrição · rolos ·
   % · peso líquido · entregas*.
3. Se o PDF não for do modelo conhecido, o robô grava um aviso **"modelo não reconhecido"** em vez
   de inventar dados.

<details>
<summary>🧩 Detalhes que apareceram no caminho</summary>

- No Power Automate, tudo entre `%…%` é variável — o símbolo de porcentagem das regras foi escrito
  como `\x25` para não confundir.
- No Windows 11 o `calc.exe` abre outro programa e se fecha: o robô não pode "esperar o
  aplicativo carregar", e sim esperar a janela.
- No n8n, o vigia de pasta precisa de **polling** no Windows (o arquivo recém-copiado fica
  trancado por um instante e o vigia rápido desiste).
- Texto vazio no Power Automate se escreve `%''%`.

</details>

---

<img width="100%" src="docs/img/rp_pt_sec_4.svg" alt=""/>

## 🏗️ Arquitetura planejada

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TB
    subgraph Entrada
        E1[📧 Plano por e-mail]
        E2[📂 Pasta de planos]
    end
    subgraph Robô[Power Automate Desktop]
        R1[Ler PDF] --> R2[Extrair campos]
        R2 --> R3[RPA na tela de OF do ERP]
    end
    subgraph Saída
        S1[📊 Planilha / banco dos planos]
        S2[📧 Resumo para conferência]
        S3[📈 Painel de status × entrega]
    end
    E1 --> R1
    E2 --> R1
    R2 --> S1
    R3 --> S2
    S1 --> S3
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class E1 cor0
    class E2 cor1
    class R1 cor2
    class R2 cor3
    class R3 cor4
    class S1 cor5
    class S2 cor6
    class S3 cor7
```

| Camada | Plano |
|---|---|
| **Entrada** | plano em PDF pelo Outlook → salvo na pasta de entrada |
| **Dados do ERP** | exportação do ERP, se existir; senão RPA para conferir OF e pesagem |
| **Chão de fábrica** | Power Apps no celular/tablet: apontar corte e pesagem |
| **Avisos** | e-mail diário com planos atrasados e em risco |
| **Visão** | Power BI com o status de cada plano × data de entrega |

---

<img width="100%" src="docs/img/rp_pt_sec_5.svg" alt=""/>

## 🧰 Tecnologias

| Tecnologia | Aplicação no projeto |
|---|---|
| **Power Automate Desktop** | fluxo principal: ler PDFs, chamar o script, RPA na tela do ERP |
| **PowerShell** | regras de leitura do plano e gravação da planilha |
| **Expressões regulares** | achar cada campo no texto do PDF |
| **n8n** | primeiro teste: pasta vigiada → PDF → dados |
| **Microsoft Entra** | registro de aplicativo para o e-mail (aguardando liberação) |
| **UiPath** (estudo) | RPA líder de mercado, estudado em paralelo |
| **Claude Code** | par de programação: guia passo a passo, scripts e testes |

---

<img width="100%" src="docs/img/rp_pt_sec_6.svg" alt=""/>

## 🗺️ Roteiro

- [x] Teste no n8n: pasta vigiada → PDF → dados
- [x] Power Automate Desktop: ler PDFs e gravar todos os campos numa planilha
- [x] Primeiro RPA (Calculadora): abrir, clicar, ler a tela, fechar
- [ ] RPA num formulário de demonstração com os dados da planilha
- [ ] Mover os PDFs lidos para a pasta `lidos`
- [ ] E-mail de resumo pelo Outlook
- [ ] De-para dos campos do ERP (produto, referência, cliente…)
- [ ] RPA na tela de OF do ERP — primeiro só preenchendo, com conferência humana
- [ ] Status dos planos × data de entrega (🔴 🟡 🟢)
- [ ] Painel no Power BI

---

<img width="100%" src="docs/img/rp_pt_sec_7.svg" alt=""/>

## 📁 Estrutura do repositório

```
RPA/
├── README.md
├── docs/decisoes/          # registros de decisão (ADR)
├── power-automate/         # fluxos do Power Automate Desktop (texto copiado do editor)
├── robo/ler_plano.ps1      # regras de leitura do plano, chamado pelo Power Automate
└── n8n/                    # teste no n8n: fluxo exportado e código do nó
```

---

<div align="center">

**O que hoje depende de alguém copiar, colar e lembrar, o robô passa a fazer sozinho — com registro.**

</div>

<p align="center">
  <img width="100%" src="docs/img/rp_rodape.svg" alt=""/>
</p>
