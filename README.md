<div align="center">

# **Free Fire Login API**

> **API simples e direta para verificar contas guest: envie as contas, acompanhe o progresso e baixe os resultados. Tudo é feito apenas pelo `id` do pedido.**

![API Online](https://img.shields.io/badge/API-Online-22c55e?style=for-the-badge)
![Base URL](https://img.shields.io/badge/Base%20URL-scan.raizoku.com-2563eb?style=for-the-badge)
![JSON](https://img.shields.io/badge/Format-JSON-f59e0b?style=for-the-badge)
![No Token](https://img.shields.io/badge/Auth-No%20Token-9333ea?style=for-the-badge)

**Base URL**

```text
https://scan.raizoku.com
```

</div>

---

## **Visão geral**

> **Você cria um pedido com as contas, recebe um `id`, acompanha o progresso a cada 3 segundos e baixa os arquivos de resultado. Até 10 contas por pedido roda sem proxy; a partir de 11, o proxy é obrigatório.**

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/GetGuest?uid=&password=` | Verifica **uma** conta |
| `POST` | `/CheckGuest` | Cria um pedido com várias contas |
| `GET` | `/CheckGuest?id=` | Status e progresso do pedido |
| `GET` | `/GetInfo?id=` | Contas com sucesso, com JWT e dados da conta |
| `GET` | `/GetResult?id=&type=` | Baixa um arquivo `.txt` de resultado |

```mermaid
flowchart LR
    A[POST /CheckGuest] --> B[Recebe o id]
    B --> C[GET /GetInfo a cada 3s]
    C --> D{status = DONE?}
    D -- Não --> C
    D -- Sim --> E[GET /GetResult]
```

> [!IMPORTANT]
> O `id` do pedido tem o formato **`MAC-XXXXXXXXXX`** (10 letras/números depois do `MAC-`) e é a única chave de acesso ao pedido. **Não compartilhe o `id`**, porque quem tiver ele consegue ver o status e baixar os resultados, incluindo JWT e token.

---

## **Início rápido**

### **1. Crie o pedido**

```bash
curl -X POST "https://scan.raizoku.com/CheckGuest" \
  -H "Content-Type: text/plain" \
  --data-binary $'123456789:SENHA1\n987654321:SENHA2'
```

**Resposta:**

```json
{
  "success": true,
  "id": "MAC-8rWhhrjjNi",
  "status": "STARTING",
  "resultado": {
    "TotalAccounts": 2,
    "KnownFormats": 2,
    "UnknownFormats": 0
  },
  "options": {
    "UsedFile": false,
    "Sources": 1,
    "ProxyRequired": false,
    "ProxySent": false
  }
}
```

### **2. Acompanhe a cada 3 segundos**

```bash
curl "https://scan.raizoku.com/GetInfo?id=MAC-8rWhhrjjNi"
```

### **3. Baixe o resultado**

```bash
curl -OJ "https://scan.raizoku.com/GetResult?id=MAC-8rWhhrjjNi&type=valid"
```

> [!TIP]
> O arquivo baixado já vem com o nome certo, por exemplo: **`8rWhhrjjNi-valid.txt`** - sem o `MAC-` no nome do arquivo.

---

## **Endpoints**

### **1. Verificar uma conta**

> **Verifica uma única conta guest e devolve nome, nível, região, diamantes e ranks.**

```http
GET /GetGuest?uid=123456789&password=SENHA
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` | `string` | Sim | UID da credencial guest |
| `password` | `string` | Sim | Senha da credencial guest |

**Resposta de sucesso:**

```json
{
  "success": true,
  "result": {
    "accountInfo": {
      "accountId": "987654321",
      "accountName": "Teste",
      "region": "BR",
      "level": 30,
      "exp": 0
    },
    "rankInfo": {
      "rankBR": 0,
      "rankBRName": "0",
      "rankCS": 0,
      "rankCSName": "0"
    },
    "walletInfo": {
      "coins": 0,
      "gems": 350,
      "gopGems": 0,
      "totalTopup": 0,
      "lastTopupTime": 0
    },
    "guestBasicInfo": {
      "platform": "4"
    }
  }
}
```

> [!NOTE]
> Esta rota **não** devolve JWT, access token nem open ID. Esses dados ficam nos resultados do pedido em lote (`/GetInfo` e `/GetResult`).

---

### **2. Criar um pedido**

> **Envia várias contas de uma vez e devolve o `id` do pedido. Formato das contas: uma por linha, `UID:SENHA`.**

```http
POST /CheckGuest
```

**Opção A - texto puro no corpo:**

```bash
curl -X POST "https://scan.raizoku.com/CheckGuest" \
  -H "Content-Type: text/plain" \
  --data-binary @contas.txt
```

**Opção B - arquivo `.txt`:**

```bash
curl -X POST "https://scan.raizoku.com/CheckGuest" \
  -F "files=@contas.txt"
```

**Opção C - campo de formulário:**

```bash
curl -X POST "https://scan.raizoku.com/CheckGuest" \
  --data-urlencode "accounts=123456789:SENHA1
987654321:SENHA2"
```

| Regra | Valor |
|---|---|
| Máximo de contas por pedido | **100.000** |
| Sem proxy | **Até 10 contas por pedido** |
| Proxy obrigatório | **A partir de 11 contas** |
| Formato do proxy | `user:pass@host:port` no campo `proxy` |

> [!WARNING]
> **Até 10 contas roda sem proxy. A partir de 11 contas, o proxy é obrigatório** e sem ele a resposta é `PROXY_REQUIRED`. Envie no campo `proxy` do formulário:

```bash
curl -X POST "https://scan.raizoku.com/CheckGuest" \
  -F "files=@contas.txt" \
  -F "proxy=user:pass@host:port"
```

---


| Limite | Valor |
|---|---|
| Contas por pedido | **100.000** no máximo |
| Sem proxy | Até **10 contas** por pedido |
| Com proxy | De **11** até 100.000 contas |
| Pedidos ativos por IP | **20** ao mesmo tempo |
| Pedidos ativos no servidor | **50** ao mesmo tempo |
| Mesmo UID | **300** envios a cada 10 minutos, somando `/GetGuest` e pedidos em lote |
| Consulta de status | **3.000** requisições por minuto por IP |
| Retenção do pedido | **10 minutos** depois de terminar; depois o `id` expira e os resultados somem |

> [!IMPORTANT]
> Baixe os resultados assim que o pedido terminar: **10 minutos depois do `DONE` o pedido é apagado** e o `id` passa a retornar `JOB_NOTFOUND`.

---

### **3. Status do pedido**

> **Mostra o andamento do pedido: progresso, contadores e quantas contas caíram em cada filtro.**

```http
GET /CheckGuest?id=MAC-8rWhhrjjNi
```

**Resposta:**

```json
{
  "success": true,
  "id": "MAC-8rWhhrjjNi",
  "status": "PROCESSING",
  "progress": {
    "done": 889,
    "total": 1000,
    "queued": 111,
    "percent": 88.9,
    "percentFormatted": "88.90",
    "banned": 2,
    "authErrors": 1,
    "invalid": 1,
    "networkErrors": 0
  },
  "resultado": {
    "Valid": 1,
    "AuthFailed": 1,
    "Banned": 2,
    "BannedPermanent": 1,
    "BannedTemporary": 1,
    "BannedOrInvalid": 1,
    "InvalidUID": 0,
    "NetworkError": 0,
    "Retries": 0
  },
  "filterCounts": {
    "Valid": 1,
    "DiamondsAbove210": 1,
    "AccountAbove15": 1,
    "AccountAbove20": 1,
    "LevelBelow10": 0,
    "AuthFailed": 1,
    "Banned": 2,
    "BannedPermanent": 1,
    "BannedTemporary": 1,
    "Jwt": 1,
    "Token": 1
  },
  "resultTypes": [
    "valid", "dia", "lvl15", "lvl20", "lvl10", "auth",
    "banned", "banperm", "bantemp", "jwt", "token"
  ],
  "proxyInfo": null,
  "error": null
}
```

**Status possíveis:**

| Status | Significado |
|---|---|
| `STARTING` | Pedido criado, começando |
| `TESTING_PROXY` | Testando o proxy enviado |
| `PROCESSING` | Verificando as contas |
| `DONE` | Terminou |
| `ERROR` | Pedido parou com erro (veja o campo `error`) |

**Campos do `progress`:**

| Campo | Descrição |
|---|---|
| `done` | Contas já verificadas |
| `total` | Total de contas do pedido |
| `queued` | Contas ainda na fila |
| `percent` | Percentual concluído, com 2 casas |
| `percentFormatted` | O mesmo percentual já formatado, ex: `"88.90"` |
| `banned` | Banidas no total (temporário + permanente) |
| `authErrors` | Erros de autenticação |
| `invalid` | Contas inválidas |
| `networkErrors` | Erros de rede |

> [!TIP]
> O percentual **nunca mostra 100 antes de terminar**: faltando 1 conta de 100 mil, ele mostra `99.99`. Só vira `100.00` quando o pedido realmente acaba.

---

### **4. Contas com sucesso**

> **Devolve só as contas que tiveram sucesso, já com JWT, access token, open ID, nome, nível e região. Atualiza a cada 3 segundos enquanto o pedido roda.**

```http
GET /GetInfo?id=MAC-8rWhhrjjNi
```

**Resposta:**

```json
{
  "success": true,
  "id": "MAC-8rWhhrjjNi",
  "status": "PROCESSING",
  "progress": {
    "done": 889,
    "total": 1000,
    "queued": 111,
    "percent": 88.9,
    "percentFormatted": "88.90",
    "banned": 2,
    "authErrors": 1,
    "invalid": 1,
    "networkErrors": 0
  },
  "totalResults": 1,
  "results": [
    {
      "accountId": "987654321",
      "credentialUid": "123456789",
      "accountName": "Teste",
      "level": 30,
      "region": "BR",
      "jwt": "eyJ...",
      "accessToken": "ACCESS123",
      "openId": "OPEN456"
    }
  ]
}
```

| Campo | Descrição |
|---|---|
| `accountId` | **ID da conta no jogo** |
| `credentialUid` | UID da credencial que foi enviada |
| `accountName` | Nome da conta |
| `level` | Nível da conta |
| `region` | Região da conta |
| `jwt` | Token JWT da conta |
| `accessToken` | Access token da conta |
| `openId` | Open ID da conta |

> [!NOTE]
> Conta banida, com erro de auth ou inválida **não entra** no `results`. Elas aparecem só somadas no `progress` (`banned`, `authErrors`, `invalid`).

---

### **5. Baixar um resultado**

> **Baixa um arquivo `.txt` com as contas daquele tipo. O nome do arquivo é o `id` sem o `MAC-`, mais o tipo: `8rWhhrjjNi-jwt.txt`.**

```http
GET /GetResult?id=MAC-8rWhhrjjNi&type=jwt
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | `string` | Sim | ID do pedido |
| `type` | `string` | Sim | Tipo do resultado (tabela abaixo) |
| `format` | `string` | Não | Use `format=json` para receber JSON em vez de download |

**Tipos disponíveis:**

| `type` | O que vem | Formato de cada linha |
|---|---|---|
| `valid` | Contas válidas | `UID:SENHA` |
| `dia` | Válidas com mais de 210 diamantes | `UID:SENHA:TOTAL` |
| `lvl15` | Válidas acima do nível 15 | `UID:SENHA` |
| `lvl20` | Válidas acima do nível 20 | `UID:SENHA` |
| `lvl10` | Válidas abaixo do nível 10 | `UID:SENHA` |
| `auth` | Erro de autenticação | `UID:SENHA` |
| `banned` | Todas as banidas | `UID:SENHA:PERMANENTE` ou `UID:SENHA:TEMPORARIO:SEGUNDOS` |
| `banperm` | Ban permanente | `UID:SENHA:PERMANENTE` |
| `bantemp` | Ban temporário | `UID:SENHA:TEMPORARIO:SEGUNDOS` |
| `jwt` | Válidas com JWT | `UID:SENHA:JWT` |
| `token` | Válidas com access token e open ID | `UID:SENHA:ACCESSTOKEN:OPENID` |

> [!TIP]
> No tipo `dia`, o `TOTAL` é o **total de diamantes** da conta. E alguns tipos aceitam apelidos em português, como `dimas`, `banidas`, `banpermanente` e `bantemporario` - o arquivo baixado sempre sai com o nome padrão.

**Mesma rota em JSON, sem baixar arquivo:**

```http
GET /GetResult?id=MAC-8rWhhrjjNi&type=jwt&format=json
```

```json
{
  "success": true,
  "id": "MAC-8rWhhrjjNi",
  "type": "jwt",
  "list": [
    {
      "Credentials": "123456789:SENHA1:eyJ...",
      "accountName": "Teste",
      "jwt": "eyJ..."
    }
  ]
}
```

---

## **Erros**

> **Todo erro segue o mesmo padrão: `success: false`, o código em `error`, a explicação em `message` e a dica em `solution`.**

```json
{
  "success": false,
  "error": "JOB_NOTFOUND",
  "message": "Batch not found.",
  "solution": "Check the id and try again."
}
```

| Código | Quando acontece |
|---|---|
| `MISSING_PARAMETERS` | Faltou um parâmetro obrigatório |
| `JOB_NOTFOUND` | Pedido não encontrado (confira o `id`) |
| `ITEM_NOTFOUND` | Tipo de resultado não existe |
| `NO_ACCOUNTS` | Nenhuma conta foi enviada |
| `TOO_MANY_ACCOUNTS` | Passou de 100.000 contas |
| `PROXY_REQUIRED` | 11 ou mais contas sem proxy (até 10 roda sem) |
| `MISSING_PROXY` | Campo `proxy` vazio |
| `INVALID_PROXY` | Proxy inválido ou inacessível |
| `AUTH_FAILED` | Conta não autenticou (credencial inválida) |
| `BANNED_TEMPORARY` | Conta com ban temporário |
| `BANNED_PERMANENT` | Conta com ban permanente |
| `NETWORK_ERROR` | Não conseguiu alcançar o servidor do jogo |
| `TOO_MANY_ACTIVE_JOBS` | Já tem 20 pedidos ativos neste IP, espere um terminar |
| `SERVER_BUSY` | Servidor com 50 pedidos ativos, tente em instantes |
| `ACCOUNTS_IN_CHECK` | Contas já estão sendo verificadas em outro pedido ativo |
| `RATE_LIMITED` / `TOO_MANY_REQUESTS` | Limite de requisições atingido, espere o tempo indicado |
| `MAJORLOGIN_ERROR` | O jogo recusou o login da conta |
| `METHOD_INVALID` | Método HTTP errado na rota |

<details>
<summary><strong>Exemplo de resposta de conta banida</strong></summary>

```json
{
  "success": false,
  "error": "BANNED_TEMPORARY",
  "message": "The account is temporarily banned.",
  "solution": "Wait for the ban to expire and try again.",
  "ban": {
    "type": "temporario",
    "permanent": false,
    "reason": "blacklist",
    "banReason": "IN_GAME_AUTO",
    "banReasonCode": 1,
    "expireDuration": 86400,
    "banTime": 1797102423,
    "remainingSeconds": 82800,
    "expiresAt": 1797188823,
    "source": "blacklist"
  }
}
```

</details>

---

## **Regras da verificação**

> **Resumindo: resultado final é final, e ban só é ban de verdade.**

- **Erro de auth não tenta de novo** - a conta já entra no resultado `auth`.
- **Conta banida não tenta de novo** - entra em `banned`, `banperm` ou `bantemp`.
- **Erro de rede tenta de novo** - até 3 chances, porque pode ser instabilidade.
- **Ban só é confirmado depois do login** - conta inválida falha antes, no auth, e nunca entra na lista de banidas.
- **JWT e token só de conta válida** - quem não teve sucesso não polui esses arquivos.

---

## **Exemplo completo em JavaScript**

<details>
<summary><strong>Criar pedido, acompanhar e baixar</strong></summary>

```js
const BASE = "https://scan.raizoku.com";

// 1. Cria o pedido
const created = await fetch(`${BASE}/CheckGuest`, {
  method: "POST",
  headers: { "Content-Type": "text/plain" },
  body: "123456789:SENHA1\n987654321:SENHA2",
}).then((r) => r.json());

const id = created.id;
console.log("Pedido:", id);

// 2. Acompanha a cada 3 segundos
while (true) {
  const info = await fetch(`${BASE}/GetInfo?id=${id}`).then((r) => r.json());
  console.log(
    `${info.progress.percentFormatted}%`,
    `válidas: ${info.totalResults}`,
    `banidas: ${info.progress.banned}`,
    `auth: ${info.progress.authErrors}`
  );
  if (info.status === "DONE" || info.status === "ERROR") break;
  await new Promise((resolve) => setTimeout(resolve, 3000));
}

// 3. Baixa o arquivo de válidas
window.location.href = `${BASE}/GetResult?id=${id}&type=valid`;
```

</details>

---

<div align="center">

> **scan.raizoku.com - envie, acompanhe e baixe, só pelo `id`.**

</div>
