<div align="center">

# Erasmo Barros

**Estudante de Ciência da Computação (UFAPE) • Desenvolvimento Backend, Fullstack & Cloud**

Construo APIs REST, arquiteturas distribuídas, soluções serverless na AWS e integrações com IA generativa — unindo fundamentos de engenharia de software a problemas reais de negócio.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jose-erasmo/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/erasmobarros)
[![Demo Online](https://img.shields.io/badge/App_no_Ar_(EduPrompt)-059669?style=for-the-badge&logo=render&logoColor=white)](https://desafio-tecnico-ia-1.onrender.com)

`📍 Pernambuco, Brasil` &nbsp;•&nbsp; `🎯 Em busca de estágio em Backend, Fullstack, Cloud ou Dados`

</div>

---

### O que eu construo

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⚙️ Backend & APIs Robustas</h4>
      Desenvolvimento de serviços REST com validação estrita na borda, regras de negócio isoladas, concorrência controlada e testes automatizados.
    </td>
    <td width="50%" valign="top">
      <h4>☁️ Arquitetura Distribuída & Cloud</h4>
      Sistemas em microsserviços, comunicação assíncrona, containerização com Docker e infraestrutura como código 100% serverless na AWS.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🤖 IA Aplicada & Engenharia de Dados</h4>
      Integrações determinísticas com LLMs (saída JSON estrita, cache e resiliência), modelagem relacional/NoSQL e modelos de Visão Computacional.
    </td>
    <td width="50%" valign="top">
      <h4>🏢 Sistemas Corporativos (Salesforce)</h4>
      Modelagem de dados, automações idempotentes (Flows), componentes reativos (LWC/Apex) e controle granular de acesso (FLS).
    </td>
  </tr>
</table>

---

### 🚀 Projetos em Destaque

#### 1. Contador de Acessos Serverless na AWS
> Arquitetura 100% serverless provisionada via Infraestrutura como Código para contagem atômica de acessos em tempo real.

* **Arquitetura:** `Usuário → Amazon API Gateway → AWS Lambda (Python) → Amazon DynamoDB`
* **Destaques técnicos:** Provisionamento completo com **AWS CDK**, incremento atômico em modo *pay-per-request* e permissões restritas (*least privilege*) no IAM.
* **Stack:** ![AWS](https://img.shields.io/badge/AWS_CDK-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
* **Código:** [github.com/erasmobarros/contador-acessos-aws](https://github.com/erasmobarros/contador-acessos-aws)

<br>

#### 2. Simulador de Empréstimo Consignado
> Plataforma fullstack que consulta múltiplas instituições financeiras em paralelo e compara propostas em tempo real.

* **Arquitetura:** Padrão **Adapter (`BankGateway`)** desacoplando regras de cada banco, orquestrado via `Promise.all` com timeout individual de 3 segundos.
* **Destaques técnicos:** Validação de dígitos verificadores de CPF/CNPJ na borda com **Zod**, cálculo financeiro pela **Tabela Price** e testes unitários determinísticos com **Vitest**.
* **Stack:** ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
* **Código:** [github.com/erasmobarros/Desafio-tecnico-Estagio-em-Desenvolvimento](https://github.com/erasmobarros/Desafio-tecnico-Estagio-em-Desenvolvimento)

<br>

#### 3. Sistema de Gestão de Estoque e Faturamento
> Sistema distribuído baseado em microsserviços independentes para controle de saldo e emissão de notas fiscais.

* **Arquitetura:** `Frontend (Angular) → FaturamentoService (.NET 8) ⇄ EstoqueService (.NET 8)`
* **Destaques técnicos:** Baixa automática de saldo via REST durante o fechamento da nota com estratégia **Fail-Fast** para impedir inconsistências e interface reativa com **RxJS** e **Angular Material**.
* **Stack:** ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![.NET 8](https://img.shields.io/badge/.NET_8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
* **Código:** [github.com/erasmobarros/Korp_Teste_JoseErasmo](https://github.com/erasmobarros/Korp_Teste_JoseErasmo)

<br>

#### 4. Hub Educacional Inteligente (AI-Powered)
> Plataforma de catalogação pedagógica que utiliza IA generativa para estruturar descrições e taxonomia técnica automaticamente.

* **Arquitetura:** API REST assíncrona integrada ao **Google Gemini** com contrato de saída em JSON estrito validado via **Pydantic**.
* **Destaques técnicos:** Tratamento de respostas inesperadas da IA, endpoint `/health` para monitoramento de disponibilidade e logs estruturados de latência e tokens.
* **Stack:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
* **Código:** [github.com/erasmobarros/hub-educacional-inteligente](https://github.com/erasmobarros/hub-educacional-inteligente)

<br>

#### 5. LocaFácil — Gestão de Locadora de Veículos
> Aplicação web completa em camadas para centralizar frota, clientes, contratos de locação, pagamentos e devoluções.

* **Arquitetura:** `Next.js → API REST (Spring Boot) → Camada de Fachada & Domínio → PostgreSQL (Docker)`
* **Destaques técnicos:** Aplicação rigorosa de Orientação a Objetos (herança, abstração, polimorfismo), verificação de inadimplência, cálculo automático de diárias/multas e controle de ciclo de vida do veículo.
* **Stack:** ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
* **Código:** [github.com/erasmobarros/locafacil](https://github.com/erasmobarros/locafacil)

<br>

#### 6. Solar Mais CRM
> Solução CRM desenvolvida na plataforma Salesforce para automação comercial e gestão de visitas técnicas de energia solar.

* **Destaques técnicos:** Modelagem relacional (`Visita_Tecnica__c` Mestre-Detalhe com `Account`), **Record-Triggered Flow** idempotente gerando Tarefas e Oportunidades sem duplicidade, isolamento de dados financeiros via **Field-Level Security (FLS)** e painel gerencial.
* **Stack:** ![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white) ![Flows](https://img.shields.io/badge/Record--Triggered_Flows-032D60?style=flat-square) ![Security](https://img.shields.io/badge/FLS_%26_Permission_Sets-1B96FF?style=flat-square)
* **Código:** [github.com/erasmobarros/solar-mais-crm](https://github.com/erasmobarros/solar-mais-crm)

---

<details>
<summary><b>📂 Explorar mais projetos (IA, Visão Computacional, Go, LWC & Fundamentos)</b></summary>
<br>

| Projeto | Área | Destaques Técnicos | Stack |
| :--- | :--- | :--- | :--- |
| **[EduPrompt](https://desafio-tecnico-ia-1.onrender.com)** *(No ar)* | IA & Prompt Engineering | Testes A/B de prompts (Chain-of-Thought), cache local via hash MD5 e resiliência com *Exponential Backoff*. | Python, Flask, Gemini API |
| **Classificação de Pavimentos (Voxar Labs)** | Visão Computacional | Transfer Learning com **ResNet-18**, análise de dataset desbalanceado e ajuste de *Weighted Cross-Entropy Loss*. | Python, PyTorch, Scikit-Learn |
| **Mini Kanban de Tarefas** | Backend Concorrente | API REST sem frameworks externos (`net/http`), controle de concorrência com `sync.Mutex` e persistência assíncrona via *goroutines*. | Go, React, Vite |
| **[Ursus Park](https://github.com/erasmobarros/Ursus-Park-Salesforce)** | Salesforce Programático | Diretório reativo com *debouncing* (300 ms), comunicação entre componentes via **Lightning Message Service (LMS)** e Apex/SOQL. | LWC, Apex, JavaScript |
| **Malha Poligonal Face-Vértice** | Computação Gráfica | Estrutura topológica imutável (`record`), parser de arquivos `.off` e operações em complexidade $O(1)$ e $O(F)$. | Java 17+, JUnit/Testes |
| **[Reservas de Laboratórios](https://github.com/erasmobarros/Reservas_de_laboratorios_em_C)** | Sistemas & Memória | Alocação dinâmica (`malloc`/`realloc`), algoritmo anti-colisão de intervalos de horário e persistência em arquivo. | Linguagem C |

</details>

---

### 🛠️ Stack Tecnológica

**Backend & Linguagens**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Bancos de Dados, Cloud & Qualidade**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_(Lambda_%7C_API_Gateway_%7C_CDK)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**IA, Dados & Salesforce**
![Google Gemini](https://img.shields.io/badge/Google_Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Salesforce](https://img.shields.io/badge/Salesforce_(LWC_%7C_Apex_%7C_Flows)-00A1E0?style=flat-square&logo=salesforce&logoColor=white)

---

<div align="center">

### 📬 Vamos conversar?

Disponível para oportunidades de **estágio em desenvolvimento de software (remoto ou presencial em PE)** e projetos colaborativos.

[![LinkedIn](https://img.shields.io/badge/Conectar_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jose-erasmo/)

</div>
