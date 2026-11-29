# Projeto de Infraestrutura Computacional — NEXA Biomech

## Resumo

Planejamento completo da infraestrutura computacional para a **NEXA Biomech**, um centro privado de pesquisa, desenvolvimento e prototipagem de próteses robóticas de membros superiores. A estrutura adota o **Cenário B**, consistindo em um prédio único de quatro andares que abriga Administração, Engenharia/Desenvolvimento, Pesquisa/Testes e TI, totalizando **60 funcionários**. A solução técnica proposta integra arquitetura de hardware, sistemas operacionais, topologia de rede segmentada e um protótipo de IoT para monitoramento térmico da sala de servidores.

### Visão Geral dos Números do Projeto

- **Estrutura Física:** 1 sede de 4 andares (10 departamentos / 60 colaboradores)
- **Hardware:** 50 desktops (`PERFIL-ADM`, `PERFIL-TEC`, `PERFIL-ENG`), 10 notebooks (`PERFIL-MOB`), 1 servidor (`SRV-NEXA-01`), 1 nobreak 3000VA e 6 impressoras
- **Sistemas e Virtualização:** Windows 11 Pro / Pro for Workstations 24H2, Windows Server 2022 Standard (Hyper-V + 2 VMs) e Ubuntu Server 24.04 LTS (1 VM)
- **Rede e Conectividade:** 7 VLANs (`10.<andar>.<vlan>.0`), 130 portas de switches (82 usadas / 48 livres) e 4 Access Points Wi-Fi 6
- **Monitoramento IoT:** 1 estação térmica (`IOT-TEMP-01`) com Arduino Uno R3 e sensor TMP36 na sala de servidores

## Organização do Repositório

- `01-Empresa/`: Descrição da empresa, estrutura do prédio de 4 andares, organograma, necessidades tecnológicas por departamento e distribuição dos 60 funcionários (`tabela-mestra.xlsx`).
- `02-Arquitetura/`: Levantamento por setor (`levantamento-de-necessidades.xlsx`), perfis e compatibilidade (`perfis-e-compatibilidade.xlsx`), dimensionamento de servidor, RAID e energia (`servidores-raid-energia.xlsx`), comparação técnica (`comparacao-e-decisao.md`) e orçamento (`inventario-e-orcamento.xlsx`).
- `03-Sistemas-Operacionais/`: Matriz de sistemas e compatibilidade (`matriz-de-sistemas.xlsx`), catálogo de serviços (`catalogo-de-servicos.xlsx`), diagrama de serviços (`servicos.drawio` e `.png`), usuários e permissões (`usuarios-grupos-permissoes.xlsx`), política de operação e segurança (`operacao-e-seguranca.docx` e `.pdf`) e plano de backup e licenciamento (`backup-recuperacao-licencas.xlsx`).
- `04-Redes/`: Plantas baixas dos quatro andares (`plantas.drawio`), topologia lógica/física (`topologia.pkt`), imagens exportadas (`Imagens/`), plano de IPv4 e VLANs (`plano-ip-vlans.xlsx` e `vlans-e-acessos.xlsx`), inventário, contagem de portas e orçamento (`inventario-e-dimensionamento.xlsx` e `orcamento.xlsx`) e relatório de validação (`testes-e-validacao.docx` e `.pdf`).
- `05-Iot/`: Documentação do monitoramento térmico da sala de servidores (`descricao-do-projeto.md`), circuito com Arduino Uno (`circuito.png`), código-fonte (`codigo.ino`) e evidências dos três testes obrigatórios (`Teste de temperatura normal a 24 °C e Monitor Serial.png`, `Teste de temperatura atenção de 29 °C e Monitor Serial.png` e `Teste de temperatura critico a 35 °C e Monitor Serial.png`).
- `07-Referencias/`: Fontes de pesquisa, catálogos de fabricantes e documentações técnicas consultadas (`fontes-consultadas.md`).

## Como Consultar

Inicie a leitura pela pasta `01-Empresa/` para compreender o contexto operacional e a distribuição de postos da NEXA Biomech. Em seguida, percorra as pastas de `02` a `05` na ordem numérica. Dentro de cada diretório, as planilhas, diagramas e documentos técnicos demonstram as decisões de projeto, quantidades e orçamentos de forma integrada.

## Links Técnicos

- **Simulação IoT no Tinkercad:** [Monitor de Temperatura da Sala de Servidores — NEXA Biomech](https://www.tinkercad.com/things/b2jdqs66WQX-medidor-de-temperatura?sharecode=c22C3FEhAkmG6nMhoAsNOZw9SZ63KbWr5BZCC4SM0os)

## Ferramentas Utilizadas

Excel, Word, Draw.io, Cisco Packet Tracer, Tinkercad e GitHub.

## Controle e Privacidade

- **Última atualização:** 29/11/2026
- **Privacidade:** Este repositório público cumpre rigorosamente os requisitos de avaliação técnica e não contém nomes de integrantes, RAs, e-mails ou arquivos finais identificados.
