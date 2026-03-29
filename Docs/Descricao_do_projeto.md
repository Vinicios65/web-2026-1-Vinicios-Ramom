# Descrição do projeto de acompanhamento psicossocial a ser desenvolvido para o Sistema Integrado Funcional e Unificado (SIFU)

---

## 1. Descrição do problema a ser solucionado

**Link do portfólio de referência:** https://ep.ufersa.edu.br/wp-content/uploads/portfolioep/pessoas/acompanhamentopsicossocial/index.html

O processo de acompanhamento psicossocial de servidores afastados da UFERSA é inteiramente manual e fragmentado. O perito do SASPM precisa preencher formulários em papel, encaminhá-los por e-mail para o Setor de Apoio Psicossocial (SAPS), que por sua vez registra as informações em planilhas compartilhadas e realiza contatos individuais por telefone ou e-mail sem rastreabilidade centralizada. Não há visibilidade do status do acompanhamento em tempo real para os gestores, e os indicadores trimestrais exigem consolidação manual. Erros de preenchimento e perda de informações são riscos constantes nesse fluxo descentralizado.

O sistema proposto digitaliza e centraliza todo esse fluxo dentro do SIFU, desde a triagem pericial até o encerramento do acompanhamento, com um assistente de IA que auxilia o perito a identificar a necessidade de acompanhamento com base nos dados do afastamento (CID-F e duração), reduzindo encaminhamentos equivocados e agilizando o suporte ao servidor.

---

## 1.1 Perfis de usuário

**SASPM — Perito**
Verifica, durante a perícia, se o afastamento é classificado como CID-F e se tem duração superior a 30 dias. Solicita concordância do servidor para o acompanhamento. Preenche o formulário de solicitação de acompanhamento psicossocial e encaminha para o SAPS via sistema. Usa o assistente de IA para confirmar se os critérios de encaminhamento estão presentes antes de submeter a solicitação.

**SAPS — Setor de Apoio Psicossocial (Psicólogo/Assistente Social)**
Recebe e analisa as demandas de acompanhamento encaminhadas pelo perito. Realiza o primeiro contato com o servidor (visita domiciliar, presencial ou remoto). Realiza reunião de análise com os profissionais envolvidos, definindo cronograma e estratégias. Agenda e registra os atendimentos subsequentes. Encaminha o servidor para a rede de apoio especializada quando necessário. Encerra o acompanhamento quando os critérios forem atendidos. Gera e envia o relatório quantitativo trimestral à diretora da DASS.

**Servidor (acompanhado)**
Recebe informações sobre o acompanhamento e concorda ou não com o encaminhamento. Participa dos atendimentos agendados pelo SAPS. Pode solicitar o encerramento do acompanhamento por iniciativa própria.

**Direção da DASS — Divisão de Atenção à Saúde do Servidor**
Recebe o relatório trimestral de quantitativo de servidores acompanhados. Acompanha os indicadores do processo (percentual de servidores acompanhados e número de afastamentos por CID-F). Tem visão gerencial sobre o andamento dos casos.

**Progepe — Pró-Reitoria de Gestão de Pessoas**
Órgão superior responsável pela gestão do processo. Tem acesso aos relatórios consolidados e indicadores anuais para tomada de decisão institucional.

---

## 1.2 Informações a serem armazenadas

### Acompanhamento Psicossocial

* Status do acompanhamento: `SOLICITADO` | `EM_ANDAMENTO` | `ENCERRADO` | `RECUSADO_PELO_SERVIDOR`
* Data da solicitação e data de início do acompanhamento
* CID-F do afastamento e duração do afastamento (dias)
* Indicador de concordância do servidor
* Motivo do encerramento: `ALTA_CLINICA` | `INICIATIVA_DO_SERVIDOR` | `AUSENCIA_DE_AFASTAMENTOS`
* Cronograma de atendimentos definido na reunião de análise
* Histórico de encaminhamentos para rede de apoio especializada

### Atendimentos

* Data, horário e modalidade (presencial / remoto / visita domiciliar)
* Profissional responsável (psicólogo ou assistente social)
* Status: `AGENDADO` | `REALIZADO` | `CANCELADO`
* Observações do atendimento (campo restrito ao SAPS)

### Documentos (arquivos armazenados no S3)

* **Formulário de solicitação de acompanhamento:** URL do arquivo, data de preenchimento, servidor solicitante (perito)
* **Prontuário do servidor:** URL do arquivo, atualizações registradas pelo SAPS
* **Relatório trimestral:** URL do arquivo, data de envio, período de referência
* **Termo de encaminhamento para rede de apoio:** URL do arquivo, data de emissão

### Servidor (acompanhado)

* Matrícula SIAPE, CPF, nome completo, e-mail institucional, telefone
* Setor de lotação e campus
* Histórico de afastamentos por CID-F

### Usuários do sistema

* **Perito SASPM:** SIAPE, CPF, nome, e-mail
* **Profissional SAPS:** SIAPE, CPF, nome, especialidade (psicólogo / assistente social), e-mail
* **Gestor DASS:** SIAPE, nome, e-mail
* **Gestor Progepe:** SIAPE, nome, e-mail

---
### 1.3 Estimativa de preço da infraestrutura AWS
**URL publica da estimativa:** https://calculator.aws/#/estimate?id=bdc6817cea7d89949b22b6e7be9e0ab304732ac9

## 2. Arquitetura do sistema

A solução adota arquitetura **serverless** na AWS, com frontend React rodando no browser do usuário e backend composto por funções Lambda acionadas via API Gateway. A triagem assistida por IA ocorre inteiramente no browser — sem Lambda dedicada para isso — usando o Transformers.js com um modelo ONNX quantizado hospedado no S3.

### Componentes

**Client (Navegador)**
Aplicação React + TypeScript estilizada com Tailwind CSS. O Transformers.js carrega o modelo ONNX do S3 uma única vez e o cacheia localmente no browser. Bibliotecas: React, TypeScript, Tailwind CSS, Axios, Zod, React Hook Form, React Router DOM, Motion, React Icons, Transformers.js.

**Route 53** — resolve o DNS da aplicação.

**API Gateway** — ponto de entrada de todas as requisições. Valida o token do Cognito antes de encaminhar para as Lambdas.

**Cognito** — gerencia autenticação e sessão de todos os perfis de usuário.

**Lambda CRUD** — processa operações em acompanhamentos, atendimentos e usuários. Lê e escreve no DynamoDB. Dispara notificações via SES em mudanças de status.

**Lambda OBJ** — gerencia upload e download de arquivos (formulários, prontuários, relatórios trimestrais, termos de encaminhamento) no S3.

**DynamoDB** — banco NoSQL que armazena acompanhamentos, atendimentos e usuários como documentos JSON. Dados do servidor acompanhado e do perito solicitante ficam embutidos no documento do acompanhamento, evitando joins.

**S3 Bucket** — armazena documentos dos acompanhamentos e o modelo de IA fine-tunado em formato ONNX quantizado, com CORS habilitado para leitura pelo browser.

**SES** — envia notificações automáticas de mudança de status por e-mail (novo encaminhamento recebido, atendimento agendado, relatório trimestral disponível).

### Fluxo principal (baseado no Manual do Processo UFERSA v1.0 — Acompanhamento Psicossocial)

1. Perito do SASPM faz login e acessa a tela de solicitação de acompanhamento
2. O assistente de IA (Transformers.js + modelo ONNX do S3) analisa os dados do afastamento (CID e duração) e indica se os critérios de encaminhamento estão presentes
3. Perito verifica a concordância do servidor e preenche o formulário de solicitação → Lambda CRUD salva no DynamoDB com status `SOLICITADO`
4. SAPS recebe a notificação via SES e acessa a fila de demandas
5. SAPS salva o formulário na pasta virtual do sistema → preenche o prontuário e o controle de quantitativo → status muda para `EM_ANDAMENTO`
6. SAPS realiza o primeiro contato com o servidor (visita, presencial ou remoto) e registra no sistema
7. SAPS realiza reunião de análise entre psicólogo e assistente social → define cronograma e estratégias → insere no sistema
8. SAPS agenda e registra os demais atendimentos conforme cronograma → notificações automáticas por SES
9. Quando necessário, SAPS encaminha o servidor para rede de apoio especializada → registra o encaminhamento e insere o Termo no S3 via Lambda OBJ
10. A cada trimestre: SAPS gera o relatório de quantitativo → envia à diretora da DASS via sistema
11. Ao encerrar: SAPS avalia que o servidor não apresenta mais afastamentos e que não há necessidade de continuidade, ou servidor solicita encerramento → status muda para `ENCERRADO`

---

## 3. Telas do sistema

### Telas do Perito (SASPM)

* **Dashboard** — visão geral das solicitações enviadas, status de cada acompanhamento e pendências de preenchimento
* **Nova Solicitação** — formulário de encaminhamento com dados do servidor, CID, duração do afastamento e indicador de concordância; assistente de IA valida os critérios em tempo real
* **Histórico de Encaminhamentos** — lista de todas as solicitações emitidas com status atual e acesso ao formulário preenchido

### Telas do SAPS (Psicólogo / Assistente Social)

* **Fila de Demandas** — listagem de novos encaminhamentos aguardando primeiro contato, com filtros por data e status
* **Prontuário do Servidor** — registro dos atendimentos realizados, cronograma definido, encaminhamentos para rede de apoio e histórico completo do caso
* **Agendar Atendimento** — formulário de agendamento com data, modalidade e profissional responsável; notificação automática para o servidor por SES
* **Encaminhar para Rede de Apoio** — registro e upload do Termo de Encaminhamento para profissional especializado
* **Relatório Trimestral** — geração automática do quantitativo de servidores acompanhados no período, com exportação em PDF e envio por SES à diretora da DASS
* **Encerrar Acompanhamento** — formulário de encerramento com motivo e data, alterando o status para `ENCERRADO`

### Telas da Direção da DASS

* **Painel de Indicadores** — visão gerencial com percentual de servidores acompanhados, número de afastamentos por CID-F por período e evolução trimestral
* **Relatórios Recebidos** — histórico de relatórios trimestrais enviados pelo SAPS, com download

### Telas da Progepe

* **Painel Institucional** — visão consolidada de todos os acompanhamentos ativos e encerrados, indicadores anuais e exportação de dados para gestão estratégica

---

## 4. IA generativa no projeto

O projeto utiliza IA generativa diretamente no frontend para auxiliar o perito na triagem de encaminhamentos, funcionando como um assistente de verificação de critérios antes do envio da solicitação.

**Modelo:** fine-tuning do `flan-t5-small` ou `flan-t5-base` (Google) sobre as regras do processo de acompanhamento psicossocial da UFERSA — critérios de encaminhamento (CID-F e afastamento superior a 30 dias), campos obrigatórios do formulário, e situações que indicam necessidade de encaminhamento para rede de apoio especializada.

**Formato:** o modelo fine-tunado é exportado para **ONNX int8 quantizado** (~30–80 MB), hospedado no S3, e executado no browser via **Transformers.js** (ONNX Runtime Web). Toda a inferência acontece no dispositivo do usuário — nenhuma chamada de API é feita para a validação.

**Fine-tuning:** realizado no Google Colab com a biblioteca `transformers` da Hugging Face e exportação via `optimum`.

**Como o usuário interage:** ao preencher o formulário de solicitação de acompanhamento, o assistente aparece na tela indicando se os critérios estão presentes ou ausentes (ex: "O afastamento informado tem duração inferior a 30 dias — verifique se o encaminhamento é pertinente" ou "CID-F identificado e duração acima de 30 dias: critérios de encaminhamento atendidos"). O perito revisa e só então envia ao SAPS.

**Benefício direto:** redução de encaminhamentos indevidos e de formulários incompletos, que hoje sobrecarregam a equipe do SAPS com triagens manuais e retrabalho.

---

## 5. Conta do GitHub


* **Nome do repositório:** `web-2026-1-[Vinicios65]`
* **Usuário GitHub:** [Vinicios65]
* **Link do repositório:** <https://github.com/Vinicios65/web-2026-1-Vinicios-Ramom.git>

---

## 6. Diagramas

### Diagrama de Arquitetura

```
[Usuário/Navegador]
       |
   [Route 53]
       |
  [Cognito Auth]
       |
  [API Gateway]
      / \
[Lambda  [Lambda
 CRUD]    OBJ]
   |         |
[DynamoDB] [S3 Bucket]
              |
         [Modelo ONNX
        Transformers.js]
              |
          [SES - Email]
```

### Diagrama de Classes (Entidades principais)

```
Servidor
─────────────────────────────
+ siape: string
+ cpf: string
+ nome: string
+ email: string
+ setor: string
+ campus: string

AcompanhamentoPsicossocial
─────────────────────────────
+ id: string
+ servidor: Servidor
+ perito: Perito
+ cid: string
+ duracaoAfastamento: number
+ concordanciaServidor: boolean
+ status: StatusAcompanhamento
+ dataInicio: Date
+ dataEncerramento: Date?
+ motivoEncerramento: MotivoEncerramento?
+ atendimentos: Atendimento[]

Atendimento
─────────────────────────────
+ id: string
+ data: Date
+ modalidade: Modalidade
+ profissional: ProfissionalSAPS
+ status: StatusAtendimento
+ observacoes: string

Documento
─────────────────────────────
+ tipo: TipoDocumento
+ url: string (S3)
+ dataEmissao: Date
+ acompanhamentoId: string

StatusAcompanhamento (enum)
─────────────────────────────
SOLICITADO | EM_ANDAMENTO | ENCERRADO | RECUSADO_PELO_SERVIDOR

Modalidade (enum)
─────────────────────────────
PRESENCIAL | REMOTO | VISITA_DOMICILIAR

TipoDocumento (enum)
─────────────────────────────
FORMULARIO_SOLICITACAO | PRONTUARIO | RELATORIO_TRIMESTRAL | TERMO_ENCAMINHAMENTO
```
