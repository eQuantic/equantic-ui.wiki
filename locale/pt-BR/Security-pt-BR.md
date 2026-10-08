# Segurança & Server Actions

> 🌐 Esta página em: **[English](Security)** · Português

O eQuantic.UI facilita a comunicação entre cliente e servidor através das **Server Actions**,
garantindo que essa ponte seja segura por padrão.

## ⚡ Server Actions

Uma Server Action é um método C# definido num componente que pode ser invocado diretamente do
browser. O compilador gera automaticamente a ponte de chamada (Fetch API) e o middleware do
servidor resolve a execução.

### Exemplo:

```csharp
[ServerAction]
[Authorize(Roles = "Admin")]
public async Task<bool> DeleteUser(Guid userId) {
    // Lógica executada apenas no servidor
}
```

## 🛡️ Camadas de proteção

### 1. Autorização (RBAC)

O eQuantic.UI suporta os atributos `[Authorize]` e `[AllowAnonymous]`.

- O `ServerActionsMiddleware` verifica se o usuário atual tem as permissões necessárias antes de
  invocar o método.
- Se a autorização falhar, o servidor devolve `403 Forbidden` ou `401 Unauthorized`, bloqueando a
  execução da lógica de negócio.

### 2. Validação de payload

Para prevenir ataques de injeção e consumo excessivo de recursos:

- **Limite de tamanho**: o middleware impõe limites estritos ao tamanho do corpo da requisição.
- **Whitelist de tipos**: a desserialização de argumentos é restrita a tipos conhecidos e seguros,
  prevenindo ataques de desserialização insegura.

### 3. Registro de ações

Apenas métodos explicitamente marcados com `[ServerAction]` podem ser invocados. Não é possível
chamar qualquer método público arbitrário via API, o que mantém a superfície de ataque controlada.

### 4. De onde veio a requisição

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

Uma Server Action recusa a requisição que a página de outro site envia, antes de ler qualquer parte dela. O navegador diz de onde veio a requisição, e o endpoint responde `403 Forbidden` quando:

- o `Origin` não é o host da própria app nem uma origem que a app permite, incluindo o `Origin: null` opaco;
- não há `Origin`, e o `Sec-Fetch-Site` diz `cross-site` ou `same-site`.

Uma requisição sem nenhum dos dois cabeçalhos não vem de um navegador, e é executada. O host da própria app é o `Host` da requisição: atrás de um proxy que o reescreve, o `app.UseForwardedHeaders()` o restaura a partir dos proxies em que a app confia, e um `X-Forwarded-Host` cru nunca é lido. Comparam-se só o host e a porta, não o esquema, então uma app atrás de um proxy que termina o TLS não precisa de configuração.

Uma página servida de outro domínio que não o das suas ações lista essa origem, no `appsettings.json`:

```json
{
  "EQuantic": {
    "ServerActions": {
      "AllowedOrigins": [ "https://admin.example.com" ]
    }
  }
}
```

ou no `Program.cs`:

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

Cada origem é `scheme://host[:port]`, sem caminho nem query. Uma que não seja impede a app de iniciar, nomeando o valor.

## 📡 Protocolo de comunicação

A comunicação é feita via HTTP POST no endpoint reservado `/api/_equantic/actions`.

- **Payload**: contém o ID único da ação e a lista de argumentos serializados.
- **Resposta**: devolve o objeto de resultado ou um erro estruturado.
