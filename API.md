# 📡 Documentação da API - Guardrails

## Endpoint Principal

```
POST /webhook/{webhook-id}
```

### URL de Produção
```
https://evon8n-n8n-webhook.rwezkp.easypanel.host/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af
```

---

## Requisição

### Headers

| Header | Valor | Obrigatório |
|--------|-------|-------------|
| `Content-Type` | `application/json` | Sim |
| `Accept` | `application/json` | Não |

### Body

```json
{
  "pergunta": "string",
  "timestamp": "string (ISO 8601)"
}
```

#### Parâmetros

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `pergunta` | string | Sim | Texto da manifestação ou solicitação do cidadão |
| `timestamp` | string | Não | Data e hora do envio no formato ISO 8601 |

---

## Respostas

### ✅ Sucesso (Dados Limpos)

**HTTP 200 OK**

```
solicitação enviada com sucesso !
```

O texto não contém dados sensíveis e pode ser processado pelo sistema.

### ⚠️ Bloqueado (Dados Sensíveis Detectados)

**HTTP 200 OK**

```
contem dados sensíveis !
```

O texto contém um ou mais tipos de dados sensíveis e foi bloqueado.

---

## Exemplos de Uso

### cURL

```bash
# Requisição válida (sem dados sensíveis)
curl -X POST \
  'https://evon8n-n8n-webhook.rwezkp.easypanel.host/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af' \
  -H 'Content-Type: application/json' \
  -d '{
    "pergunta": "Qual o horário de funcionamento do Hospital de Base?",
    "timestamp": "2026-01-28T14:00:00.000Z"
  }'

# Requisição bloqueada (contém CPF)
curl -X POST \
  'https://evon8n-n8n-webhook.rwezkp.easypanel.host/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af' \
  -H 'Content-Type: application/json' \
  -d '{
    "pergunta": "Meu CPF é 123.456.789-00 e preciso de informações.",
    "timestamp": "2026-01-28T14:00:00.000Z"
  }'
```

### JavaScript (Fetch)

```javascript
async function enviarManifestacao(texto) {
  const response = await fetch(
    'https://evon8n-n8n-webhook.rwezkp.easypanel.host/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        pergunta: texto,
        timestamp: new Date().toISOString()
      })
    }
  );
  
  const resultado = await response.text();
  
  if (resultado.includes('dados sensíveis')) {
    throw new Error('Manifestação contém dados sensíveis');
  }
  
  return { success: true, message: resultado };
}

// Uso
try {
  await enviarManifestacao('Qual o prazo para resposta de pedidos LAI?');
  console.log('Enviado com sucesso!');
} catch (error) {
  console.error('Erro:', error.message);
}
```

### Python (Requests)

```python
import requests
from datetime import datetime

def enviar_manifestacao(texto):
    url = 'https://evon8n-n8n-webhook.rwezkp.easypanel.host/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af'
    
    payload = {
        'pergunta': texto,
        'timestamp': datetime.utcnow().isoformat() + 'Z'
    }
    
    response = requests.post(url, json=payload)
    resultado = response.text
    
    if 'dados sensíveis' in resultado:
        raise ValueError('Manifestação contém dados sensíveis')
    
    return {'success': True, 'message': resultado}

# Uso
try:
    resultado = enviar_manifestacao('Gostaria de informações sobre o IPTU 2026.')
    print(resultado)
except ValueError as e:
    print(f'Erro: {e}')
```

### PHP

```php
<?php
function enviarManifestacao($texto) {
    $url = 'https://evon8n-n8n-webhook.rwezkp.easypanel.host/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af';
    
    $data = [
        'pergunta' => $texto,
        'timestamp' => date('c')
    ];
    
    $options = [
        'http' => [
            'header'  => "Content-Type: application/json\r\n",
            'method'  => 'POST',
            'content' => json_encode($data)
        ]
    ];
    
    $context = stream_context_create($options);
    $resultado = file_get_contents($url, false, $context);
    
    if (strpos($resultado, 'dados sensíveis') !== false) {
        throw new Exception('Manifestação contém dados sensíveis');
    }
    
    return $resultado;
}

// Uso
try {
    $resultado = enviarManifestacao('Como faço para solicitar certidão negativa?');
    echo $resultado;
} catch (Exception $e) {
    echo 'Erro: ' . $e->getMessage();
}
?>
```

---

## Dados Detectados

A API detecta e bloqueia os seguintes tipos de dados sensíveis:

| Tipo | Exemplos |
|------|----------|
| **Telefone** | (61) 99999-9999, +55 61 3333-4444, 61999998888 |
| **E-mail** | usuario@email.com, usuario[at]gmail.com |
| **CPF** | 123.456.789-00, 12345678900 |
| **CNPJ** | 12.345.678/0001-00, 12345678000100 |
| **Endereço** | SQS 308, CEP 70000-000, Águas Claras, Lt 10 |
| **Data de Nascimento** | 01/01/1990, 1 de janeiro de 1990 |

---

## Códigos de Status

| Código | Descrição |
|--------|-----------|
| 200 | Requisição processada (verificar mensagem de retorno) |
| 400 | Requisição malformada |
| 500 | Erro interno do servidor |

---

## Rate Limiting

Atualmente não há limite de requisições por IP. Recomendamos implementar rate limiting no frontend para evitar abusos.

---

## Suporte

Para dúvidas ou problemas, entre em contato através do repositório GitHub.
