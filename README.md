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
flowchart TD
    A["Gatilho: Novo Cadastro (Webhook) ou Varredura (6 meses)"] --> B["1. Sistema Condominial (API / Banco de Dados)<br/>Busca cadastros de moradores"]
    B --> C{"2. Validação de Regras (Nó Filter / IF)<br/>Status Ativo + Celular com DDD?"}
    C -- Não --> D["Descarta registro inativo ou sem telefone válido"]
    C -- Sim --> E["3. API do WhatsApp (Evolution API / Z-API)<br/>Consulta participantes atuais da lista"]
    E --> F["4. Cruzamento de Dados (Nó Merge)<br/>Compara base do sistema x lista oficial"]
    F --> G{"Contato já está na lista?"}
    G -- Sim --> H["Ignora (Garante zero duplicidade)"]
    G -- Não --> I["5. API do WhatsApp (HTTP Request)<br/>Adiciona morador na lista de transmissão"]
    I --> J["6. Log Operacional (WhatsApp / E-mail)<br/>Envia resumo de inclusões para a equipe do SAM"]
