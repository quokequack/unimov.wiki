# Escopo do Projeto

## Objetivo Geral

Desenvolver uma plataforma web (PWA) para gerenciamento de transporte estudantil
intermunicipal, permitindo o controle de inscrições, rotas, alunos, frequência e
comunicação entre estudantes, motoristas, fiscais e secretarias governamentais.

---

## Requisitos Funcionais

### Gestão de Usuários

- Cadastro e autenticação de usuários
- Perfis de acesso:
  - Administrador
  - Secretaria / Entidade Governamental
  - Motorista
  - Fiscal / Líder de Rota
  - Aluno

---

### Gestão de Secretarias / Entidades Governamentais

- Cadastro de secretarias
- Cadastro de transportes vinculados à secretaria
- Cadastro de motoristas
- Cadastro de vagas por transporte
- Cadastro de viagens
  - Definição das datas previstas para as viagens
  - Geração automática de QR Code 5 minutos antes do horário de início da viagem
    *(sujeito a revisão — ver Pendências)*
- Cadastro de pontos de embarque
- Cadastro de destinos
- Cadastro de rotas (relação entre ponto de embarque e destino)
- Gerenciamento de períodos de inscrição:
  - Definição da data de abertura e fechamento do período
  - Análise, aprovação ou recusa de solicitações de cadastro de alunos

---

### Inscrições de Alunos

- Inscrições periódicas destinadas ao cadastro e recadastro dos alunos para receber
  o benefício
- Documentos necessários para inscrição:
  - RG
  - CPF
  - Comprovante de residência
  - Foto
  - Declaração de matrícula
- Status da solicitação de cadastro:
  - **Pendente de análise**
  - **Cadastrado**
  - **Recusado**
- Acompanhamento do status da inscrição pelo próprio aluno

---

### Gestão de Alunos

- Cadastro de alunos
- Vinculação de alunos a rotas específicas
- Geração de **carteirinha digital** pelo sistema
- Marcação de frequência:
  - Realizada pelo aluno até o dia anterior à viagem
  - Opções:
    - Ida
    - Volta
    - Ambos
- Cancelamento de marcação até o dia da viagem (com justificativa obrigatória)
- Bloqueio de acesso ao sistema caso o aluno não cumpra **30% da frequência escolar
  no semestre**, indicando abandono do curso

---

### Controle de Embarque

- O QR Code da viagem **somente é gerado para alunos que confirmaram presença**
  previamente
- Confirmação de presença no embarque:
  - Realizada pelo motorista ou Fiscal / Líder de Rota *(a ser definido — ver
    Pendências)*
  - Via leitura do QR Code do aluno
  - Confirmação de:
    - Ida
    - Volta

---

### Status da Viagem

- **Não confirmado** — padrão desde o início do semestre
- **Confirmado** — após o aluno confirmar presença para a viagem do dia seguinte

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

- Sistema web responsivo (PWA)
- Interface intuitiva e de fácil usabilidade
- Controle de acesso baseado em perfis
- Segurança de dados (autenticação e autorização)
- Geração de QR Code com tempo e acesso controlados
- Disponibilidade mínima de 99%
- Banco de dados relacional estruturado
- Escalabilidade para múltiplas instituições
- Configuração de regras de PR no repositório (a cargo do Tech Lead)
- Dockerização da aplicação (planejada para contexto futuro)

---

## Fluxo de Trabalho (Visão Geral)

1. A secretaria realiza o cadastro inicial:
   - Transportes
   - Motoristas
   - Rotas
   - Viagens e datas previstas
   - Vagas disponíveis
   - Período de inscrições

2. O aluno:
   - Acessa a Landing Page pública
   - Preenche o formulário de inscrição com os documentos exigidos
   - Acompanha o status da sua solicitação

3. A secretaria:
   - Analisa a solicitação do aluno
   - Aprova ou recusa o pedido de vinculação à rota

4. O aluno (após aprovação):
   - Recebe a carteirinha digital gerada pelo sistema
   - Marca sua presença até o dia anterior à viagem:
     - Ida
     - Volta
     - Ambos

5. O sistema:
   - Gera automaticamente o QR Code da viagem **apenas para alunos que confirmaram
     presença**, 5 minutos antes do horário de início *(sujeito a revisão — ver
     Pendências)*

6. O motorista ou Fiscal / Líder de Rota *(a definir)*:
   - Realiza a leitura do QR Code do aluno no momento do embarque
   - Confirma a presença (ida e/ou volta)

7. A secretaria:
   - Acompanha relatórios de ocupação
   - Monitora frequência dos alunos por semestre
   - Analisa dados de utilização das rotas
   - Bloqueia acesso ao sistema de alunos com frequência abaixo de 30%

---

## Pesquisa Survey *(em paralelo)*

- **Andrezza** e **Maria Luísa** conduzirão uma pesquisa survey via Google Forms
  junto a alunos do interior que utilizam transporte oferecido pela prefeitura
- Objetivo: levantar dificuldades no processo de participação no benefício
- Será desenvolvida em paralelo ao projeto, sem impactar o cronograma de entregas

---

## Pendências / Pontos em Aberto

- **Fiscal da viagem**: ainda não definido quem será o responsável pela confirmação
  de embarque — motorista ou Fiscal / Líder de Rota. **Renilson** entrará em contato
  com o líder de rota atual (Campo Alegre → Maceió) para coletar mais informações
- **Fluxo completo da viagem**: não finalizado; depende da resolução da questão do
  fiscal

---

## Prioridades de Desenvolvimento

1. Fluxo de cadastro do aluno para receber o benefício
2. Cadastro de usuários
3. Fluxo de login de usuários e alunos

---

## Primeiras Telas (Design)

### Páginas Públicas — Landing Page (fora do PWA)

- Dashboard público
- Formulário de cadastro do aluno
- Acompanhamento da inscrição

### Páginas Restritas — PWA

- Tela de login
- Tela de cadastro de usuários
- Tela de cadastro de alunos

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
- Dockerização (futura)
- Hospedagem em servidor cloud
- Registro de domínio

---

## Backlog do Projeto

### Descoberta e Estratégia

- Definição de personas
- Mapeamento de casos de uso
- User Stories
- Jobs to be Done
- Pesquisa Survey (em paralelo)

### UX/UI

- Criação do design (protótipo de alta fidelidade)
- Definição do Design System
- Esboço das telas prioritárias (Landing Page e PWA)

### Arquitetura

- Modelagem do banco de dados (foco inicial: fluxo de cadastros — alunos,
  secretarias, motoristas)
- Definição da arquitetura do sistema

### Desenvolvimento

- Implementação Backend
- Implementação Frontend
- Integração entre serviços

### DevOps

- Configuração de regras de PR (Igor — Tech Lead)
- Configuração de CI/CD
- Dockerização (futura)
- Deploy em ambiente de produção
- Monitoramento
