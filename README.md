# 🛡️ Projeto SIEM + SOAR: Detecção e Resposta Automatizada com Wazuh e Shuffle

Este repositório documenta a implementação de uma arquitetura de monitoramento de segurança e resposta a incidentes (SecOps), integrando o **Wazuh (SIEM)** para detecção de ameaças em tempo real e o **Shuffle (SOAR)** para automação de alertas via Webhook e requisições HTTP.

---

## 🏗️ Arquitetura do Projeto

O fluxo de operação segue o pipeline abaixo:

```text
[Logs do Sistema / Endpoint] 
       │
       ▼
[Wazuh Manager (SIEM)] ──► Avalia regras customizadas (local_rules.xml)
       │
       ▼ (Gatilho de Alerta Crítico)
[Integração Webhook]   ──► Envia payload JSON via ossec.conf
       │
       ▼
[Shuffle (SOAR)]       ──► Executa o workflow (Alerta_Siem) e dispara requisição HTTP
```

---

## 📂 Estrutura do Repositório

```text
projeto-siem-wazuh/
├── shuffle/
│   ├── docker-compose.yml          # Orquestração dos contêineres do Shuffle
│   └── workflows/
│       └── workflow.json           # Fluxo exportado (Webhook 1 -> Http 1)
└── wazuh/
    ├── config/                     # Configurações de certificados, cluster, indexer e dashboard
    ├── custom/
    │   ├── local_rules.xml         # Regras de detecção personalizadas (PoC IFRN)
    │   └── ossec.conf              # Configuração principal e integração com o Shuffle
    └── docker-compose.yml          # Orquestração da stack Wazuh (Manager, Indexer, Dashboard)
```

---

## 🚨 Regras de Detecção Customizadas (`local_rules.xml`)

Foram desenvolvidas regras específicas no Wazuh Manager para identificar comportamentos suspeitos, escalonamento de privilégios e simulações de ataque:

| Rule ID | Nível | Gatilho / Padrão Detectado | Descrição do Alerta |
| :--- | :---: | :--- | :--- |
| **`100001`** | `15` | `Ataque_PoC` | **POC IFRN:** Simulação de Ataque Crítico Detectada! |
| **`100010`** | `12` | `for root from` (SID `5715`) | Login SSH direto utilizando a conta `root`. |
| **`100011`** | `12` | `/etc/ssh/sshd_config` (SIDs `550, 553, 554`) | Alteração crítica no arquivo de configuração do servidor SSH. |
| **`100012`** | `10` | `nc`, `nmap`, `ncat`, `netcat`, `tcpdump` (SID `5402`) | Execução de ferramentas de rede ou reconhecimento via `sudo`. |
| **`100013`** | `10` | `chmod 777` ou `chmod -R 777` (SID `5402`) | Aplicação de permissões inseguras (`777`) via `sudo`. |
| **`100014`** | `10` | `systemctl stop/disable`, `service docker/ssh stop` (SID `5402`) | Parada ou desativação de serviços críticos via `sudo`. |

---

## ⚙️ Como Reproduzir o Ambiente

### 1. Subir os contêineres do Wazuh
```bash
cd wazuh
docker compose up -d
```

### 2. Aplicar as regras e integrações customizadas
Copie os arquivos da pasta `wazuh/custom/` para o volume/diretório correspondente do Wazuh Manager (`local_rules.xml` e `ossec.conf`) e reinicie o serviço do manager para carregar as regras.

### 3. Subir o Shuffle e importar o Workflow
```bash
cd ../shuffle
docker compose up -d
```
1. Acesse a interface web do Shuffle.
2. Vá na aba **Workflows** e clique no botão de importar (**Import Workflow**).
3. Selecione o arquivo `shuffle/workflows/workflow.json`.
4. Inicie o nó **Webhook 1**, copie a **Webhook URI** gerada e atualize o bloco `<integration>` dentro do `ossec.conf` do Wazuh.

---

## 🔒 Boas Práticas de Segurança
* Certifique-se de alterar senhas padrão nos arquivos `docker-compose.yml` e hashes em `internal_users.yml` antes de utilizar este ambiente em produção.
