
# Endpoints e Casos de Uso

## Introdução

Os endpoints do ZLO Trackband Frontend (Third Party Access) foram criados para garantir que a interação do terceiro com o sistema sejam feitas de maneira segura e garantindo que não haja conflitos entre diversos usuários acessando diversas pulseiras. Esta seção detalha cada endpoint utilizado por essa parte do projeto, o fluxo de uso associado, exemplos de requisições e as respostas esperadas.

---

## Lista de Endpoints

### 1. Criptografar URL
- **Endpoint**: `POST {HOST}/api/url/encrypt`
- **Descrição**: Criptografa dados sensíveis para transmissão segura.
- **Casos de Uso**:
  - Ao descriptografar os dados da URL e separá-los para uso futuro em variáveis distintas, é armazenado no local storage os dados que são pertinentes para uso e eles então são criptografados através desse endpoint.

**Exemplo de Requisição**:
```json
{
  "data": "informacoesSensiveis"
}
```

**Resposta**:
- **200 OK**: Dados criptografados com sucesso.
- **500 Server Exception**: Estrutura de requisição incorreta.

---

### 2. Descriptografar URL
- **Endpoint**: `POST {HOST}/api/url/decrypt`
- **Descrição**: Descriptografa dados recebidos de URLs seguras.
- **Casos de Uso**:
  - Descriptografa os dados da URL para que sejam separados em variáveis locais;
  - Garante que os outros endpoints e telas utilizem os dados descriptografados na hora que forem necessários, sem a necessidade de armazenamento deles decriptados.

**Exemplo de Requisição**:
```json
{
  "encryptedData": "dadosCriptografados"
}
```

**Resposta**:
- **200 OK**: Dados descriptografados com sucesso.
- **500 Server Exception**: Estrutura de requisição incorreta.

---

### 3. Verificar CPF e Telefone de Emergência
- **Endpoint**: `POST {HOST}/api/dependent/commonuser/verifyDependentsCPFandEmergPhone/params`
- **Descrição**: Verifica a combinação de CPF e telefone de emergência de dependentes.
- **Casos de Uso**:
  - Garantir que as informações do dependente sejam válidas.

**Exemplo de Requisição**:
```json
{
  "cpf": "12345678900",
  "emergencyPhone": "5547999999999"
}
```

**Resposta**:
- **200 OK**: Informações verificadas com sucesso.
- **404 NOT FOUND**: Responsável com CPF informado não foi encontrado.

---

### 4. Buscar Dependente por ID
- **Endpoint**: `GET {HOST}/api/dependent/commonuser/findById/{id}`
- **Descrição**: Recupera informações do dependente com base no CPF.
- **Casos de Uso**:
  - Obter detalhes de um dependente específico.

**Exemplo de Resposta**:
- **200 OK**: Dados do dependente retornados.
- **404 NOT FOUND**: Dependente com o CPF informado não existe.

---

### 5. Enviar SMS
- **Endpoint**: `POST {HOST}/api/smshandler/`
- **Descrição**: Envia mensagens SMS para números registrados.
- **Casos de Uso**:
  - Enviar o código de 6 digitos para o celular do Terceiro, que requisitou mais dados do dependente.

**Exemplo de Requisição**:
```json
{
  "sendDate": "2024-11-22 10:15:30",
  "cpfDep": "55566677788",
  "phoneUser": "+5547999999999"
}

```

**Resposta**:
- **200 OK**: SMS enviado com sucesso.

---

### 6. Verificar Código de SMS
- **Endpoint**: `POST {HOST}/api/smshandler/verifySmsCode?smsCode=111111&returnDate=2024-06-02 14:05:00&cpfDep=11122233344`
- **Descrição**: Verifica o código enviado por SMS.
- **Casos de Uso**:
  - Garantir a autenticidade do código informado pelo Terceiro.

**Resposta**:
- **200 OK**: Código verificado com sucesso.
- **404 NOT FOUND**: Código informado esta incorreto.

---

### 7. Histórico de Escaneamentos
- **Endpoint**: `POST {HOST}/api/scanHistory`
- **Descrição**: Envia as informações do Terceiro para um banco que armazena os histórico de escaneamento de determinada pulseira.
- **Casos de Uso**:
  - Pega os dados referentes ao escaneamento da pulseira (data e hora, quem escaneou, localização, etc) e envia para o banco de dados

**Exemplo de Requisição**:
```json
{
    "scanName": "Nome Sobrenome",
    "scanEmail": "nomeSobrenome@example.com",
    "scanPhone": "21987654321",
    "depCpf": "11122233344",
    "scanDateTime": 1718846987.791776000,
    "latitude": -27.9068,
    "longitude": -47.1729
}
```

**Exemplo de Resposta**:
- **200 OK**: Histórico retornado com sucesso.
- **500 Server Exception**: Requisição JSON em formato inválido.

---

### 8. Buscar Responsável por Telefone
- **Endpoint**: `GET {HOST}/api/responsible/findByTelefone/{telefone}`
- **Descrição**: Recupera informações de um responsável com base no telefone atrelado à url.
- **Casos de Uso**:
  - Identificar rapidamente o responsável atrelado ao dependente.

**Exemplo de Resposta**:
- **200 OK**: Dados do responsável retornados.
- **404 NOT FOUND**: Telefone sem responsável atrelado.

---

### 9. Enviar e Registrar Notificação
- **Endpoint**: `POST {HOST}/api/notifications/sendAndStore`
- **Descrição**: Envia uma notificação e registra o evento.
- **Casos de Uso**:
  - Ao obter quem é o responsável do dependente, é disparado uma notificação aos dispositivos atrelados ao responsável.

**Exemplo de Requisição**:
```json
{
    "title":"ZLO Trackband",
    "body": "A pulseira de {nome_dependente} foi escaneada.",
    "cpfResponsavel": "09876543210",
    "cpfDependente": "55566677788"
}
```

**Resposta**:
- **200 OK**: Notificação enviada e registrada.

---

### 10. Buscar Nome do Dependente por CPF
- **Endpoint**: `GET {HOST}/api/dependent/findDependentNameByCpf/{cpf}`
- **Descrição**: Recupera o nome do dependente com base no CPF.
- **Casos de Uso**:
  - Utilizado para encaminhar o nome junto a notificação.

**Exemplo de Resposta**:
- **200 OK**: Nome do dependente retornado.
- **404 NOT FOUND**: Não existe dependente cadastrado com o CPF informado.

---
