# Política de Operação e Segurança de Sistemas — NEXA Biomech

**Empresa:** NEXA Biomech (Pesquisa e Desenvolvimento de Próteses Robóticas)  
**Cenário:** Prédio Único de 4 Andares (60 funcionários · 50 desktops · 10 notebooks · 1 servidor físico · 3 VMs)  
**Domínio Corporativo:** `nexabiomech.local`  
**Diretório no Repositório:** `03-Sistemas-Operacionais/`  

---

## 1. Objetivo e Escopo

Este documento estabelece os procedimentos obrigatórios de **operação, manutenção, segurança da informação, controle de acesso e auditoria** aplicados ao parque computacional e aos servidores da **NEXA Biomech**.

O escopo abrange:
* **60 estações de trabalho:** 10 desktops `PERFIL-ADM`, 10 notebooks `PERFIL-MOB`, 32 desktops `PERFIL-TEC` e 8 workstations `PERFIL-ENG` (Windows 11 Pro / Pro for Workstations 24H2 x64).
* **Infraestrutura Central (4º Andar):** 1 servidor físico `SRV-NEXA-01` (Windows Server 2022 Standard Hyper-V) e 3 máquinas virtuais (`VM-DC-01`, `VM-FS-01` e `VM-DEV-MON`).
* **Periféricos e Ativos Integrados:** 6 multifuncionais Brother DCP-L5662DN e o sistema de monitoramento térmico `IOT-TEMP-01`.

---

## 2. Matriz Resumida de Procedimentos Operacionais (O Quê, Responsável, Frequência e Verificação)

Em conformidade com as diretrizes de governança de TI, cada rotina operacional possui dono definido, periodicidade fixa e método objetivo de auditoria:

| Controle / Procedimento | O Quê (Ação Executada) | Responsável | Frequência | Como Verificar (Evidência) |
| :--- | :--- | :--- | :--- | :--- |
| **Gestão de Atualizações (Estações)** | Aplicação de patches de segurança e qualidade do Windows 11 via GPO / Windows Update for Business. | Analista de Infraestrutura (`GG-TI-ADMIN`) | Semanal (toda quarta-feira, às 19h00) | Relatório de conformidade do painel de gerenciamento e histórico do Windows Update. |
| **Gestão de Atualizações (Servidores)** | Homologação prévia e aplicação de patches no `SRV-NEXA-01`, `VM-DC-01`, `VM-FS-01` e `VM-DEV-MON` (`unattended-upgrades` / apt). | Coordenador de TI (`GG-TI-ADMIN`) | Mensal (3º domingo do mês, janela 02h00–05h00) | Logs do `apt` / Windows Update e verificação de status dos serviços no Zabbix pós-reinicialização. |
| **Proteção Endpoint (Antimalware)** | Varredura em tempo real, proteção contra ransomware e bloqueio de comportamento suspeito via Microsoft Defender for Business. | Analista de Segurança (`GG-TI-ADMIN`) | Contínua (24/7) + varredura completa aos sábados (03h00) | Painel central do Defender for Business e alertas integrados no Zabbix. |
| **Firewall de Host e Rede** | Filtragem de portas locais (Windows Defender Firewall / `UFW` no Ubuntu) combinada às ACLs das VLANs no Firewall MikroTik. | Coordenador de TI (`GG-TI-ADMIN`) | Contínua (24/7) + revisão trimestral | Auditoria de regras aplicadas via GPO (`gpresult /r`), comando `ufw status` e logs de bloqueio. |
| **Criptografia de Dados (BitLocker)** | Criptografia completa de disco com TPM 2.0 nos **10 notebooks (`PERFIL-MOB`)** e armazenamento das chaves de recuperação no Active Directory. | Técnico de Suporte (`GG-TI-ADMIN`) | Na entrega do equipamento + checagem mensal | Atributo `msFVE-RecoveryInformation` no Active Directory e status `manage-bde -status`. |
| **Logs e Auditoria Centralizada** | Registro de eventos de logon, falhas de autenticação, alterações em grupos privilegiados e acesso a arquivos sensíveis. | Analista de Segurança (`GG-TI-ADMIN`) | Contínua (retenção mínima de 90 dias) | Visualizador de Eventos (`Event Viewer` — IDs 4624, 4625, 4728, 4663) e logs `/var/log/auth.log`. |
| **Revisão de Contas e Acessos** | Auditoria de membros dos grupos `GG-*`, contas inativas e privilégios administrativos. | Coordenador de TI (`GG-TI-ADMIN`) | Trimestral (última sexta-feira do trimestre) | Exportação do Active Directory (`Get-ADGroupMember`) comparada à `tabela-mestra.xlsx`. |
| **Teste de Restauração de Backup** | Restauração simulada de arquivos departamentais e de uma VM completa em ambiente isolado (Regra 3-2-1). | Analista de Infraestrutura (`GG-TI-ADMIN`) | Mensal (1ª sexta-feira do mês) | Relatório assinado do Veeam Backup & Replication com registro de tempo (validação de RTO $\le$ 4 h). |

---

## 3. Detalhamento das Políticas Técnicas de Segurança

### 3.1 Política de Atualizações e Gestão de Vulnerabilidades
* **Estações de Trabalho (60 máquinas):** As atualizações cumulativas são baixadas automaticamente em segundo plano e agendadas para instalação fora do expediente principal (quarta-feira às 19h00), evitando interrupções nas bancadas de engenharia e prototipagem. Patches críticos de dia zero são aplicados em até 24 horas após liberação pelo fabricante.
* **Servidores (`SRV-NEXA-01` e VMs):** Nenhum servidor reinicia automaticamente em horário comercial. A equipe de TI valida os pacotes na primeira semana após o *Patch Tuesday* da Microsoft e executa a janela programada no 3º domingo do mês (02h00–05h00), realizando *checkpoint* prévio no Hyper-V antes da aplicação.
* **Softwares de Engenharia e Desenvolvimento:** Atualizações de SolidWorks, ANSYS, STM32CubeIDE e GitLab CE são controladas pela TI mediante solicitação formal da coordenação de Engenharia, garantindo compatibilidade entre projetos compartilhados.

### 3.2 Proteção contra Malware, Firewall e Controle de Periféricos
* **Proteção Endpoint:** Todas as estações Windows e VMs Windows Server operam com o **Microsoft Defender** gerenciado por GPO, com proteção em nuvem, proteção contra violação (*Tamper Protection*) e bloqueio de execução de scripts PowerShell não assinados (`AllSigned`).
* **Controle de Mídias Removíveis (USB):** Por política de grupo, portas USB de armazenamento em massa são **bloqueadas** nos setores administrativos (`1º Andar`) e de desenvolvimento/engenharia (`2º Andar`), prevenindo vazamento de propriedade intelectual (projetos CAD 3D e firmwares) e infecção por mídias externas. No `3º Andar` (Laboratório de Prototipagem), apenas gravadores de microcontroladores homologados têm liberação por ID de hardware.
* **Firewall Local:** Permanece ativo em todos os perfis (Domínio, Privado e Público), permitindo apenas tráfego estritamente necessário (SMB/Kerberos/DNS para o domínio, impressão para `VM-DC-01` e agentes Zabbix). Na VM Linux `VM-DEV-MON`, o `UFW` libera somente as portas `22/TCP` (SSH restrito à VLAN 60 da TI), `80/443/TCP` (GitLab/Grafana) e `10050-10051/TCP` (Zabbix).

### 3.3 Criptografia e Proteção de Dados em Trânsito e Repouso
* **Mobilidade (`PERFIL-MOB` — 10 notebooks):** Todos os 10 notebooks corporativos (Diretoria, Software, P&D, Testes e TI) possuem **BitLocker** ativado obrigatoriamente com algoritmo XTS-AES 256 bits integrado ao chip **TPM 2.0**, com backup automático da chave de recuperação no Active Directory (`VM-DC-01`).
* **Tráfego de Rede e Acesso Remoto:**
  * Compartilhamentos de rede no `VM-FS-01` exigem assinatura e criptografia **SMB 3.1.1**.
  * Acesso à interface web do GitLab CE (`VM-DEV-MON`) e ao painel de monitoramento utiliza **HTTPS (TLS 1.3)** com certificado interno emitido pela infraestrutura de TI.
  * Conexões externas eventuais da Diretoria ou TI ocorrem exclusivamente via **VPN IPsec/WireGuard** autenticada no Firewall MikroTik (`RB5009UG+S+IN`) com duplo fator de autenticação (MFA).

### 3.4 Registros de Logs, Monitoramento e Auditoria
* **Monitoramento Proativo (Zabbix + Grafana na `VM-DEV-MON`):** Coleta métricas 24/7 de CPU, memória RAM, espaço em disco dos arranjos RAID 1 e RAID 10, status dos serviços AD/DNS/DHCP, latência de switches/APs e alertas térmicos da sala de servidores (integrados à lógica do `IOT-TEMP-01`).
* **Auditoria de Eventos (Windows Server & Linux):**
  * **Logon e Autenticação:** Registra tentativas de login bem-sucedidas e falhas (bloqueio automático após 5 tentativas inválidas por 15 minutos).
  * **Acesso a Pastas Confidenciais:** Auditoria de leitura, gravação e exclusão ativada nas pastas `\\VM-FS-01\Diretoria`, `\\VM-FS-01\Adm_RH` e `\\VM-FS-01\Financeiro`.
  * **Retenção:** Os logs de segurança são arquivados por **90 dias** em volume protegido contra alteração por usuários comuns.

---

## 4. Governança de Contas Administrativas e Ciclo de Vida de Funcionários

### 4.1 Política de Senhas e Princípio do Menor Privilégio
* **Usuários Padrão (`func01.dir` a `func60.ti`):** Operam 100% do tempo sem privilégios de administrador local nas estações de trabalho. Qualquer instalação de software exige aprovação e elevação controlada pela equipe de TI.
* **Separação de Contas da TI (Modelo *Tiering*):** Os 6 colaboradores de TI (`func55.ti` a `func60.ti`) utilizam contas comuns no dia a dia (e-mail, navegação, documentação) e possuem contas nominais dedicadas exclusivamente para tarefas administrativas (`adm.func55` a `adm.func60`), rastreáveis nos logs de auditoria.
* **Segregação de Dados Confidenciais:** Conforme definido na planilha `usuarios-grupos-permissoes.xlsx`, administradores de TI gerenciam permissões e backups, mas têm bloqueio explícito (`Negado`) de leitura direta sobre o conteúdo das pastas da Diretoria, RH e Financeiro.
* **Requisitos de Senha (GPO):** Mínimo de **12 caracteres** para usuários comuns e **16 caracteres** para contas `adm.*`, exigindo complexidade (maiúsculas, minúsculas, números e símbolos), expiração a cada 90 dias (usuários) / 60 dias (administradores) e histórico impedindo reutilização das últimas 10 senhas.

### 4.2 Fluxo de Entrada, Movimentação e Saída de Funcionários
1. **Admissão (*Onboarding*):**
   * O setor de RH (`GG-ADM-RH`) abre chamado formal com 48 horas de antecedência informando departamento, cargo e andar.
   * A TI cria a conta nominal (`funcXX.setor`) na Unidade Organizacional (`OU`) correspondente, associa ao grupo de segurança `GG-*` do setor, configura o redirecionamento de pastas para o `VM-FS-01` e entrega o equipamento inventariado mediante termo de responsabilidade.
2. **Mudança de Setor ou Cargo:**
   * Mediante solicitação formal do gestor e do RH, a TI remove o usuário do grupo `GG-*` anterior e o inclui no novo grupo, evitando acúmulo indevido de permissões (*privilege creep*).
3. **Desligamento (*Offboarding*):**
   * No momento exato da comunicação pelo RH, a TI executa a **desativação imediata** da conta no Active Directory, revoga sessões VPN/GitLab ativas e recolhe o equipamento (especialmente notebooks `PERFIL-MOB`).
   * Os arquivos de trabalho da pasta pessoal do colaborador permanecem retidos em arquivo morto por **60 dias** sob custódia do gestor do departamento antes da exclusão definitiva.

---

## 5. Integração com Continuidade de Negócios e Demais Disciplinas

Esta política opera em conjunto com os demais artefatos da pasta `03-Sistemas-Operacionais/`:
* **`matriz-de-sistemas.xlsx`:** Garante que todos os sistemas escolhidos possuem suporte oficial de segurança da Microsoft e Canonical (Ubuntu 24.04 LTS até 2029).
* **`catalogo-de-servicos.xlsx` e `servicos.drawio`:** Mapeia exatamente onde cada serviço protegido é executado (`VM-DC-01`, `VM-FS-01` e `VM-DEV-MON`).
* **`usuarios-grupos-permissoes.xlsx`:** Implementa tecnicamente a matriz de permissões NTFS e grupos do Active Directory aqui normatizada.
* **`backup-recuperacao-licencas.xlsx`:** Complementa a segurança preventiva com a estratégia de recuperação **Regra 3-2-1** ($RPO \le 24\text{ h}$ e $RTO \le 4\text{ h}$).