# ⚡ Engenharia Elétrica — Pesquisa, Desenvolvimento e Inovação

### Sistemas Embarcados · IoT · Instrumentação · QEE · Automação · Inteligência Artificial · Smart Energy

![tipo](https://img.shields.io/badge/tipo-hub%20de%20P%26D-2a78d6) ![subm%C3%B3dulos](https://img.shields.io/badge/subm%C3%B3dulos-3-2a78d6) ![licen%C3%A7a](https://img.shields.io/badge/licen%C3%A7a-n%C3%A3o%20definida-4a5563)

## 🔵 Status

🔵 **Pesquisa / P&D — Repositório ativo que reúne linhas de pesquisa, projetos experimentais e desenvolvimento tecnológico em Engenharia Elétrica.**

Os três submódulos (QEE, Smart_Home e PAPIC) têm ciclos próprios; o estado de cada um está na tabela de [Submódulos](#-submódulos) e no README do respectivo repositório.

---

## Descrição / Contexto

Este repositório funciona como um **hub central** para projetos autorais originados na trajetória acadêmica e técnica em **Engenharia Elétrica**, reunindo diferentes frentes de desenvolvimento que compartilham uma mesma base tecnológica: sistemas físicos, aquisição de dados, processamento, conectividade, automação e inteligência.

Em vez de concentrar todos os projetos em um único código-base, o repositório organiza a pesquisa em **três submódulos independentes**, cada um com seu próprio escopo, arquitetura, documentação e evolução.

A proposta é conectar essas linhas progressivamente, formando um ecossistema que parte da **engenharia elétrica e instrumentação** e evolui para **IoT, automação residencial, monitoramento energético e sistemas inteligentes**.

---

## 🎯 Objetivo

Centralizar e organizar projetos de **pesquisa aplicada, desenvolvimento experimental e inovação tecnológica** relacionados à Engenharia Elétrica, mantendo cada linha de desenvolvimento modular e tecnicamente independente.

Os principais objetivos são:

- Consolidar projetos originados na Engenharia Elétrica;
- Documentar a evolução técnica das pesquisas;
- Desenvolver e validar protótipos experimentais;
- Explorar sistemas embarcados e aquisição de dados;
- Investigar IoT e Edge Computing;
- Estudar processamento digital de sinais;
- Desenvolver soluções de monitoramento energético;
- Explorar automação residencial e infraestrutura inteligente;
- Integrar tecnologias de Engenharia Elétrica e Ciência da Computação;
- Criar bases tecnológicas para aplicações futuras de Inteligência Artificial;
- Evoluir experimentos acadêmicos para aplicações práticas e sistemas integrados.

---

## 🔬 Linhas de Pesquisa / Desenvolvimento

O repositório está estruturado em três linhas principais.

```text
                    Engenharia Elétrica
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
      Qualidade de     Smart Home    Sistemas /
       Energia            & IoT       Eletrônica
             │             │             │
             └─────────────┼─────────────┘
                           ▼
                  Dados + Automação
                           │
                           ▼
                  Inteligência Artificial
                           │
                           ▼
                Infraestrutura Inteligente
```

Cada submódulo representa uma frente específica, mas todos compartilham conceitos e tecnologias relacionados a:

- Engenharia Elétrica;
- Sistemas embarcados;
- Microcontroladores;
- Sensoriamento;
- Instrumentação;
- Aquisição de sinais;
- Processamento digital de sinais;
- IoT;
- Edge Computing;
- Automação;
- Monitoramento;
- Dados;
- Inteligência Artificial.

---

## 🧩 Submódulos

| Submódulo | Repositório | Escopo | Estado (README do submódulo) |
|---|---|---|---|
| [`QEE/`](QEE) | [Dubbern/QEE](https://github.com/Dubbern/QEE) | Qualidade de Energia Elétrica: monitoramento, DSP e embarcados | 🔵 Pesquisa / P&D |
| [`Smart_Home/`](Smart_Home) | [Dubbern/Smart_Home](https://github.com/Dubbern/Smart_Home) | Automação residencial experimental com IoT e IA | 🔵 Pesquisa / P&D |
| [`PAPIC/`](PAPIC) | [Dubbern/PAPIC](https://github.com/Dubbern/PAPIC) | AQUA-SENSE: monitoramento óptico em linha de efluentes | 🔵 Pesquisa / P&D — etapa conceitual |

### ⚡ Qualidade de Energia Elétrica

Linha dedicada ao estudo e desenvolvimento de soluções para **Qualidade de Energia Elétrica (QEE)**, aquisição de grandezas elétricas, análise de sinais, conteúdo harmônico e monitoramento energético.

Principais tecnologias e conceitos:

- ESP32;
- PZEM-004T;
- Arduino;
- C/C++;
- Python;
- PSIM;
- FFT;
- DSP;
- Processamento de sinais;
- DHT/THD;
- Harmônicas;
- Tensão e corrente RMS;
- Potência ativa;
- Fator de potência;
- IoT;
- Edge Computing.

A linha investiga a evolução da aquisição de sinais elétricos para sistemas de monitoramento capazes de identificar padrões, eventos e anomalias.

**Submódulo:** `Qualidade-de-Energia`

---

### 🏠 Smart Home / IoT

Linha dedicada à evolução de sistemas embarcados e IoT para **automação residencial e infraestrutura inteligente**.

A pesquisa explora a integração entre dispositivos físicos, sensores, atuadores, gateways, plataformas de automação e sistemas de Inteligência Artificial.

Principais tecnologias e conceitos:

- ESP32;
- Sistemas embarcados;
- IoT;
- MQTT;
- Home Assistant;
- n8n;
- APIs;
- Webhooks;
- Automação;
- Edge Computing;
- Agentes de IA;
- Modelos locais;
- Orquestração;
- Monitoramento;
- Automação baseada em contexto.

Essa linha evolui de dispositivos conectados e automações determinísticas para uma arquitetura na qual **dados, contexto e IA** possam participar da tomada de decisão.

**Submódulo:** `Dubbern-House-Automation`

---

### 🔧 Sistemas Embarcados / Eletrônica

Linha voltada ao desenvolvimento de sistemas embarcados, instrumentação e prototipação eletrônica, servindo como base para diferentes experimentos de Engenharia Elétrica.

Principais tecnologias e conceitos:

- Microcontroladores ARM;
- TM4C1294;
- ESP32;
- Arduino;
- C/C++;
- Comunicação serial;
- Sensores;
- Aquisição de dados;
- Instrumentação;
- Circuitos eletrônicos;
- Sistemas de controle;
- IoT;
- Prototipação.

Essa frente representa a camada de engenharia física sobre a qual outras linhas podem ser construídas, conectando **hardware, firmware, sensores e sistemas computacionais**.

**Submódulo:** `Sistemas-Embarcados`

---

## 🏗️ Arquitetura do Repositório

O repositório principal funciona como uma camada de organização e integração das três linhas.

```text
Engenharia-Elétrica
│
├── Qualidade-de-Energia/
│   └── Submodule
│
├── Dubbern-House-Automation/
│   └── Submodule
│
└── Sistemas-Embarcados/
    └── Submodule
```

A arquitetura conceitual do ecossistema é:

```text
                    REPOSITÓRIO PRINCIPAL
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           QEE          Smart Home    Embedded
              │            │            │
              └────────────┼────────────┘
                           ▼
                    Aquisição de Dados
                           │
                           ▼
                    Processamento
                           │
                           ▼
                      IoT / Edge
                           │
                           ▼
                      Automação
                           │
                           ▼
                  Inteligência / IA
                           │
                           ▼
                Infraestrutura Inteligente
```

O uso de **Git submodules** permite manter cada projeto como um repositório independente, preservando seu histórico, versionamento e ciclo de desenvolvimento.

---

## ⚙️ Funcionamento do Ecossistema

Embora os submódulos sejam independentes, existe uma relação tecnológica entre eles.

O fluxo de evolução pode ser representado por:

```text
Fenômeno físico
      ↓
Sensoriamento
      ↓
Instrumentação
      ↓
Aquisição
      ↓
Processamento
      ↓
Dados
      ↓
IoT / Comunicação
      ↓
Monitoramento
      ↓
Automação
      ↓
Inteligência
      ↓
Decisão
      ↓
Ação
```

Essa estrutura permite conectar diferentes níveis da engenharia:

- **Hardware** para interação com o ambiente;
- **Firmware** para aquisição e controle;
- **Software** para processamento;
- **IoT** para comunicação;
- **Automação** para execução;
- **IA** para interpretação e decisão.

---

## 🧠 Inteligência / Modelagem

A Inteligência Artificial não é necessariamente o ponto de partida dos projetos, mas representa uma camada de evolução do ecossistema.

As linhas de pesquisa podem posteriormente incorporar:

- Machine Learning;
- Detecção de anomalias;
- Classificação de eventos;
- Modelagem preditiva;
- IA Generativa;
- AI Agents;
- RAG;
- Memória contextual;
- Function calling;
- Planejamento;
- Automação inteligente;
- Sistemas multiagentes.

A visão é utilizar IA sobre uma infraestrutura já capaz de **perceber, medir, comunicar e controlar** o ambiente.

```text
Sensores
   ↓
Dados
   ↓
Contexto
   ↓
IA
   ↓
Decisão
   ↓
Automação
```

---

## 🧪 Desenvolvimento Experimental

As linhas do repositório seguem uma abordagem incremental de pesquisa e desenvolvimento:

```text
Problema
   ↓
Conceito
   ↓
Projeto
   ↓
Protótipo
   ↓
Experimentação
   ↓
Aquisição de dados
   ↓
Processamento
   ↓
Validação
   ↓
Implementação
   ↓
Integração
   ↓
Evolução
```

Essa abordagem permite preservar a origem acadêmica dos projetos sem limitar sua evolução a protótipos experimentais.

O objetivo é transformar conhecimento de engenharia em **artefatos técnicos, arquiteturas, experimentos e aplicações reutilizáveis**.

---

## 🛠️ Tecnologias

| Categoria | Tecnologias / Conceitos |
|---|---|
| Linguagens | C, C++, Python |
| Sistemas embarcados | ARM, TM4C1294, ESP32, Arduino |
| Instrumentação | Sensores, PZEM-004T, condicionamento de sinais |
| Processamento | DSP, FFT, filtragem, análise temporal e espectral |
| Simulação | PSIM |
| IoT | MQTT, Wi-Fi, APIs, Webhooks |
| Automação | Home Assistant, n8n |
| Inteligência | Machine Learning, IA Generativa, AI Agents, RAG |
| Edge Computing | Processamento local e dispositivos edge |
| Infraestrutura | Linux, servidores, VPS, computadores locais |
| Versionamento | Git, GitHub, Git Submodules |

---

## 📊 Resultados

Como o repositório reúne linhas de pesquisa em diferentes estágios, os resultados são avaliados individualmente em cada submódulo.

Os projetos podem gerar:

- Protótipos funcionais;
- Sistemas embarcados;
- Dados experimentais;
- Análises de sinais;
- Indicadores elétricos;
- Sistemas de monitoramento;
- Automações;
- Arquiteturas de IoT;
- Dashboards;
- Modelos computacionais;
- Demonstrações experimentais;
- Bases para aplicações de IA.

Os resultados quantitativos e validações específicas devem ser consultados na documentação de cada submódulo.

---

## 🌐 Aplicações

As tecnologias desenvolvidas neste ecossistema possuem aplicações potenciais em:

- Engenharia Elétrica;
- Instrumentação;
- Monitoramento energético;
- Qualidade de Energia Elétrica;
- Automação residencial;
- Smart Home;
- Smart Buildings;
- IoT industrial;
- Edge Computing;
- Sistemas embarcados;
- Smart Energy;
- Smart Grids;
- Infraestrutura inteligente;
- Smart Cities.

---

## 🔭 Visão de Longo Prazo

A visão do repositório é evoluir de projetos independentes de Engenharia Elétrica para um **ecossistema integrado de infraestrutura inteligente**.

```text
Engenharia Elétrica
        ↓
Sistemas Embarcados
        ↓
Sensoriamento
        ↓
IoT
        ↓
Aquisição de Dados
        ↓
Processamento
        ↓
Automação
        ↓
Inteligência Artificial
        ↓
Smart Home
        ↓
Smart Building
        ↓
Smart Grid
        ↓
Smart City
```

A longo prazo, os conhecimentos e componentes desenvolvidos em cada linha podem convergir para arquiteturas maiores de **Smart Energy, automação e infraestrutura inteligente**.

---

## 🚀 Roadmap

### Fase 1 — Organização

- [x] Estruturar o repositório principal;
- [x] Definir as linhas de pesquisa;
- [x] Separar os projetos em submódulos;
- [x] Padronizar a documentação.

### Fase 2 — Evolução dos Submódulos

- [ ] Expandir os projetos de QEE;
- [ ] Evoluir a infraestrutura Smart Home;
- [ ] Expandir experimentos com sistemas embarcados;
- [ ] Documentar novos experimentos;
- [ ] Consolidar arquiteturas reutilizáveis.

### Fase 3 — Integração

- [ ] Integrar aquisição de dados;
- [ ] Integrar monitoramento energético;
- [ ] Integrar dispositivos IoT;
- [ ] Explorar processamento distribuído;
- [ ] Criar interfaces comuns entre projetos.

### Fase 4 — Inteligência

- [ ] Aplicar Machine Learning;
- [ ] Explorar detecção automática de anomalias;
- [ ] Integrar agentes de IA;
- [ ] Desenvolver automações contextuais;
- [ ] Avaliar execução local de modelos.

### Fase 5 — Smart Infrastructure

- [ ] Consolidar arquitetura Smart Energy;
- [ ] Integrar Smart Home;
- [ ] Explorar aplicações em Smart Building;
- [ ] Investigar arquiteturas de Smart Grid;
- [ ] Avaliar aplicações futuras em Smart Cities.

---

## 🔮 Próximos Passos

- Evoluir continuamente os três submódulos;
- Manter documentação técnica individualizada;
- Criar integrações entre as diferentes linhas quando houver ganho técnico;
- Reutilizar componentes de hardware e software;
- Expandir aquisição e processamento de dados;
- Explorar arquiteturas distribuídas;
- Integrar automação e Inteligência Artificial;
- Consolidar uma arquitetura de infraestrutura inteligente;
- Documentar resultados experimentais e validações.

---

## 🧩 Relação com Outros Projetos

Este repositório representa uma **linha de base tecnológica** para outros projetos desenvolvidos posteriormente em IoT, automação, Inteligência Artificial e infraestrutura inteligente.

A relação pode ser representada por:

```text
Engenharia Elétrica
        ↓
Sistemas Embarcados
        ↓
Qualidade de Energia
        ↓
IoT / Smart Home
        ↓
Automação
        ↓
Dados
        ↓
Inteligência Artificial
        ↓
Sistemas Inteligentes
```

O objetivo não é transformar todos os projetos em um único sistema, mas permitir que conhecimentos, componentes e arquiteturas desenvolvidos em uma linha possam alimentar outras quando houver compatibilidade técnica.

---

## 📚 Referências e Links

### Ecossistemas e Tecnologias

- [Texas Instruments](https://www.ti.com/)
- [Espressif Systems — ESP32](https://www.espressif.com/en/products/socs/esp32)
- [Arduino](https://www.arduino.cc/)
- [Python](https://www.python.org/)
- [PSIM — Altair](https://altair.com/psim)
- [Home Assistant](https://www.home-assistant.io/)
- [n8n](https://n8n.io/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)

### Engenharia Elétrica e Energia

- [ANEEL](https://www.gov.br/aneel/)
- [PRODIST](https://www.gov.br/aneel/pt-br/centrais-de-conteudos/procedimentos-regulatorios/prodist)
- [IEEE Power & Energy Society](https://www.ieee-pes.org/)
- [IEEE Standards Association](https://standards.ieee.org/)
- [IEC — International Electrotechnical Commission](https://www.iec.ch/)

---

## 🔵 Status

**Pesquisa / P&D — Repositório ativo de pesquisa aplicada e desenvolvimento tecnológico.**

O repositório permanece em evolução. Os três submódulos possuem ciclos de desenvolvimento próprios e podem apresentar diferentes níveis de maturidade, desde pesquisa e prototipação até implementações experimentais.

O status detalhado de cada projeto deve ser consultado no README correspondente ao respectivo submódulo.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE). Vale para o conteúdo próprio; cada submódulo mantém a licença do repositório de origem.
