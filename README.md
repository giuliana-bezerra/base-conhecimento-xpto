# Base de conhecimento XPTO

Base de conhecimento corporativa utilizada por um agente de IA interno para suporte a funcionários, onboarding e orientação sobre processos internos.

## Objetivo

Este repositório centraliza documentos utilizados pelo assistente corporativo da empresa, permitindo que funcionários encontrem rapidamente informações relacionadas a:

- políticas internas;
- onboarding técnico;
- acessos e permissões;
- RH;
- processos operacionais;
- procedimentos internos;
- suporte corporativo.

O conteúdo deste repositório é utilizado por pipelines de RAG (Retrieval-Augmented Generation) para fornecer respostas contextualizadas através de agentes de IA.

---

# Estrutura do Projeto

```text
knowledge-base/
├── rh/
│   ├── politica-ferias.md
│   ├── politica-reembolso.md
│   └── sistema-ponto.md
│
├── tech/
│   ├── onboarding.md
│   ├── acesso-git.md
│   └── configuracao-vpn.md
│
├── processos/
│   ├── abertura-chamados.md
│   └── acessos-sistemas.md
│
└── README.md
```

---

# Como o Agente Utiliza os Documentos

Os documentos são processados por um pipeline de IA contendo:

1. Ingestão de documentos;
2. Chunking e enriquecimento;
3. Geração de embeddings;
4. Armazenamento vetorial;
5. Busca semântica contextual;
6. Geração de respostas pelo agente.

---

# Casos de Uso

## RH

- férias;
- reembolsos;
- benefícios;
- licenças;
- políticas internas.

## Onboarding

- checklist inicial;
- acessos corporativos;
- configuração de ambiente;
- ferramentas obrigatórias.

## Engenharia

- acesso Git;
- VPN;
- abertura de chamados;
- ambientes de desenvolvimento;
- procedimentos técnicos.

---

# Exemplo de Perguntas

- Como solicito acesso ao Git?
- Qual o prazo para reembolso?
- Como configurar VPN?
- Como funciona a política de férias?
- Onde abro chamados internos?
- O que preciso configurar no onboarding?

---

# Governança

Para garantir qualidade das respostas do agente:

- documentos devem estar atualizados;
- evitar informações duplicadas;
- utilizar linguagem objetiva;
- manter estrutura padronizada;
- revisar procedimentos periodicamente.

---

# Segurança

Esta base de conhecimento deve conter apenas:

- informações institucionais;
- processos internos;
- documentação autorizada.

Não armazenar:

- senhas;
- credenciais;
- dados pessoais sensíveis;
- informações confidenciais.

---

# Tecnologias Relacionadas

- IA Generativa
- RAG (Retrieval-Augmented Generation)
- Embeddings Vetoriais
- Busca Semântica
- Agentes de IA
- Umbler Talk

---

# Fluxo Simplificado

```text
Funcionário
    ↓
Chat Corporativo
    ↓
Agente de IA
    ↓
Busca na Base de Conhecimento
    ↓
Resposta Contextualizada
```

---

# Objetivo do Projeto

Reduzir dúvidas repetitivas e acelerar o acesso à informação dentro da empresa, melhorando a experiência dos funcionários e reduzindo carga operacional sobre RH, Tech Leads e times internos.
