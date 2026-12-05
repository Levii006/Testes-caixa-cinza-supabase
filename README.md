# Testes Caixa Cinza — API de Autenticação Supabase

Levi Vitorio RA: 252190

## 1. Introdução

Este projeto apresenta a execução de testes de caixa cinza em uma API REST de autenticação utilizando o Supabase e o Postman.

A atividade foi desenvolvida com o objetivo de verificar o comportamento da autenticação por e-mail e senha, analisando as respostas da API em diferentes situações de acesso.

## 2. Objetivo da Atividade

Realizar testes na API de autenticação do Supabase, utilizando requisições HTTP para validar o processo de login.

Foram definidos cinco cenários de teste:

- Login com credenciais válidas.
- Login com senha incorreta.
- Login com usuário inexistente.
- Login com campos vazios.
- Login com credenciais inválidas.

Os testes permitem analisar as respostas da API, os códigos HTTP e o tratamento de diferentes entradas.

## 3. Configuração do Supabase

Foi criado um projeto na plataforma Supabase para utilizar o serviço de autenticação.

**Informações do projeto:**

- Plataforma: Supabase.
- Região: US East (N. Virginia).
- Serviço: Supabase Authentication.
- Método de autenticação: E-mail e senha.
- Project URL: `https://mefdttptpsmmwzhixyiv.supabase.co`

Foi configurado um usuário para realizar os testes de autenticação.

Por segurança, as credenciais e chaves de acesso não são disponibilizadas neste repositório.

## 4. Configuração do Postman

Foi utilizado o Postman Desktop para configurar e executar as requisições HTTP.

Foram criados:

- Collection: `Auth Tests`
- Environment: `Supabase Auth`

Variáveis utilizadas:

| Variável | Descrição |
|---|---|
| `base_url` | Endereço da API Supabase |
| `api_key` | Chave pública da API |
| `email` | E-mail do usuário de teste |
| `password` | Senha do usuário de teste |

As variáveis permitem reutilizar as configurações nos diferentes cenários de teste.

## 5. Configuração das Requisições

A requisição utilizada para realizar a autenticação possui as seguintes configurações:

**Método HTTP:** POST

**Endpoint:**

```http
{{base_url}}/auth/v1/token?grant_type=password
```

**Headers:**

| Chave | Valor |
|---|---|
| `apikey` | `{{api_key}}` |
| `Content-Type` | `application/json` |

**Body — JSON:**

```json
{
  "email": "{{email}}",
  "password": "{{password}}"
}
```

A API recebe as credenciais e realiza a validação do usuário por meio do serviço de autenticação do Supabase.

## 6. Execução dos Testes

Foram executados cinco cenários:

### TC001 — Login válido

**Objetivo:** verificar se um usuário cadastrado consegue realizar login com credenciais corretas.

**Entrada:** e-mail e senha válidos.

**Resultado esperado:** autenticação realizada com sucesso, HTTP 200, com retorno dos dados da sessão.

### TC002 — Senha incorreta

**Objetivo:** verificar se a API rejeita uma senha incorreta.

**Entrada:** e-mail existente e senha incorreta.

**Resultado esperado:** autenticação recusada.

### TC003 — Usuário inexistente

**Objetivo:** verificar o comportamento da API ao receber um e-mail sem cadastro.

**Entrada:** e-mail inexistente e uma senha qualquer.

**Resultado esperado:** autenticação recusada.

### TC004 — Campos vazios

**Objetivo:** verificar o tratamento de campos não preenchidos.

**Entrada:** e-mail e senha vazios.

**Resultado esperado:** requisição rejeitada.

### TC005 — Credenciais inválidas

**Objetivo:** verificar se a API rejeita uma combinação de credenciais inválidas.

**Entrada:** e-mail e senha que não correspondem a um usuário autenticável.

**Resultado esperado:** autenticação recusada.

## 7. Registro dos Testes

Os resultados foram organizados em uma planilha contendo:

- Identificação do caso de teste.
- Cenário executado.
- Dados de entrada.
- Resultado esperado.
- Resultado obtido.
- Status.
- Observações.

A planilha está armazenada na pasta `planilha/`.

As evidências das execuções estão na pasta `prints/`.

A Collection e o Environment exportados estão na pasta `postman/`, com os dados sensíveis removidos.

## 8. Resultados Obtidos

O cenário TC001 apresentou resposta HTTP 200, confirmando que o login com as credenciais válidas foi realizado com sucesso.

Os demais cenários foram executados para verificar a rejeição de credenciais incorretas, usuários inexistentes e campos vazios.

| Caso de teste | Resultado obtido | Status |
|---|---|---|
| TC001 — Login válido | HTTP 200 | Sucesso |
| TC002 — Senha incorreta | Preencher com resultado real | Preencher |
| TC003 — Usuário inexistente | Preencher com resultado real | Preencher |
| TC004 — Campos vazios | Preencher com resultado real | Preencher |

Os resultados completos devem ser consultados na planilha e nas evidências disponibilizadas neste repositório.

## 9. Conclusão

A atividade proporcionou experiência prática com testes de caixa cinza em uma API REST de autenticação, utilizando o Supabase e o Postman.

A execução dos cenários permitiu observar o comportamento da API diante de diferentes entradas, analisar códigos de status HTTP e interpretar respostas em formato JSON.

Também foram praticados conceitos de métodos HTTP, endpoints, headers, variáveis de ambiente e documentação de testes.

Dessa forma, foi possível compreender a importância da validação de entradas, da segurança na autenticação e do registro de evidências durante o processo de testes.

## 10. Estrutura do Repositório

```text
testes-caixa-cinza-supabase/
│
├── README.md
├── .gitignore
│
├── postman/
│   ├── Auth Tests.postman_collection.json
│   └── Supabase Auth.postman_environment.json
│
├── prints/
    └── Evidências dos testes
```

## Tecnologias e Ferramentas

- Supabase
- Postman Desktop
- API REST
- HTTP
- JSON
- Git
- GitHub