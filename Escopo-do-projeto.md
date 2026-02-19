# Escopo do Projeto

## Objetivo Geral

Desenvolver uma plataforma web para gerenciamento de transporte estudantil intermunicipal, permitindo o controle de rotas, alunos, frequência e comunicação entre estudantes, motoristas e prefeituras.

---

## Requisitos Funcionais

### Gestão de Usuários
- Cadastro e autenticação de usuários
- Perfis de acesso:
  - Administrador
  - Prefeitura
  - Motorista
  - Aluno

---

### Gestão de Prefeituras
- Cadastro de prefeituras
- Cadastro de transportes vinculados à prefeitura
- Cadastro de motoristas
- Cadastro de vagas por transporte
- Cadastro de viagens
  - Geração automática de QR Code 5 minutos antes do horário de início da viagem
- Cadastro de pontos de embarque
- Cadastro de destinos
- Cadastro de rotas (relação entre ponto de embarque e destino)

---

### Gestão de Alunos
- Cadastro de alunos
- Vinculação de alunos a rotas específicas
- Marcação de frequência:
  - Realizada pelo aluno até o dia anterior à viagem
  - Opções:
    - Ida
    - Volta
    - Ambos
- Cancelamento de marcação até o dia da viagem (com justificativa obrigatória)

---

### Controle de Embarque
- Confirmação de presença realizada pelo motorista
  - Leitura do QR Code do aluno
  - Confirmação de:
    - Ida
    - Volta

---

### Comunicação
- Disparo de e-mails automáticos:
  - Aceite da rota escolhida
  - Confirmação de marcação
  - Cancelamentos
  - Avisos importantes
  - Alterações de viagem

---

## Requisitos Não Funcionais

- Sistema web responsivo
- Interface intuitiva e de fácil usabilidade
- Controle de acesso baseado em perfis
- Segurança de dados (autenticação e autorização)
- Geração de QR Code com tempo controlado
- Disponibilidade mínima de 99%
- Banco de dados relacional estruturado
- Escalabilidade para múltiplas instituições

---

## Fluxo de Trabalho (Visão Geral)

1. A prefeitura realiza o cadastro inicial:
   - Transportes
   - Motoristas
   - Rotas
   - Viagens
   - Vagas disponíveis

2. O aluno:
   - Realiza seu cadastro na plataforma
   - Solicita vinculação a uma rota específica através de formulário

3. A prefeitura:
   - Analisa a solicitação do aluno
   - Aprova ou nega o pedido de vinculação à rota

4. O aluno (após aprovação):
   - Marca sua presença até o dia anterior à viagem
     - Ida
     - Volta
     - Ambos

5. O sistema:
   - Gera automaticamente o QR Code da viagem 5 minutos antes do horário de início

6. O motorista:
   - Realiza a leitura do QR Code do aluno no momento do embarque
   - Confirma a presença (ida e/ou volta)

7. A prefeitura:
   - Acompanha relatórios de ocupação
   - Monitora frequência dos alunos
   - Analisa dados de utilização das rotas

---

## Tecnologias Utilizadas

### Backend
- PHP (Laravel)
- MySQL

### Frontend
- TypeScript
- Vue.js

### Infraestrutura (Planejada)
- CI/CD
- Hospedagem em servidor cloud
- Registro de domínio

---

## Backlog do Projeto

### Descoberta e Estratégia
- Definição de personas
- Mapeamento de casos de uso
- User Stories
- Jobs to be Done

### UX/UI
- Criação do design (protótipo de alta fidelidade)
- Definição do Design System

### Arquitetura
- Modelagem do banco de dados
- Definição da arquitetura do sistema

### Desenvolvimento
- Implementação Backend
- Implementação Frontend
- Integração entre serviços

### DevOps
- Configuração de CI/CD
- Deploy em ambiente de produção
- Monitoramento