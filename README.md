# 🤖 Automação de Comunicados Condominiais — SAM (n8n)

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![WhatsApp API](https://img.shields.io/badge/WhatsApp_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=for-the-badge&logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Arquitetura_Documentada-blue?style=for-the-badge)

Arquitetura de workflow desenvolvida no **n8n** para automatizar a verificação, higienização e inclusão de moradores ativos (proprietários e inquilinos) na lista oficial de transmissão de comunicados do **Serviço de Atendimento ao Morador (SAM)**.

> *Projeto desenvolvido durante o **Bootcamp Automação com n8n (Santander Open Academy & DIO)**, aplicando automação de processos a um gargalo operacional real de gestão condominial.*

---

### 🎯 Problema & Objetivo

Na rotina operacional de um condomínio, a atualização manual de listas de transmissão gera atrasos na comunicação com novos moradores, retrabalho administrativo e risco de envio de comunicados para ex-residentes.

**Objetivo da automação:**
* Executar uma **varredura retroativa de 6 meses** para sincronizar moradores já cadastrados que ficaram fora da lista.
* Operar de forma contínua via **gatilho (Webhook / Schedule)** para incluir automaticamente cada novo cadastro ativo em tempo real.

---

### 🗺️ Arquitetura do Fluxo (Fluxograma)

O diagrama abaixo representa a lógica completa de ingestão, validação de regras de negócio, deduplicação e notificação do workflow:

```mermaid
flowchart LR
    A["Gatilho<br/>Webhook / 6 meses"] --> B["1. Sistema<br/>Busca moradores"]
    B --> C{"2. Filtro<br/>Ativo + DDD?"}
    C -- Não --> D["Descarta"]
    C -- Sim --> E["3. WhatsApp API<br/>Consulta lista"]
    E --> F["4. Nó Merge<br/>Cruza dados"]
    F --> G{"Já está<br/>na lista?"}
    G -- Sim --> H["Ignora"]
    G -- Não --> I["5. WhatsApp API<br/>Adiciona contato"]
    I --> J["6. Log SAM<br/>Envia resumo"]
```
