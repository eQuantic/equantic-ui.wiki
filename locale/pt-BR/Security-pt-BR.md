# Segurança & Server Actions

> 🌐 Esta página em: [English](Security) · **Português** · [Español](Security-es) · [Français](Security-fr) · [Deutsch](Security-de)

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
    return await _users.Delete(userId);
}
```

### Quanto tempo o browser espera

O browser espera 30 segundos por uma action e depois abandona a chamada: o `await` da página lança
"Server action timed out", embora o servidor siga em frente e termine o trabalho, a menos que a action receba um
`CancellationToken`, que o servidor então cancela ([Interromper uma action](WhereCodeRuns-pt-BR#interromper-uma-action)). Uma action lenta mas
com limite diz a sua própria espera, em segundos (*desde 0.2.0-preview.73*):

```csharp
[ServerAction(TimeoutSeconds = 120)]
public async Task<Report> BuildReport(int year) {
    // Um relatório que leva um ou dois minutos
    return await _reports.Build(year);
}
```

O build lê o valor como uma constante (`2 * 60` e uma `const` incluídas) e a chamada o entrega ao
browser. 0, ou nenhum valor, mantém os 30 segundos, e um valor abaixo de 0 ou acima de 600 falha o build
com [`EQ2017`](Diagnostics-pt-BR). O servidor do SDK não limita nenhuma action, mas os limites de
tempo do próprio app (`UseRequestTimeouts`) e um proxy reverso à frente dele podem encerrar o pedido antes (muitos
encerram aos 60 ou 100 segundos). Um trabalho sem limite deve
voltar de imediato e mandar o seu resultado depois, por um [`ServerTopic<T>`](ServerEvents-pt-BR).

## 🔒 Uma página que exige autorização

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="WithPageAuthorization" src="src/eQuantic.UI.Server" -->

```csharp
[Page("/backoffice/queue")]
[Authorize(Policy = "Backoffice")]
public sealed class VerificationQueuePage : StatefulComponent, IServerPrefetch { … }
```

Os mesmos `[Authorize]` e `[AllowAnonymous]` que uma Server Action recebe protegem uma página. A rota
dela os leva como metadados do endpoint, como o `RequireAuthorization` faria, então a autorização do
ASP.NET Core decide com os esquemas e as políticas que o app configurou (`AddAuthentication`,
`AddAuthorization`):

- um carregamento completo anônimo é desafiado pelo esquema padrão, o redirecionamento do OpenID
  Connect para entrar, por exemplo;
- um visitante autenticado sem a política recebe 403;
- uma navegação cliente para a página recebe um 401 ou um 403 no lugar da página, e o roteador então
  carrega a rota por inteiro, para que o desafio ou o 403 aconteça como em qualquer visita;
- um pedido recusado nunca chega à página: o `IServerPrefetch` dela não roda, e nenhum dos seus
  campos é escrito no HTML.

`[Authorize]` sem política pede só um visitante autenticado. Sob uma `FallbackPolicy` do app inteiro,
uma página marcada com `[AllowAnonymous]` (a página de entrada) continua servindo, e o runtime e os
módulos de página de que ela precisa também. Um `[Authorize]` na classe protege a página, além das
Server Actions dela.

As páginas de 404 e de 500 que um app registra respondem à mesma pergunta antes de serem desenhadas
no lugar de uma rota, como as rotas delas respondem: uma página que não declara requisito fica sob a
`FallbackPolicy`, o pedido é o recurso da política, e uma página que o visitante não pode ver não é
desenhada, nem o `IServerPrefetch` dela roda.

## 🛡️ Camadas de proteção

### 1. Autorização (RBAC)

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxRequestBodySize { get; set; }" src="src/eQuantic.UI.Server" -->

Uma Server Action é autorizada pela mesma regra de uma página: o `[Authorize]` e o `[AllowAnonymous]` do SDK e os do ASP.NET Core, combinados numa política só e decididos pela autorização do próprio app, com os esquemas e as políticas que ele configurou.

- Uma ação lê os atributos do seu componente e depois os do seu método, e o mais próximo vence: um `[AllowAnonymous]` no método a abre, exija o componente o que exigir, e um `[Authorize]` no método a fecha, carregue o componente o `[AllowAnonymous]` que carregar. Dois `[Authorize]` num método são ambos exigidos.
- Os `AuthenticationSchemes` da política são autenticados: a ação de uma página que exige o esquema `Staff` não roda para um usuário que o esquema padrão autenticou.
- Uma ação que não declara requisito fica sob a `FallbackPolicy` do app, como um endpoint: um app que define uma protege toda ação que não abrir com `[AllowAnonymous]`.
- A política é avaliada com a requisição como recurso, como a de uma página.
- Quem chama sem se autenticar recebe `401 Unauthorized`, quem não atende à política `403 Forbidden`, e a ação não roda. A resposta diz só "Access denied.": os papéis e as políticas que faltaram ficam no log do servidor.

A página em que um componente é desenhado não é algo que uma requisição possa provar, então uma ação não é autorizada por ela: um componente que serve uma página protegida carrega ele mesmo o `[Authorize]` da página, ou a `FallbackPolicy` do app o cobre. O `AddUI` registra os serviços de autorização do ASP.NET Core de que isso precisa, e não muda nada do que o app registrou.

### 2. Validação de payload

Para prevenir ataques de injeção e consumo excessivo de recursos:

- **Só JSON**: um corpo de outro content type é recusado com `415`, antes de qualquer leitura.
- **Limite de tamanho**: todo corpo é lido através de um teto, 1 MB salvo se o app disser outro, e um que passe dele é recusado com `413`, mesmo quando um middleware anterior já começou a ler a requisição:

```json
{
  "Eq": {
    "ServerActions": {
      "MaxRequestBodySize": 4194304
    }
  }
}
```

- **Whitelist de tipos**: a desserialização de argumentos é restrita a tipos conhecidos e seguros, prevenindo ataques de desserialização insegura. Argumentos malformados são culpa de quem chama: respondem `400` e deixam um aviso no log, não um erro.
- **DataAnnotations**: os atributos dos argumentos são validados antes de a action rodar, e uma violação responde `400` com os caminhos e as mensagens dos campos, sem rodar. A forma está em [Server Integration](ServerIntegration-pt-BR). Não há como desligar: uma action que precisa aceitar um modelo inválido recebe um tipo sem os atributos.
- **Arquivos**: um `UploadedFile` é vinculado ao registro do upload no servidor só quando é um parâmetro da própria ação. Um dentro de outro valor (um DTO, uma lista) é recusado, porque seria o que quem chama escreveu: receba o arquivo como um parâmetro próprio.
- **O resultado** é escrito como o tipo que a ação declara: uma entidade devolvida onde se declarou um resumo manda os campos do resumo.

### 3. Registro de ações

Apenas métodos explicitamente marcados com `[ServerAction]` podem ser invocados. Não é possível
chamar qualquer método público arbitrário via API, o que mantém a superfície de ataque controlada.

O id de uma ação é o nome completo do seu componente mais o nome da ação (`MyApp.Pages.Orders/Export`), escrito pelo compilador e registrado pelo servidor a partir da mesma declaração, então dois componentes de mesmo nome nunca dividem um id. Dois métodos sob um mesmo id (duas sobrecargas, ou dois `Name` iguais) param o app na partida, nomeando os dois. O id de quem chama chega ao log numa linha só, e um id desconhecido responde "Action not found." sem ser repetido.

### 4. De onde veio a requisição

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

Uma Server Action recusa a requisição que a página de outro site envia, antes de ler qualquer parte dela. O navegador diz de onde veio a requisição, e o endpoint responde `403 Forbidden` quando:

- o `Origin` não é o host da própria app nem uma origem que a app permite, incluindo o `Origin: null` opaco;
- não há `Origin`, e o `Sec-Fetch-Site` diz `cross-site` ou `same-site`.

Uma requisição sem nenhum dos dois cabeçalhos não vem de um navegador, e é executada. O host da própria app é o `Host` da requisição: atrás de um proxy que o reescreve, o `app.UseForwardedHeaders()` o restaura a partir dos proxies em que a app confia, e um `X-Forwarded-Host` cru nunca é lido. Comparam-se o host e a porta, não o esquema, e um `Host` sem porta vale pela porta padrão da origem, então uma app atrás de um proxy que termina o TLS não precisa de configuração.

Uma página servida de outro domínio que não o das suas ações lista essa origem, no `appsettings.json`:

```json
{
  "Eq": {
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

### 5. O documento da página

O documento que o servidor envia para uma página leva o que os cookies do visitante escolheram (tema, densidade, cultura) e, quando a página é renderizada no servidor, o estado da própria página. Três regras valem para ele, e a app não escreve nada para nenhuma delas:

- **Cada valor é escrito uma vez.** O markup renderizado no servidor, o estado e a configuração do cliente preenchem o template do documento numa passada só, então o texto que um visitante digitou é escrito como chegou, mesmo quando parece um dos placeholders do template.
- **Ele nunca é guardado.** Toda resposta da rota de uma página, o documento e o estado que uma navegação pede, é enviada com `Cache-Control: no-store`, então nenhum cache do navegador, proxy ou CDN guarda a página de um visitante para o próximo.
- **Ele sai comprimido só quando nada nele é do visitante** (*desde 0.3.0-preview.2*). Uma resposta comprimida que contém um segredo ao lado de um texto que outro site escolheu entrega o segredo pelo seu tamanho (BREACH). O documento de uma página e o JSON de uma action são comprimidos só para uma requisição que não leva nada do que um navegador anexa por conta própria (um cookie que o SDK não conhece, um header `Authorization`, um certificado de cliente, um usuário autenticado), que é uma requisição que qualquer um poderia enviar e ler a resposta. [ConfigureCompression](ServerIntegration-pt-BR#configurecompression) tem os cookies que o SDK conhece e como um app declara os seus.

### 6. O que a página pode executar

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="UseContentSecurityPolicy" src="src/eQuantic.UI.Server" -->

Uma Content-Security-Policy diz ao navegador quais scripts, estilos e conexões uma página pode usar, então um script que alguém infiltrou na página não executa. Uma linha no `Program.cs` liga uma política estrita:

```csharp
builder.Services.AddUI(options => options.UseContentSecurityPolicy());
```

A app não escreve política, nonce nem host de script. O SDK os deriva:

- **Um nonce por requisição.** Todo script e todo estilo que o shell escreve o leva, assim como todo estilo que o runtime cria, e `'strict-dynamic'` admite o que esses scripts carregam. Um atributo `style` é admitido por conta própria, já que não pode executar script. Um app sem a política não recebe nonce nenhum, já que nada o leria.
- **O que as integrações precisam.** `UseGtm` declara os hosts do Google por si.
- **O que um ciclo de desenvolvimento precisa.** Sob `dotnet watch`, cujo próprio script nenhum nonce admite, a política reporta e não recusa nada, e o log de inicialização a nomeia.
- **O que o navegador recusaria de qualquer forma.** Um handler inline escrito pela válvula de escape (`OnClientClick`, `OnLoad` ou uma chave `on…` de `CustomAttributes`) falha o build com [EQ2115](Diagnostics-pt-BR), na app e em todo projeto que ela referencia.

A app declara só o que o próprio código precisa, como outra origem que o código chama ou um site que pode enquadrar suas páginas, e o que varia por ambiente, como o modo só de relatório numa app em produção primeiro: [UseContentSecurityPolicy](ServerIntegration-pt-BR#usecontentsecuritypolicy) tem os dois.

A suíte de ponta a ponta do repositório (`tests/e2e/tests/content-security.spec.ts`) carrega toda página do sample do dashboard sob a política aplicada no Chromium, por endereço e por navegação, e falha na primeira violação, nomeando a diretiva e o que ela recusou.

## 📡 Protocolo de comunicação

A comunicação é feita via HTTP POST no endpoint reservado `/api/_equantic/actions`.

- **Payload**: contém o ID único da ação e a lista de argumentos serializados.
- **Resposta**: devolve o objeto de resultado ou um erro estruturado.
