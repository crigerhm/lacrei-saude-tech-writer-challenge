# Fluxo Técnico: Consulta e Apresentação de Perfis de Profissionais da Saúde

> [!NOTE]
> **Escopo e Transparência:** Esta documentação descreve o fluxo técnico de consulta e exibição de perfis de profissionais da saúde na plataforma **Lacrei Saúde**. As informações sobre tecnologias baseiam-se no contexto técnico fornecido pela organização. Como não há acesso aos repositórios internos nesta etapa, **os endpoints, parâmetros e payloads apresentados são exemplos ilustrativos (mocks)** construídos segundo os padrões do Django REST Framework (DRF).

---

## 1. Visão Geral

### 1.1 Objetivo
Explicar o funcionamento da integração entre a interface web (Front-end), a API (Back-end) e a camada de dados quando uma pessoa usuária pesquisa e visualiza perfis de profissionais da saúde na Lacrei Saúde, facilitando o *onboarding* de novas pessoas desenvolvedoras e voluntárias.

### 1.2 Público-Alvo
* Pessoas desenvolvedoras (Front-end e Back-end)
* Pessoas analistas de Qualidade (QA)
* Novas pessoas voluntárias de Tecnologia e Produto

### 1.3 Componentes Envolvidos (Fatos Confirmados)

| Camada | Tecnologias / Ferramentas | Responsabilidade no Fluxo |
| :--- | :--- | :--- |
| **Front-end** | Next.js, TypeScript, Styled-Components, Marsha Design System | Renderização da página de busca, aplicação de filtros e exibição acessível dos cards de perfil. |
| **Borda e Rede** | Cloudflare Tunnel, AWS ECS (Fargate) | Roteamento seguro das requisições HTTPS e execução dos containers da aplicação. |
| **Back-end (API)** | Python, Django, Django REST Framework (DRF) | Validação dos parâmetros de busca, regras de negócio, serialização e paginação dos dados. |
| **Dados e Cache** | PostgreSQL (Amazon RDS), Amazon ElastiCache (Valkey) | Persistência dos perfis cadastrados e armazenamento temporário em cache para respostas rápidas. |
| **Observabilidade** | Sentry, AWS CloudWatch | Monitoramento de exceções, logs de aplicação e métricas de desempenho. |

> [!IMPORTANT]
> **Organização dos Repositórios de Back-end:** Conforme o contexto arquitetural da Lacrei Saúde, o Back-end é dividido em três repositórios distintos: **(1)** API e lógica de negócio, **(2)** modelos Django compartilhados e **(3)** alterações estruturais do banco de dados (*migrations*).

---

## 2. Arquitetura e Fluxo de Comunicação

O diagrama abaixo representa o caminho de uma requisição desde a ação da pessoa usuária na interface até a consulta no banco de dados e retorno da resposta:

```mermaid
sequenceDiagram
    actor Usuaria as Pessoa Usuária
    participant Front as Front-end (Next.js / TypeScript)
    participant Edge as Cloudflare Tunnel / AWS ECS
    participant API as API Back-end (Django REST Framework)
    participant Cache as Cache (ElastiCache / Valkey)
    participant DB as Banco de Dados (PostgreSQL / RDS)

    Usuaria->>Front: Acessa busca e aplica filtros (ex: especialidade, cidade)
    Front->>Edge: GET /api/v1/profissionais/?especialidade=psicologia (Mock)
    Edge->>API: Encaminha requisição HTTPS segura
    API->>Cache: Verifica se existe resposta em cache (Hipótese)
    alt Cache Hit (Dado encontrado no cache)
        Cache-->>API: Retorna lista serializada
    else Cache Miss (Dado não encontrado no cache)
        API->>DB: Consulta perfis ativos e validados
        DB-->>API: Retorna registros do PostgreSQL
        API->>Cache: Armazena resultado temporariamente (Hipótese)
    end
    API-->>Front: HTTP 200 OK (Payload JSON paginado)
    Front-->>Usuaria: Renderiza cards com Marsha Design System
```

---

## 3. Contrato da API (Exemplo Ilustrativo / Mock)

> [!WARNING]
> Os endpoints e esquemas abaixo são **exemplos ilustrativos (mocks)** elaborados para fins de documentação e devem ser validados com o time de Back-end da Lacrei Saúde.

### 3.1 Listar Profissionais da Saúde
* **Método HTTP:** `GET`
* **Rota (Mock):** `/api/v1/profissionais/`
* **Autenticação:** Pública (Hipótese — validar se exige token de sessão ou API Key)

#### Parâmetros de Consulta (*Query Parameters*)

| Parâmetro | Tipo | Obrigatório | Descrição | Exemplo |
| :--- | :--- | :--- | :--- | :--- |
| `especialidade` | `string` | Não | Filtra pela área de atuação ou especialidade clínica. | `psicologia` |
| `modalidade` | `string` | Não | Filtra pelo formato de atendimento (`presencial`, `online`, `hibrido`). | `online` |
| `uf` | `string` | Não | Sigla do estado brasileiro (2 caracteres) para atendimento presencial. | `SP` |
| `page` | `integer` | Não | Número da página para paginação de resultados (padrão: `1`). | `1` |
| `page_size` | `integer` | Não | Quantidade de itens por página (padrão: `10`). | `10` |

### 3.2 Detalhar Perfil de Profissional
* **Método HTTP:** `GET`
* **Rota (Mock):** `/api/v1/profissionais/{id}/`

| Parâmetro de Rota | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` / `integer` | Sim | Identificador único do perfil profissional na plataforma. |

### 3.3 Códigos de Status HTTP Esperados

| Código HTTP | Status | Cenário de Ocorrência |
| :--- | :--- | :--- |
| `200 OK` | Sucesso | Consulta realizada com sucesso (retorna lista vazia `[]` caso não haja resultados para o filtro). |
| `400 Bad Request` | Erro do Cliente | Parâmetro de filtro inválido ou mal formatado (ex: `page=-1` ou modalidade inexistente). |
| `404 Not Found` | Não Encontrado | O identificador `{id}` informado não existe ou pertence a um perfil inativo. |
| `429 Too Many Requests` | Limite Excedido | Excesso de requisições em curto intervalo de tempo (proteção de borda/rate limit). |
| `500 Internal Server Error` | Erro Interno | Falha inesperada no servidor da API ou indisponibilidade temporária do banco de dados. |

---

## 4. Exemplos Práticos (Requisições e Respostas)

### 4.1 Exemplo de Sucesso — Listagem com Filtros (`200 OK`)

**Requisição (Mock):**
```http
GET /api/v1/profissionais/?especialidade=psicologia&modalidade=online&page=1 HTTP/1.1
Host: https://lacreisaude.com.br
Accept: application/json
```

**Resposta (Mock):**
```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "8f14e45f-ea9b-4d1a-9c3b-123456789abc",
      "nome_exibicao": "Dra. Marina Souza",
      "pronomes": "Ela/Dela",
      "especialidade": "Psicologia",
      "registro_profissional": "CRP 06/000000",
      "modalidades": ["online"],
      "localizacao": {
        "cidade": "São Paulo",
        "uf": "SP"
      },
      "bio_resumida": "Atendimento psicológico acolhedor com foco em saúde mental da população LGBTQIAPN+.",
      "perfil_verificado": true
    }
  ]
}
```

### 4.2 Exemplo de Falha — Parâmetro Inválido (`400 Bad Request`)

**Requisição (Mock):**
```http
GET /api/v1/profissionais/?modalidade=telepatia HTTP/1.1
Host: https://lacreisaude.com.br
Accept: application/json
```

**Resposta (Mock):**
```json
{
  "error": "validation_error",
  "message": "Parâmetros de busca inválidos.",
  "details": {
    "modalidade": [
      "Valor inválido. As opções permitidas são: 'presencial', 'online' ou 'hibrido'."
    ]
  }
}
```

### 4.3 Exemplo de Falha — Perfil Não Encontrado (`404 Not Found`)

**Resposta (Mock):**
```json
{
  "detail": "Nenhum perfil profissional ativo foi encontrado para o identificador informado."
}
```

---

## 5. Segurança, Privacidade e LGPD

O tratamento de dados na saúde digital exige rigor técnico e ético, alinhado à **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)** e ao compromisso de acolhimento da Lacrei Saúde:

* **Minimização de Dados (Art. 6º, III da LGPD):** Os endpoints públicos de consulta devem expor estritamente os dados profissionais necessários para a escolha do atendimento (nome profissional/social, pronomes, especialidade, número de registro no conselho de classe e cidade/UF). Dados pessoais sensíveis ou privados (CPF, RG, endereço residencial, telefone pessoal ou e-mail privado) **não** devem trafegar nos payloads públicos.
* **Controle de Visibilidade:** Apenas perfis com cadastro validado e consentimento ativo devem ser retornados pela API, filtrando registros pendentes ou desativados diretamente na camada de consulta do Django.
* **Proteção em Trânsito e Infraestrutura:** Toda comunicação entre o cliente Next.js e os containers na AWS ECS (Fargate) deve ocorrer via HTTPS (TLS), utilizando o **Cloudflare Tunnel** para reduzir a superfície de ataque e proteger contra acessos diretos não autorizados.
* **Sanitização de Logs e Monitoramento:** Ferramentas como **Sentry** e **AWS CloudWatch** devem ser configuradas para mascarar ou omitir dados pessoais identificáveis (PII), tokens e cabeçalhos de autorização nos registros de erro.
* **Linguagem Inclusiva e Respeitosa:** O contrato de dados e a interface devem priorizar o uso de **nome social/de exibição** e **pronomes**, respeitando a identidade de gênero das pessoas profissionais e usuárias.

---

## 6. Glossário, Referências e Pontos de Validação

### 6.1 Glossário Técnico

| Termo | Definição |
| :--- | :--- |
| **Endpoint** | Endereço específico (URL/rota) disponibilizado por uma API para receber requisições e retornar dados. |
| **Payload** | Conjunto de dados (geralmente em formato JSON) transportado no corpo de uma requisição ou resposta HTTP. |
| **Mock** | Representação simulada ou ilustrativa de uma rota, dado ou comportamento utilizada quando o sistema real não está acessível. |
| **Cache Hit / Miss** | *Cache Hit* ocorre quando o dado solicitado já está na memória rápida (Valkey); *Cache Miss* ocorre quando é necessário buscar no banco de dados (PostgreSQL). |

| **Migrations** | Arquivos versionados no Django que descrevem alterações na estrutura das tabelas do banco de dados relacional. |
| **LGPD** | Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018), que regula o tratamento de dados pessoais no Brasil. |

### 6.2 Pontos Pendentes de Validação com o Time Técnico
Para evoluir esta documentação da versão inicial para a documentação oficial interna, recomenda-se validar com a equipe de engenharia:

1. **Rotas e Versionamento:** Qual é o prefixo oficial e o padrão de versionamento das URLs da API (ex.: `/api/v1/...` ou subdomínio dedicado)?
2. **Política de Autenticação:** A busca de profissionais é 100% aberta para visitantes não logados ou exige algum tipo de token/chave de cliente?
3. **Estratégia de Cache (Valkey):** Quais consultas são armazenadas no Amazon ElastiCache (Valkey) e qual é a política de invalidação quando um profissional atualiza o próprio perfil?
4. **Sincronização entre Repositórios:** Como funciona o fluxo de atualização entre o repositório de *modelos Django compartilhados*, o repositório de *migrations* e o repositório principal da *API*?
5. **Paginação e Ordenação:** Qual classe de paginação do Django REST Framework é utilizada (`PageNumberPagination` ou `CursorPagination`) e qual é o critério padrão de ordenação dos perfis?

### 6.3 Referências Consultadas
* [Documentação Oficial — Django REST Framework](https://django-rest-framework.org)
* [Documentação Oficial — Next.js](https://nextjs.org)
* [Documentação Oficial — TypeScript](https://typescriptlang.org)
* [Documentação Oficial — PostgreSQL](https://postgresql.org)
* [Documentação Oficial — Mermaid.js](https://js.org)
* [Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018)](https://planalto.gov.br)
