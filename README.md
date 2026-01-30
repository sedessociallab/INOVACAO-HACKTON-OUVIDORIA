# 🛡️ Guardrails API - Proteção de Dados Sensíveis para Ouvidoria DF

> **1º Hackathon em Controle Social: Desafio Participa DF**  
> Categoria: Acesso à Informação  
> Solução para identificação automática de dados pessoais em manifestações cidadãs

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Demonstração](#-demonstração)
- [Arquitetura da Solução](#-arquitetura-da-solução)
- [Dados Protegidos](#-dados-protegidos)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Execução](#-execução)
- [Formato de Entrada e Saída](#-formato-de-entrada-e-saída)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Integração com Participa DF](#-integração-com-participa-df)
- [Uso de Inteligência Artificial](#-uso-de-inteligência-artificial)
- [Equipe](#-equipe)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

O **Guardrails API** é uma solução desenvolvida para o **1º Hackathon em Controle Social do GDF: Desafio Participa DF**, na categoria **Acesso à Informação**.

### Problema
Cidadãos do Distrito Federal, ao realizar solicitações de acesso à informação ou manifestações na ouvidoria, frequentemente incluem dados pessoais sensíveis (CPF, telefone, endereço) de forma involuntária, expondo-se a riscos de vazamento de dados.

### Solução
Uma **API RESTful** baseada em JavaScript que intercepta e analisa manifestações antes do envio, identificando e bloqueando automaticamente dados sensíveis através de validação por **expressões regulares de alta performance**, garantindo conformidade com a **LGPD** (Lei Geral de Proteção de Dados).

### Público-Alvo
- Cidadãos do Distrito Federal
- Portal Participa DF
- Sistemas de ouvidoria e acesso à informação do GDF

---

## 🌐 Demonstração

🔗 **Acesse a demo online:** [https://ouvidoria.artificialinteligencia.shop/](https://ouvidoria.artificialinteligencia.shop/)

🎬 **Vídeo demonstrativo:** [https://vimeo.com/1160263710?share=copy&fl=sv&fe=ci](#)

---

## 🏗️ Arquitetura da Solução

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Frontend      │────▶│   Guardrails     │────▶│   Participa DF  │
│   (Cidadão)     │     │   API (N8N)      │     │   (Backend)     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Pipeline de         │
                    │  Validação           │
                    │                      │
                    │  ├─ Telefone         │
                    │  ├─ E-mail           │
                    │  ├─ CPF              │
                    │  ├─ CNPJ             │
                    │  ├─ Endereço         │
                    │  └─ Data Nascimento  │
                    └──────────────────────┘
```

### Fluxo de Processamento

1. **Recebimento**: Webhook recebe a requisição POST com a manifestação
2. **Validação Sequencial**: Dados passam por 6 validadores em pipeline
3. **Decisão**: Se dados sensíveis forem detectados, a requisição é bloqueada
4. **Resposta**: Retorna sucesso ou alerta de dados sensíveis

---

## 🔒 Dados Protegidos

| Tipo de Dado | Padrão Detectado | Exemplos |
|--------------|------------------|----------|
| **Telefone** | Fixos e celulares brasileiros | (61) 99999-9999, +55 61 3333-4444 |
| **E-mail** | Padrão RFC e disfarçados | usuario@email.com, usuario[at]email.com |
| **CPF** | Com ou sem formatação | 123.456.789-00, 12345678900 |
| **CNPJ** | Com ou sem formatação | 12.345.678/0001-00 |
| **Endereço** | Logradouros, CEP, siglas DF | SQS 308, Águas Claras, 70000-000 |
| **Data de Nascimento** | Múltiplos formatos | 01/01/1990, 1 de janeiro de 1990 |

---

## 📦 Pré-requisitos

### Opção 1: Execução via N8N (Recomendado)

- **N8N** versão 1.0+ ([Instalação](https://docs.n8n.io/hosting/installation/))
- **Node.js** 18+ (incluído no N8N)
- **Docker** (opcional, para deploy containerizado)

### Opção 2: Execução Standalone

- **Node.js** 18.0+
- **npm** 9.0+ ou **yarn** 1.22+

### Verificar versões instaladas:

```bash
node --version    # Esperado: v18.0.0 ou superior
npm --version     # Esperado: 9.0.0 ou superior
n8n --version     # Esperado: 1.0.0 ou superior (se usando N8N)
```

---

## ⚙️ Instalação

### Método 1: Importação no N8N (Recomendado)

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/guardrails-hackathon.git
cd guardrails-hackathon

# 2. Inicie o N8N (se não estiver rodando)
n8n start

# 3. Acesse a interface web do N8N
# Geralmente em: http://localhost:5678

# 4. Importe o workflow:
#    - Vá em "Workflows" > "Import from File"
#    - Selecione o arquivo: GUARDRAILS_HACKTON.json
```

### Método 2: Docker Compose

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/guardrails-hackathon.git
cd guardrails-hackathon

# 2. Suba os containers
docker-compose up -d

# 3. Verifique se está rodando
docker-compose ps
```

**docker-compose.yml** (incluído no repositório):

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=admin
      - WEBHOOK_URL=https://seu-dominio.com/
    volumes:
      - n8n_data:/home/node/.n8n
      - ./workflows:/home/node/workflows

volumes:
  n8n_data:
```

### Método 3: Deploy em Produção (EasyPanel/VPS)

```bash
# Usando EasyPanel (como na demo)
# 1. Crie um novo serviço N8N no painel
# 2. Configure as variáveis de ambiente
# 3. Importe o workflow via interface
```

---

## 🚀 Execução

### Iniciar o serviço

```bash
# Via N8N CLI
n8n start

# Via Docker
docker-compose up -d

# Via PM2 (produção)
pm2 start n8n --name "guardrails-api"
```

### Testar a API

```bash
# Teste com cURL - Manifestação VÁLIDA (sem dados sensíveis)
curl -X POST "https://seu-webhook-url/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af" \
  -H "Content-Type: application/json" \
  -d '{"pergunta": "Gostaria de saber o horário de funcionamento do Hospital de Base."}'

# Teste com cURL - Manifestação BLOQUEADA (com CPF)
curl -X POST "https://seu-webhook-url/webhook/605dad7d-6ac4-4a24-a3cd-7669987cf5af" \
  -H "Content-Type: application/json" \
  -d '{"pergunta": "Meu CPF é 123.456.789-00 e preciso de informações."}'
```

---

## 📥 Formato de Entrada e Saída

### Entrada (Request)

```json
{
  "pergunta": "Texto da manifestação do cidadão",
  "timestamp": "2026-01-28T14:06:10.364Z"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `pergunta` | string | Sim | Texto da manifestação ou solicitação |
| `timestamp` | string | Não | Data/hora do envio (ISO 8601) |

### Saída (Response)

**Sucesso (sem dados sensíveis):**
```json
{
  "status": 200,
  "message": "solicitação enviada com sucesso !"
}
```

**Bloqueado (dados sensíveis detectados):**
```json
{
  "status": 200,
  "message": "contem dados sensíveis !"
}
```

---


### Descrição dos Arquivos Principais

| Arquivo | Função |
| `GUARDRAILS_HACKTON.json` | Workflow completo do N8N com todos os validadores |

---

## 🔗 Integração com Participa DF

A solução foi projetada para integrar-se diretamente à arquitetura do **Participa DF** através de:

### Webhook RESTful

```
POST https://seu-dominio/webhook/{id}
Content-Type: application/json
```

### Fluxo de Integração

1. **Frontend Participa DF** envia manifestação para Guardrails API
2. **Guardrails API** processa e valida os dados
3. **Se aprovado**: Encaminha para backend do Participa DF
4. **Se bloqueado**: Retorna mensagem ao cidadão solicitando remoção de dados sensíveis

### Exemplo de Integração (JavaScript)

```javascript
async function enviarManifestacao(texto) {
  const response = await fetch('https://guardrails-api.seu-dominio.com/webhook/...', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      pergunta: texto,
      timestamp: new Date().toISOString()
    })
  });
  
  const result = await response.text();
  
  if (result.includes('dados sensíveis')) {
    alert('Por favor, remova dados pessoais da sua manifestação.');
    return false;
  }
  
  return true; // Prosseguir com envio ao Participa DF
}
```

---

## 🤖 Uso de Inteligência Artificial

Em conformidade com o **item 13.9 do edital**, declaramos o uso das seguintes tecnologias de IA no desenvolvimento:

### Ferramentas Utilizadas

| Ferramenta | Uso | Versão/Modelo |
|------------|-----|---------------|
| **Claude (Anthropic)** | Assistência na criação de regex otimizadas e documentação | Claude 3.5 Sonnet |
| **GitHub Copilot** | Sugestões de código e autocompletion | - |

### Bibliotecas e Frameworks

| Tecnologia | Versão | Função |
|------------|--------|--------|
| **N8N** | 1.0+ | Plataforma de automação e orquestração |
| **Node.js** | 18+ | Runtime JavaScript |
| **JavaScript ES6+** | - | Linguagem de programação |

### Expressões Regulares (Regex)

Todas as expressões regulares foram desenvolvidas e otimizadas para:
- Alta performance (processamento em milissegundos)
- Baixo consumo de recursos
- Cobertura de variações brasileiras (formatação, regionalismos)

---

## 👥 Equipe

| Nome | Função | Contato |
|------|--------|---------|
| [Rodrigo Freitas] | Project Manager       | 
| [Everton Calefi ] | Arquiteto de Solução  | 
| [Richard Dnatas]  | Desenvolvedor Backend | 

---

## 📜 Licença

Este projeto está licenciado sob a **MIT License** - veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 🔗 Links Úteis

- **Demo Online:** [https://ouvidoria.artificialinteligencia.shop/](https://ouvidoria.artificialinteligencia.shop/)
- **Participa DF:** [https://www.participa.df.gov.br/](https://www.participa.df.gov.br/)
- **Edital do Hackathon:** [DODF - Edital nº 10/2025](https://www.dodf.df.gov.br/)
- **N8N Documentação:** [https://docs.n8n.io/](https://docs.n8n.io/)

---

<div align="center">

**Desenvolvido para o 1º Hackathon em Controle Social do GDF** 🏛️

*Desafio Participa DF - Conectando Governo e Cidadão*

</div>
