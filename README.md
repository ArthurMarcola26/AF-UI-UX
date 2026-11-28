**Testes Caixa Cinza em API de Autenticação com Supabase e Postman**

**Aluno:** Arthur Marcolino | **RA:** 252369 | **Instituição:** FACENS
**Data de execução dos testes:** 27/11/2026

---

# Introdução

Este repositório documenta a atividade individual de **testes de caixa cinza** em uma API de autenticação. Nos testes de caixa cinza, quem testa conhece apenas parte da estrutura do sistema (endpoint, autenticação, headers, body JSON e respostas HTTP), sem acesso ao código interno.

Para a atividade, criei um ambiente de autenticação na plataforma **Supabase** e executei testes no endpoint de login por e-mail e senha usando o **Postman Desktop**. Nenhuma interface gráfica foi implementada, e toda a documentação está neste README.

**Ferramentas utilizadas:** Supabase, Postman Desktop e GitHub.

**Estrutura do repositório:**

```
/README.md
/postman/    -> collection e environment exportados do Postman
/prints/     -> evidências (prints reais feitos durante a atividade)
/planilha/   -> planilha de registro dos testes
```

**Observação de segurança:** a API key aparece mascarada (`XXXXX`) neste README e cortada nos prints. Foi usada apenas a chave pública `anon`, nunca a `service_role`, e o usuário criado é exclusivo para testes.

---

# Objetivo da Atividade

Compreender e aplicar testes de caixa cinza em APIs de autenticação, usando ferramentas de mercado para configurar, executar e validar testes funcionais. Ao longo da atividade eu:

- configurei um ambiente de autenticação no Supabase;
- criei um usuário para testes;
- estudei o funcionamento de requisições HTTP;
- usei o Postman para executar os testes;
- validei as respostas de autenticação (status HTTP, JSON e mensagens de erro);
- documentei tecnicamente todo o processo.

---

# Configuração do Supabase

## Como o projeto foi criado

1. Criei uma conta no Supabase e, dentro da organização gratuita (Free), criei um novo projeto.
2. Dei ao projeto o nome **`auth-teste-arthur-252369`**, que já identifica o aluno no ambiente. A região é East US (North Virginia, `us-east-1`).
3. Acessei **Project Settings → API Keys** para obter as credenciais usadas nos testes.

## Qual tipo de autenticação foi utilizada

Autenticação por **e-mail e senha** (provedor *Email* do Supabase Auth), que fica habilitada no projeto e é acessada pelo endpoint `/auth/v1/token?grant_type=password`.

## Como o usuário foi criado

Em **Authentication → Users → Add user → Create new user**, criei um usuário de teste informando e-mail e senha e marcando a opção **Auto Confirm User**, para que o e-mail já ficasse confirmado e o login pudesse ser testado sem etapa de confirmação.

## Credenciais obtidas

| Informação | Valor |
|---|---|
| API URL (`base_url`) | `https://rkucbjecnvybrkyixcxt.supabase.co` |
| API KEY (`api_key`) | chave pública `anon`: `eyJ...XXXXX` (mascarada) |
| Usuário de teste (`email`) | usuário criado no Supabase (valor no Environment do Postman) |
| Senha (`password`) | senha de teste (valor no Environment do Postman) |

## Objetivo da configuração

Ter um serviço real de autenticação, com endpoint, chave de API e usuário válido, para que os testes caixa cinza pudessem ser executados com requisições HTTP reais e com respostas verdadeiras do servidor.

## Evidências

**Projeto criado (nome do projeto com identificação do aluno):**

![Projeto criado](prints/01-supabase-projeto-criado.png)

**Painel do Supabase:**

![Painel do Supabase](prints/02-supabase-painel.png)

**Autenticação por e-mail habilitada:**

![Autenticação habilitada](prints/03-supabase-auth-email-habilitado.png)

**Usuário criado:**

![Usuário criado](prints/04-supabase-usuario-criado.png)

**Credenciais da API (chave parcialmente oculta):**

![Credenciais da API](prints/05-supabase-api-keys.png)

---

# Configuração do Postman

## Como o Workspace foi criado

No Postman Desktop, criei um Workspace chamado **"Teste Auth Arthur 252369"**, que reúne todos os itens da atividade e já identifica o aluno.

## Como o Environment foi configurado

Dentro do Workspace, criei um Environment chamado **Supabase**, com quatro variáveis, e o selecionei como ambiente ativo no canto superior direito do Postman.

| Variável | Descrição |
|---|---|
| `base_url` | URL da API do Supabase (endereço do projeto) |
| `api_key` | API KEY pública (`anon`) do projeto |
| `email` | E-mail do usuário criado para os testes |
| `password` | Senha do usuário de teste |

## Finalidade das variáveis

As variáveis evitam repetir dados em cada requisição. Se uma credencial mudar, basta alterá-la em um único lugar. Elas também mantêm as chaves e senhas fora dos headers e do body, que apenas referenciam `{{base_url}}`, `{{api_key}}`, `{{email}}` e `{{password}}`.

## Como o Postman foi utilizado nos testes

Criei uma collection com uma requisição `POST` para cada cenário de teste. Todas usam o mesmo endpoint e os mesmos headers e mudam somente o body JSON. Em cada uma, analisei o status HTTP, o JSON retornado e a mensagem de erro.

## Evidências

**Workspace criado:**

![Workspace criado](prints/06-postman-workspace.png)

**Environment criado e variáveis configuradas:**

![Environment e variáveis](prints/07-postman-environment-variaveis.png)

**Organização do Postman (collection com as requisições):**

![Organização do Postman](prints/08-postman-organizacao.png)

---

# Configuração das Requisições

## Endpoint utilizado

```
{{base_url}}/auth/v1/token?grant_type=password
```

Com a variável substituída: `https://rkucbjecnvybrkyixcxt.supabase.co/auth/v1/token?grant_type=password`

## Método HTTP utilizado

`POST`

## Headers utilizados

| Header | Valor |
|---|---|
| `apikey` | `XXXXX` (valor da variável `{{api_key}}`) |
| `Authorization` | `Bearer XXXXX` (`Bearer {{api_key}}`) |
| `Content-Type` | `application/json` |

## Body JSON utilizado

Na requisição, os valores vêm das variáveis do Environment:

```json
{
  "email": "{{email}}",
  "password": "{{password}}"
}
```

Exemplo ilustrativo com valores fictícios:

```json
{
  "email": "usuario@email.com",
  "password": "123456"
}
```

## Finalidade da requisição

Autenticar um usuário por e-mail e senha. Se as credenciais forem válidas, o Supabase devolve um `access_token` (JWT) que permite acessar recursos protegidos. Se forem inválidas, devolve um erro com status HTTP e mensagem que podem ser validados nos testes.

## Evidências

**Endpoint e método configurados:**

![Endpoint e método](prints/09-requisicao-endpoint-metodo.png)

**Headers:**

![Headers](prints/10-requisicao-headers.png)

**Body JSON:**

![Body JSON](prints/11-requisicao-body.png)

**Requisição criada no Postman:**

![Requisição criada](prints/12-requisicao-criada.png)

---

# Execução dos Testes

Executei os cinco cenários obrigatórios e mais um cenário extra (JSON malformado), todos com a requisição `POST` descrita acima e alterando apenas o body.

## Tabela de Cenários

| Cenário | Entrada Utilizada | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|
| Login válido | e-mail e senha corretos do usuário de teste | Status 200 + access token | 200 OK com `access_token`, `token_type: bearer` e `expires_in: 3600` | OK |
| Senha incorreta | e-mail correto e senha `senhaErrada123` | Erro de autenticação | 400, `invalid_credentials`, "Invalid login credentials" | OK |
| Usuário inexistente | e-mail `naoexiste@teste.com` e senha correta | Acesso negado | 400, `invalid_credentials`, "Invalid login credentials" | OK |
| Campos vazios | e-mail `""` e senha `""` | Erro de validação | 400, `validation_failed`, "missing email or phone" | OK |
| Credenciais inválidas | e-mail `abc` e senha `123` | Mensagem de erro | 400, `invalid_credentials`, "Invalid login credentials" | OK |
| JSON malformado (extra) | body sem a chave de fechamento `}` | Erro de requisição inválida | 400, `bad_json`, "Could not parse request body as JSON: unexpected end of JSON input" | OK |

## Cenários executados, entradas e resultados

### Cenário 1: Login válido

- **Entrada:** `{{email}}` e `{{password}}` do usuário cadastrado.
- **Resultado:** status **200 OK**. O JSON trouxe `access_token`, `token_type`, `expires_in`, `refresh_token` e os dados do usuário. A autenticação funcionou.

![Cenário 1](prints/13-cen1-login-valido.png)

### Cenário 2: Senha incorreta

- **Entrada:** e-mail correto e senha `senhaErrada123`.
- **Resultado:** status **400**, `error_code: invalid_credentials`, `msg: Invalid login credentials`. Nenhum token foi retornado.

![Cenário 2](prints/14-cen2-senha-incorreta.png)

### Cenário 3: Usuário inexistente

- **Entrada:** e-mail `naoexiste@teste.com` e a senha do usuário de teste.
- **Resultado:** status **400**, `invalid_credentials`, a mesma resposta do cenário 2. O Supabase responde da mesma forma para senha errada e para usuário inexistente, o que impede descobrir quais e-mails existem na base.

![Cenário 3](prints/15-cen3-usuario-inexistente.png)

### Cenário 4: Campos vazios

- **Entrada:** `{"email": "", "password": ""}`.
- **Resultado:** status **400**, `error_code: validation_failed`, `msg: missing email or phone`. A validação do corpo da requisição ocorreu antes da checagem de credenciais.

![Cenário 4](prints/16-cen4-campos-vazios.png)

### Cenário 5: Credenciais inválidas

- **Entrada:** `{"email": "abc", "password": "123"}`.
- **Resultado:** status **400**, `invalid_credentials`, "Invalid login credentials". O login não validou o formato do e-mail: o valor `abc` foi tratado simplesmente como credencial inválida.

![Cenário 5](prints/17-cen5-credenciais-invalidas.png)

### Cenário extra: JSON malformado

- **Entrada:** `{"email": "abc", "password": "123"` (sem o `}` final).
- **Resultado:** status **400**, `error_code: bad_json`. O servidor rejeitou o corpo ainda no parsing, antes de qualquer validação de credenciais. Esse cenário surgiu de um erro de digitação durante a execução do cenário 5, e eu o mantive como teste adicional.

![Cenário extra](prints/18-cen6-json-malformado.png)

## Erros encontrados

**Respostas de erro obtidas nos testes inválidos:** todas as respostas dos cenários 2 a 5 e do cenário extra foram erros esperados do servidor, listados na tabela acima, e comprovam que o acesso é negado quando a entrada é inválida.

**Erros encontrados durante a configuração, já corrigidos:**

- `401 Unauthorized` com "No API key found in request": a requisição foi enviada sem o header `apikey`. Depois de configurar os headers corretamente, o erro desapareceu.
- `400 invalid_credentials` no primeiro envio do login: ainda não havia usuário válido cadastrado. Depois de criar o usuário no Supabase com os mesmos dados do Environment, o login retornou 200.
- Environment com nomes e valores nas colunas trocadas: corrigi para `Variable` = nome e `Value` = valor.

---

# Registro dos Testes

## Como os testes foram registrados

Cada teste foi registrado em uma planilha com os campos: **ID do teste, Cenário, Entrada, Resultado esperado, Resultado obtido, Status e Observações**. O Status é "Sucesso" quando o sistema se comportou como esperado no cenário (inclusive quando o esperado era negar o acesso). Também incluí um resumo com a contagem de testes, sucessos e falhas.

Arquivo: [`planilha/Planilha_Testes_CaixaCinza_ArthurMarcolino_252369.xlsx`](planilha/Planilha_Testes_CaixaCinza_ArthurMarcolino_252369.xlsx)

## Importância da documentação dos testes

Registrar os testes permite repeti-los, comparar resultados em momentos diferentes, provar o que foi executado e localizar rapidamente quando e onde algo mudou. Sem registro, não há como confirmar que um comportamento foi realmente testado nem como identificar regressões depois.

## Falhas identificadas

Nenhum teste falhou em relação ao resultado esperado. Os pontos de atenção observados foram:

- O servidor retorna **400** em vez de **401/403** para credenciais inválidas, o que difere do padrão mais comum para acesso negado.
- O login **não valida o formato do e-mail** (`abc` foi aceito como entrada e tratado como credencial inválida).
- A mensagem de erro é **genérica e idêntica** para senha errada e usuário inexistente. Isso é bom para a segurança, mas dificulta o diagnóstico de quem testa.

## Evidências

**Planilha preenchida:**

![Planilha preenchida](prints/19-planilha-preenchida.png)

**Exemplos dos registros realizados:**

| ID | Cenário | Entrada | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|---|---|
| CT-01 | Login válido | credenciais corretas | Status 200 + access token | 200 OK com `access_token` | Sucesso |
| CT-02 | Senha incorreta | senha `senhaErrada123` | Erro de autenticação | 400 `invalid_credentials` | Sucesso |
| CT-04 | Campos vazios | `""` e `""` | Erro de validação | 400 `validation_failed` | Sucesso |

---

# Resultados Obtidos

| ID | Cenário | Status HTTP | `error_code` | Mensagem |
|---|---|---|---|---|
| CT-01 | Login válido | 200 | n/a | token retornado |
| CT-02 | Senha incorreta | 400 | `invalid_credentials` | Invalid login credentials |
| CT-03 | Usuário inexistente | 400 | `invalid_credentials` | Invalid login credentials |
| CT-04 | Campos vazios | 400 | `validation_failed` | missing email or phone |
| CT-05 | Credenciais inválidas | 400 | `invalid_credentials` | Invalid login credentials |
| CT-06 | JSON malformado (extra) | 400 | `bad_json` | Could not parse request body as JSON: unexpected end of JSON input |

**Total:** 6 testes executados, 6 com resultado conforme o esperado e nenhuma falha.

Trecho da resposta do login válido (valores sensíveis omitidos):

```json
{
  "access_token": "eyJhbGciOiJFUzI1NiIs... (truncado)",
  "token_type": "bearer",
  "expires_in": 3600,
  "refresh_token": "(omitido)",
  "user": {
    "role": "authenticated",
    "email": "(e-mail do usuário de teste)"
  }
}
```

Análise: o login válido devolveu um JWT com validade de 3600 segundos (1 hora). Todas as entradas inválidas foram rejeitadas com status 400 e sem token. O erro de validação (campos vazios) e o erro de parsing (JSON malformado) aparecem com códigos próprios (`validation_failed` e `bad_json`), diferentes do erro de credenciais.

---

# Conclusão

**Os testes foram executados corretamente?** Sim. Executei os cinco cenários obrigatórios e um cenário extra, todos com requisições reais no Postman e com prints produzidos por mim durante a atividade. Os resultados estão registrados na planilha e neste README.

**A autenticação funcionou?** Sim. Com credenciais válidas, o Supabase retornou status 200 e um `access_token`. Com credenciais inválidas, vazias ou mal formatadas, o acesso foi negado e nenhum token foi emitido.

**Dificuldades encontradas:** configurar corretamente o header `apikey` (o primeiro envio retornou 401), preencher o Environment com nomes e valores nas colunas certas, e garantir que o usuário de teste existisse antes do login (o primeiro envio retornou `invalid_credentials`). Também precisei corrigir um erro de digitação no body JSON, que acabou originando um cenário extra.

**Falhas identificadas:** nenhuma falha em relação ao esperado. Como pontos de atenção, o status 400 no lugar de 401/403 para credenciais inválidas, a ausência de validação do formato do e-mail no login e a mensagem idêntica para senha errada e usuário inexistente (decisão de segurança que dificulta o diagnóstico).

**Melhorias que poderiam ser implementadas:**

- adicionar scripts de teste na aba *Tests* do Postman para validar status e campos automaticamente;
- executar a collection de forma automatizada (por exemplo, com Newman em um pipeline);
- testar expiração e renovação do token com `refresh_token`;
- testar endpoints protegidos usando o `access_token` obtido;
- testar limite de tentativas (proteção contra força bruta) e política de senha;
- validar o formato do e-mail antes de enviar a requisição.

**Importância dos testes caixa cinza em APIs:** como o testador conhece o endpoint, os headers, o body e as respostas, mas não o código interno, ele consegue validar o comportamento real da API do ponto de vista de quem a consome. Isso permite encontrar problemas de autenticação, validação e mensagens de erro de forma rápida e reproduzível, sem depender de acesso ao código-fonte. Os testes também ajudam a verificar se as respostas de erro não expõem informações sensíveis, como a existência de um usuário.
