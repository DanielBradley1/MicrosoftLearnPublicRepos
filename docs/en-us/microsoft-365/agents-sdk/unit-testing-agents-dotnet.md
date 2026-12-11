<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/agents-sdk/unit-testing-agents-dotnet -->
<!-- Sitemap-Last-Modified: 2026-05-14 -->

# Unit test your agents in .NET

Unit tests let you verify your agent's behavior turn by turn without deploying to a channel or connecting to Azure AI Bot Service. This guide covers conversation assertions, dependency mocking, simulated downstream HTTP services, and optional AI-backed semantic validation.

## Prerequisites

Add the `Microsoft.Agents.Builder.Testing` NuGet package to your test project. It includes `AgentTestHost`, `TestAdapter`, and `TestFlow` for conversation tests, plus `HttpSimulation` for downstream HTTP services.

```xml
<PackageReference Include="Microsoft.Agents.Builder.Testing" Version="*" />
```

Tests in this guide use [xUnit](https://xunit.net/) and [Moq](https://github.com/moq/moq), but the testing library has no dependency on a specific test framework.

## Core concepts

### TestAdapter

`TestAdapter` is the in-process stand-in for a real channel adapter. Instead of sending activities over a network, it queues agent replies in an `ActiveQueue` that your assertions read from. It also contains a `MockUserTokenClient` for simulating OAuth flows.

### TestFlow

`TestFlow` is a fluent API for modeling a conversation as a sequence of send/assert operations. Processing can begin while you construct the chain. Call and await `StartTestAsync()` to observe completion and failures.

```csharp
await new TestFlow(adapter, myBotCallback)
    .Send("hello")
    .AssertReply("Hello back!")
    .StartTestAsync();
```

### AgentTestHost

`AgentTestHost` wraps an `IHost` configured the same way as your production `Program.cs`. It preregisters `TestAdapter` as `IChannelAdapter` and exposes `CreateTestFlow()` to start test conversations.

```csharp
await using var host = AgentTestHost.Create(builder =>
{
    builder.Services.AddSingleton<IStorage, MemoryStorage>();
    builder.Services.AddTransient<IAgent, MyAgent>();
});

await host.CreateTestFlow()
    .Send("hello")
    .AssertReply("Hello back!")
    .StartTestAsync();
```

> **Important:** Don't call `AddAgent<T>()` inside `AgentTestHost.Create()`. That method registers `CloudAdapter`, which conflicts with the preregistered `TestAdapter`. Register `IAgent` directly by using `AddTransient<IAgent, T>()` or a factory delegate.

## Your first test

Given an agent that echoes user messages:

```csharp
public class EchoAgent : AgentApplication
{
    public EchoAgent(AgentApplicationOptions options) : base(options)
    {
        OnActivity(ActivityTypes.Message, OnMessageAsync, rank: RouteRank.Last);
    }

    private async Task OnMessageAsync(ITurnContext tc, ITurnState ts, CancellationToken ct)
    {
        await tc.SendActivityAsync($"You said: {tc.Activity.Text}", cancellationToken: ct);
    }
}
```

The test:

```csharp
[Fact]
public async Task Echo_ReturnsUserText()
{
    await using var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        builder.Services.AddTransient<IAgent>(sp =>
            new EchoAgent(new AgentApplicationOptions(sp.GetRequiredService<IStorage>())));
    });

    await host.CreateTestFlow()
        .Send("hello")
        .AssertReply("You said: hello")
        .StartTestAsync();
}
```

### What each step does

| Step | Description |
| --- | --- |
| `AgentTestHost.Create(...)` | Builds and starts an in-process host with `TestAdapter` prewired |
| `CreateTestFlow()` | Resolves `IAgent` from DI and wraps it in a `TestFlow` |
| `.Send("hello")` | Creates a `Message` activity and routes it through the agent |
| `.AssertReply("You said: hello")` | Dequeues the next reply and asserts its text \(trimmed, exact match\) |
| `.StartTestAsync()` | Returns the task to await the configured flow's completion |

## Assertion variants

`TestFlow` provides several assertion methods depending on how precise your check needs to be.

### Exact text match

```csharp
.AssertReply("You said: hello")
```

### Substring match

```csharp
.AssertReplyContains("hello")
```

### One of several acceptable replies

```csharp
.AssertReplyOneOf(new[] { "Hi!", "Hello!", "Hey!" })
```

### Custom validation with a delegate

```csharp
.AssertReply(activity =>
{
    Assert.Equal(ActivityTypes.Message, activity.Type);
    Assert.Contains("hello", activity.Text);
})
```

### Async validation delegate

```csharp
.AssertReplySatisfies(async activity =>
{
    var data = await LoadExpectedDataAsync();
    Assert.Equal(data.Expected, activity.Text);
})
```

### Verify no further replies

After asserting all expected replies, guard against unexpected extras:

```csharp
.AssertReply("done")
.AssertNoMoreReplies()
```

`AssertNoMoreReplies()` waits 1 second and fails if any activity arrives. Use the description parameter to name the assertion in failure output:

```csharp
.AssertNoMoreReplies("only one reply expected per turn")
```

## Combine send and assert with Test\(\)

For single-turn pairs, `.Test()` combines `.Send()` and `.AssertReply()`:

```csharp
await host.CreateTestFlow()
    .Test("ping", "pong")
    .Test("foo",  "You said: foo")
    .StartTestAsync();
```

## Multi-turn conversations

Chain multiple send/assert pairs to test full conversation flows:

```csharp
await host.CreateTestFlow()
    .Send("start")
    .AssertReply("What is your name?")
    .Send("Alice")
    .AssertReply("Hello, Alice!")
    .Send("what can you do?")
    .AssertReply(activity => Assert.NotEmpty(activity.Text))
    .StartTestAsync();
```

## Test multiple replies per turn

An agent can send several activities in response to one user message. Each `.AssertReply()` call dequeues one activity from the queue:

```csharp
await host.CreateTestFlow()
    .Send("tell me three things")
    .AssertReply("First thing.")
    .AssertReply("Second thing.")
    .AssertReply("Third thing.")
    .AssertNoMoreReplies()
    .StartTestAsync();
```

## Test conversation updates

Channels use `ConversationUpdate` activities to notify agents that members join or leave. Use `SendConversationUpdate()` to simulate the join event that triggers a welcome message.

### Test with the default user

If you don't pass any arguments, the adapter adds its default user \(`user1`\) to `MembersAdded`:

```csharp
await host.CreateTestFlow()
    .SendConversationUpdate()
    .AssertReply("Hello and Welcome!")
    .StartTestAsync();
```

### Test with specific members

```csharp
await host.CreateTestFlow()
    .SendConversationUpdate(new[]
    {
        new ChannelAccount { Id = "alice", Name = "Alice" },
        new ChannelAccount { Id = "bob",   Name = "Bob"   }
    })
    .AssertReply("Hello and Welcome!")
    .StartTestAsync();
```

### Full welcome and message flow

```csharp
await host.CreateTestFlow()
    .SendConversationUpdate()
    .AssertReply("Hello and Welcome!")
    .Send("hello")
    .AssertReply("You said: hello")
    .AssertNoMoreReplies()
    .StartTestAsync();
```

## Inspect the full activity

When you need to check properties beyond `Text`, like `Speak`, `InputHint`, `SuggestedActions`, or attachments, use a delegate assertion:

```csharp
.AssertReply(activity =>
{
    Assert.Equal("Sure, one moment…", activity.Text);
    Assert.Equal("Sure, one moment…", activity.Speak);
    Assert.Equal(InputHints.IgnoringInput, activity.InputHint);
})
```

For Adaptive Card attachments, `TestAdapter` round-trips serialization, so `Attachment.Content` arrives as a `JsonElement`. Use `.ToString()` to extract its string value:

```csharp
.AssertReply(activity =>
{
    var card = activity.Attachments
        .First(a => a.ContentType == ContentTypes.AdaptiveCard);

    // Correct: Content is JsonElement after TestAdapter serialization
    string json = card.Content.ToString()!;
    Assert.Contains("Seattle", json);
})
```

## Typing indicators

If your agent sends a Typing activity before the real reply, assert it explicitly:

```csharp
.Send("hello")
.AssertTypingIndicator()
.AssertReply("Here is your answer…")
```

## Assert activity type

```csharp
.AssertReply(activity =>
{
    Assert.Equal(ActivityTypes.Message, activity.Type);
})
```

## Data-driven tests

Rather than writing a separate test for each input variant, use xUnit `Theory` tests with `[InlineData]` to parameterize:

```csharp
[Theory]
[InlineData("hi",    "You said: hi")]
[InlineData("hello", "You said: hello")]
[InlineData("bye",   "You said: bye")]
public async Task Echo_VariousInputs(string input, string expected)
{
    await using var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        builder.Services.AddTransient<IAgent>(sp =>
            new EchoAgent(new AgentApplicationOptions(sp.GetRequiredService<IStorage>())));
    });

    await host.CreateTestFlow()
        .Test(input, expected)
        .StartTestAsync();
}
```

For complex test cases, including multiple turns, and different conversation states, use `[MemberData]`:

```csharp
public static IEnumerable<object[]> ConversationFlows()
{
    yield return new object[]
    {
        new string[] { "start", "Alice", "done" },
        new string[] { "What is your name?", "Hello, Alice!", "Goodbye, Alice!" }
    };
    yield return new object[]
    {
        new string[] { "start", "Bob", "done" },
        new string[] { "What is your name?", "Hello, Bob!", "Goodbye, Bob!" }
    };
}

[Theory]
[MemberData(nameof(ConversationFlows))]
public async Task MultiTurn_Flow(string[] inputs, string[] expected)
{
    await using var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        builder.Services.AddTransient<IAgent, GreetingAgent>();
    });

    var flow = host.CreateTestFlow();
    for (int i = 0; i < inputs.Length; i++)
    {
        flow = flow.Test(inputs[i], expected[i]);
    }
    await flow.StartTestAsync();
}
```

## Use mocks

Unit tests should isolate the component under test. Use Moq to replace external dependencies, such as AI services, databases, and recognizers, so that tests remain deterministic and fast.

### Inject mock dependencies

Design your agent to receive dependencies through its constructor rather than creating them internally:

```csharp
// Harder to test — agent owns the recognizer
public class WeatherAgent : AgentApplication
{
    private readonly WeatherService _weather = new WeatherService();
}

// Easier to test — dependency injected
public class WeatherAgent : AgentApplication
{
    private readonly IWeatherService _weather;

    public WeatherAgent(AgentApplicationOptions options, IWeatherService weather)
        : base(options)
    {
        _weather = weather;
    }
}
```

### Replace a service in tests

```csharp
[Fact]
public async Task Weather_ReturnsFormattedForecast()
{
    var mockWeather = new Mock<IWeatherService>();
    mockWeather
        .Setup(s => s.GetForecastAsync("Seattle", It.IsAny<CancellationToken>()))
        .ReturnsAsync(new Forecast { TemperatureC = 18, Summary = "Partly cloudy" });

    await using var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        builder.Services.AddSingleton<IWeatherService>(mockWeather.Object);
        builder.Services.AddTransient<IAgent>(sp =>
            new WeatherAgent(
                new AgentApplicationOptions(sp.GetRequiredService<IStorage>()),
                sp.GetRequiredService<IWeatherService>()));
    });

    await host.CreateTestFlow()
        .Send("weather in Seattle")
        .AssertReplyContains("18")
        .StartTestAsync();
}
```

### Verify service calls

```csharp
mockWeather.Verify(
    s => s.GetForecastAsync("Seattle", It.IsAny<CancellationToken>()),
    Times.Once);
```

## Simulate HTTP services

Use `Microsoft.Agents.Builder.Testing.Http` when you want to test your real service client's request serialization, response parsing, or error handling without contacting a downstream service. Keep service-interface mocks when you only need to isolate the agent's conversation logic.

`HttpSimulation` works alongside `AgentTestHost` and `TestFlow`, or independently with clients that accept an `HttpClient` or `HttpMessageHandler`. It supplies responses and checks outbound requests. Your real client and agent still perform parsing, retries, and reply generation.

### Test a successful response

The following agent receives an `HttpClient`, requests a profile, and replies with the service's display name:

```csharp
using Microsoft.Agents.Builder;
using Microsoft.Agents.Builder.App;
using Microsoft.Agents.Builder.State;
using System.Net.Http;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;

public class ProfileAgent : AgentApplication
{
    private readonly HttpClient _profiles;

    public ProfileAgent(AgentApplicationOptions options, HttpClient profiles)
        : base(options)
    {
        _profiles = profiles;
        OnMessage("profile", ReadProfileAsync);
    }

    private async Task ReadProfileAsync(
        ITurnContext context, ITurnState state, CancellationToken cancellationToken)
    {
        using var response = await _profiles.GetAsync("me", cancellationToken);
        response.EnsureSuccessStatusCode();
        using var profile = JsonDocument.Parse(
            await response.Content.ReadAsStringAsync(cancellationToken));

        await context.SendActivityAsync(
            profile.RootElement.GetProperty("displayName").GetString()!,
            cancellationToken: cancellationToken);
    }
}
```

Arrange the expected request before creating the host:

```csharp
using Microsoft.Agents.Builder;
using Microsoft.Agents.Builder.App;
using Microsoft.Agents.Builder.Testing;
using Microsoft.Agents.Builder.Testing.Http;
using Microsoft.Agents.Storage;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

[Fact]
public async Task Profile_UsesServiceResponse()
{
    using var http = new HttpSimulation();
    http.Expect(HttpMethod.Get, "https://profiles.example.test/me")
        .RespondJson(new { displayName = "Synthetic User" });

    await using (var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddHttpSimulation(http);
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        builder.Services.AddHttpClient("profiles", client =>
            client.BaseAddress = new Uri("https://profiles.example.test/"));
        builder.Services.AddTransient<IAgent>(services =>
            new ProfileAgent(
                new AgentApplicationOptions(services.GetRequiredService<IStorage>())
                {
                    HttpClientFactory = services.GetRequiredService<IHttpClientFactory>()
                },
                services.GetRequiredService<IHttpClientFactory>().CreateClient("profiles")));
    }))
    {
        await host.CreateTestFlow()
            .Send("profile")
            .AssertReply("Synthetic User")
            .StartTestAsync();
    }

    http.Verify();
}
```

`AddHttpSimulation` intercepts standard factory-created default, named, and typed clients. It preserves client settings and delegating handlers, including authentication and retry handlers. It replaces only the supported terminal HTTP transport. Intercepted requests never fall back to the network.

Arrange all expectations before host creation or flow construction, because either can begin application work. Await that work and stop the host before calling `Verify()`. Disposal cancels built-in pending responses but doesn't assert, so teardown doesn't mask the original test exception.

Each expectation is required once. Missing requests, unexpected requests, ambiguous matches, and exhausted sequences fail verification. Unexpected requests remain verification failures even if your agent catches the immediate exception.

If you construct `AgentApplicationOptions` manually, assign the test service provider's `IHttpClientFactory` to its `HttpClientFactory` property, as shown in the following example. Service registration doesn't change a different factory already held by application options.

### Match the request

Expectations match the method and resolved absolute URI, including the origin. The simulator ignores query-pair order but preserves duplicate values and rejects extra query pairs. Use `WithQuery` to add expected pairs.

Add constraints for the meaningful request fields:

```csharp
http.Expect(HttpMethod.Post, "https://service.example.test/messages")
    .WithHeader("Authorization", "Bearer synthetic-token")
    .WithJsonBody(body =>
        body.GetProperty("channel").GetString() == "test-channel" &&
        body.GetProperty("text").GetString() == "Hello")
    .RespondJson(new { id = "message-id" });
```

Use `ForClient` to match a client name. Independent expectations can arrive in any order. If requests share a match and need successive outcomes, use one sequence rather than competing expectations. JSON predicates must not retain their document-backed argument; clone an element if you need it after the predicate returns.

### Simulate failures and retries

An HTTP failure is a response with a non-success status. A network failure has no HTTP response. Use a separate test for each arrangement:

```csharp
http.Expect(HttpMethod.Get, "https://profiles.example.test/me")
    .RespondJson(
        new { error = new { code = "Forbidden" } },
        status: HttpStatusCode.Forbidden);
```

```csharp
http.Expect(HttpMethod.Get, "https://profiles.example.test/me")
    .Throw(() => new HttpRequestException("Synthetic connection failure"));
```

Assert the fallback reply that your agent implements, or the exception from the awaited flow if it propagates the failure. The simulator doesn't call `EnsureSuccessStatusCode`, map service errors, or generate fallback replies.

Some APIs report failure inside a successful HTTP response. For example, test Slack's HTTP `200` with `{"ok":false}` separately from an HTTP error.

To test a real retry policy, declare a finite sequence:

```csharp
http.ExpectSequence(HttpMethod.Get, "https://profiles.example.test/me")
    .Respond(HttpStatusCode.ServiceUnavailable)
    .RespondJson(new { displayName = "Recovered User" });
```

The simulator doesn't install a retry policy. Keep your actual client or delegating retry handler, and configure its supported delay or time-provider hook for fast tests. Every step must be consumed; extra attempts fail instead of repeating the last response.

Use `RespondText` to test malformed JSON or an unexpected content type. Use `Respond` with a configuration callback for headers or binary content. `RespondAsync` receives a live request and cancellation token and must return a fresh response and content. Don't retain that request. Use `Throw` for deliberate failures rather than throwing from a response callback.

### Test cancellation without sleeps

`WaitForCancellation` keeps a request pending until its cancellation token is canceled or the simulation is disposed. `Received` signals when the expectation's first attempt is reserved:

```csharp
[Fact]
public async Task HttpRequest_PropagatesCallerCancellation()
{
    using var http = new HttpSimulation();
    var expected = http.Expect(HttpMethod.Get, "https://profiles.example.test/me")
        .WaitForCancellation();
    using var client = http.CreateClient();
    using var cancellation = new CancellationTokenSource();

    var pending = client.GetAsync("https://profiles.example.test/me", cancellation.Token);
    await expected.Received;
    cancellation.Cancel();

    await Assert.ThrowsAnyAsync<OperationCanceledException>(() => pending);
    http.Verify();
}
```

Use your test runner's bounded timeout as a deadlock guard, not a sleep to coordinate the test. `TestFlow.Send` doesn't expose a turn cancellation token; use `TestAdapter.ProcessActivityAsync` with an explicit token for turn-level cancellation tests.

A synthetic timeout exception tests recovery logic, not the elapsed `HttpClient.Timeout` timer. Fake time only affects components explicitly using that time provider.

### Inspect requests and manage client lifetimes

`CreateClient()` and `CreateHandler()` each return a fresh wrapper over the same simulation state. Disposing one doesn't reset a sequence or destroy the other clients. Return a fresh client from factory or transport callbacks, because service clients can dispose the client they receive.

`Exchanges` exposes immutable snapshots instead of the original request objects. Authorization, cookie, API-key headers, and common credential query values are redacted. Request bodies aren't captured by default.

Use `HttpSimulationOptions` to set `CaptureRequestBody`, `MaxRequestBodyBytes` \(default 64 KiB\), and `MaxRequests` \(default 1,000\). Body matching, capture, and journal growth are bounded. Exceeding a limit fails instead of accepting a truncated match.

Use only synthetic credentials and fixtures. Captured bodies can still contain application-sensitive data.

### Test channel and service clients

Some clients need explicit injection in addition to `AddHttpSimulation`:

| Client or scenario | Test setup |
| --- | --- |
| Teams APIs | Supply the connector and user-token REST clients in turn services. The Teams extension can then construct its real API client over simulated transports while `TestAdapter` captures replies. |
| Graph through MSTeams | Set `agent.TeamsExtension.GraphHttpMessageHandlerFactory = () => http.CreateHandler()` before processing turns. This opt-in override preserves Graph middleware and token acquisition. Dispose returned Graph clients when finished. |
| Teams message extensions and task modules | Assert invoke or card payloads. An empty strict simulation can detect unexpected downstream calls; returning a URL doesn't mean the agent fetched or rendered it. |
| Slack Web API | Routes can send through the API client instead of the adapter reply queue. Assert the HTTP request and payload rather than requiring an adapter reply. |
| AI clients | Inject the SDK's supported client or handler transport and supply protocol-valid completion or streaming fixtures. Use direct assertions instead of a live AI judge in offline tests. |
| Attachments | Preserve downloader URL, host, and credential validation. Separately validated transports need their own supported injection; factory interception isn't process-wide. |

For examples, see the [agent sample HTTP tests](https://github.com/microsoft/Agents-for-net/tree/main/src/tests/Microsoft.Agents.SampleTest).

HTTP simulation doesn't test the agent's inbound ASP.NET endpoint, a channel's UI, or an elapsed service timeout. It can't intercept arbitrary `new HttpClient()` calls, native gRPC, or WebSockets. Use asynchronous HTTP operations; synchronous `HttpClient.Send` isn't implemented. Terminal substitution also doesn't reproduce automatic redirect, cookie, compression, proxy, DNS, or TLS behavior. Use a dedicated HTTP-stack integration test for those contracts.

## Semantic validation using AI

When your agent calls a language model and its output is nondeterministic, exact text assertions are brittle. `SemanticValidator` uses an AI judge to evaluate whether a reply satisfies a yes/no question.

### SemanticValidator

```csharp
var validator = new SemanticValidator(chatClient, "Does this response describe the weather?");

await host.CreateTestFlow()
    .Send("What is the weather in Seattle?")
    .AssertReplySatisfies(validator, timeout: 60_000)
    .StartTestAsync();
```

The validator sends the agent's reply text to the AI judge with the assertion question. If the judge responds with "yes," the assertion passes. If it responds with "no," the test fails with a detailed message showing the prompt and the actual reply.

### Create an IChatClient

```csharp
using Azure.AI.OpenAI;
using Azure.Core;
using Microsoft.Extensions.AI;

IChatClient chatClient = new AzureOpenAIClient(
        new Uri(endpoint),
        new ApiKeyCredential(apiKey))   // ApiKeyCredential is from System.ClientModel
    .GetChatClient(deploymentName)
    .AsIChatClient();
```

### Custom IResponseValidator

Implement `IResponseValidator` when `SemanticValidator` doesn't fit, for example, when the reply is an Adaptive Card rather than plain text:

```csharp
public class WeatherCardValidator : IResponseValidator
{
    private readonly IChatClient _judge;
    private readonly string _location;

    public WeatherCardValidator(IChatClient judge, string location)
    {
        _judge = judge;
        _location = location;
    }

    public async Task ValidateAsync(IActivity reply, CancellationToken ct = default)
    {
        string content;

        if (!string.IsNullOrEmpty(reply?.Text))
        {
            content = reply.Text;
        }
        else
        {
            var card = reply?.Attachments?
                .FirstOrDefault(a => a.ContentType == ContentTypes.AdaptiveCard);

            if (card?.Content == null)
                throw new InvalidOperationException("Reply has neither text nor Adaptive Card.");

            // Content is JsonElement after TestAdapter round-trip — use ToString()
            content = card.Content.ToString()!;
        }

        var messages = new List<ChatMessage>
        {
            new(ChatRole.System, "Answer only 'yes' or 'no'."),
            new(ChatRole.User, $"Does this contain a weather forecast for {_location}?\n\n{content}")
        };

        var response = await _judge.GetResponseAsync(messages, cancellationToken: ct);
        var answer = response?.Text?.Trim().ToLowerInvariant() ?? string.Empty;

        if (answer.StartsWith("yes"))
            return;

        if (answer.StartsWith("no"))
            throw new InvalidOperationException(
                $"Validation failed for '{_location}'. Agent replied:\n{content}");

        throw new InvalidOperationException($"Unexpected judge response: '{answer}'");
    }
}
```

Usage:

```csharp
[Fact(Skip = "Requires Azure OpenAI. Set AZURE_OPENAI_ENDPOINT, AZURE_OPENAI_KEY, AZURE_OPENAI_DEPLOYMENT_NAME.")]
public async Task WeatherAgent_ReturnsSeattleForecast()
{
    string endpoint   = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")!;
    string apiKey     = Environment.GetEnvironmentVariable("AZURE_OPENAI_KEY")!;
    string deployment = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME")!;

    IChatClient judge = new AzureOpenAIClient(new Uri(endpoint), new ApiKeyCredential(apiKey))
        .GetChatClient(deployment)
        .AsIChatClient();

    var validator = new WeatherCardValidator(judge, "Seattle");

    await using var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        // ... register Kernel and agent
    });

    await host.CreateTestFlow()
        .SendConversationUpdate()
        .AssertReplyContains("Welcome")
        .Send("What is the weather forecast for Seattle today?")
        .AssertReplySatisfies(validator, timeout: 60_000)
        .AssertNoMoreReplies()
        .StartTestAsync();
}
```

Note

Tests that call external AI services are slow and have environmental dependencies. Mark them with `[Fact(Skip = "...")]` and a clear message about required environment variables. Run them in a dedicated CI stage rather than with your unit test suite.

## Test middleware

Attach middleware to `host.Adapter` before creating test flows. All flows created from that host process activities through the middleware.

### Transcript logging

```csharp
[Fact]
public async Task Transcript_CapturesAllActivities()
{
    await using var host = AgentTestHost.Create(builder =>
    {
        builder.Services.AddSingleton<IStorage, MemoryStorage>();
        builder.Services.AddTransient<IAgent, EchoAgent>();
    });

    var transcript = new MemoryTranscriptStore();
    host.Adapter.Use(new TranscriptLoggerMiddleware(transcript));

    await host.CreateTestFlow()
        .SendConversationUpdate()
        .AssertReply("Hello and Welcome!")
        .Send("hello")
        .AssertReply("You said: hello")
        .AssertNoMoreReplies()
        .StartTestAsync();

    var activities = await GetTranscriptAsync(
        host.Adapter.Conversation.ChannelId,
        host.Adapter.Conversation.Conversation.Id,
        transcript);

    // ConversationUpdate in, welcome out, message in, echo out = 4
    Assert.Equal(4, activities.Count);
}

private static async Task<IList<IActivity>> GetTranscriptAsync(
    string channelId, string conversationId, ITranscriptStore store)
{
    var result = new List<IActivity>();
    string token = null;
    do
    {
        var page = await store.GetTranscriptActivitiesAsync(channelId, conversationId, token);
        token = page.ContinuationToken;
        result.AddRange(page.Items);
    } while (token != null);
    return result;
}
```

## Use TestAdapter directly

Use `AgentTestHost` for the recommended setup path. However, you can create `TestAdapter` and `TestFlow` directly when you want lower-level control or are testing a standalone callback.

```csharp
[Fact]
public async Task DirectAdapter_Echo()
{
    var adapter = TestAdapter.Create(channelId: Channels.Msteams);

    async Task BotCallback(ITurnContext tc, CancellationToken ct)
    {
        if (tc.Activity.Type == ActivityTypes.Message)
            await tc.SendActivityAsync($"echo:{tc.Activity.Text}", cancellationToken: ct);
    }

    await new TestFlow(adapter, BotCallback)
        .Test("foo", "echo:foo")
        .StartTestAsync();
}
```

### Customize the conversation reference

```csharp
var adapter = TestAdapter.Create(
    channelId:        "msteams",
    userId:           "u42",
    userName:         "Alice",
    botId:            "mybot",
    botName:          "MyBot",
    conversationId:   "conv-42",
    conversationName: "Test Room");
```

Set the conversation reference directly on the host's adapter before creating flows:

```csharp
host.Adapter.Conversation = new ConversationReference
{
    ChannelId    = Channels.Msteams,
    User         = new ChannelAccount("alice", "Alice"),
    Agent        = new ChannelAccount("bot",   "Bot"),
    Conversation = new ConversationAccount(false, "conv-1", "Conversation 1"),
    ServiceUrl   = "https://test.example.com"
};
```

## Testing OAuth and token flows

`TestAdapter` exposes methods to prepopulate user tokens. These methods let you test agents that use [GetUserTokenAsync](https://learn.microsoft.com/en-us/dotnet/api/microsoft.agents.builder.userauth.tokenservice.usertokenclientwrapper.getusertokenasync) or single sign-on flows without connecting to a real identity provider.

### Prepopulate a token

```csharp
host.Adapter.AddUserToken(
    connectionName: "MyOAuthConnection",
    channelId:      Channels.Test,
    userId:         "user1",
    token:          "fake-access-token");
```

### Prepopulate an exchangeable token for single sign-on

```csharp
host.Adapter.AddExchangeableToken(
    connectionName:  "MyOAuthConnection",
    channelId:       Channels.Test,
    userId:          "user1",
    exchangableItem: "sso-token",
    token:           "fake-access-token");
```

### Simulate an exchange failure

```csharp
host.Adapter.ThrowOnExchangeRequest(
    connectionName:  "MyOAuthConnection",
    channelId:       Channels.Test,
    userId:          "user1",
    exchangableItem: "bad-sso-token");
```

## Insert delays

Use `.Delay()` when your agent has time-dependent behavior.

```csharp
await host.CreateTestFlow()
    .Send("start")
    .Delay(TimeSpan.FromSeconds(2))
    .Send("are you still there?")
    .AssertReply("Yes, I'm here.")
    .StartTestAsync();
```

## Timeout defaults and debugging

All assertion methods have a `timeout` parameter in milliseconds, with a default value of `3000`. When you attach the Visual Studio debugger, the system automatically sets timeouts to `uint.MaxValue` so that breakpoints don't cause spurious failures.

For long-running agent operations, such as calls to a language model, pass an explicit timeout.

```csharp
.AssertReplySatisfies(validator, timeout: 60_000)
```

`AssertNoMoreReplies()` uses a shorter default of `1000` ms since the agent already finished processing.

## Reference

### AgentTestHost

| Member | Description |
| --- | --- |
| `AgentTestHost.Create(configure)` | Creates and starts the host. Preregisters `TestAdapter` as `IChannelAdapter`. |
| `host.Adapter` | The `TestAdapter` instance. Attach middleware here. |
| `host.CreateTestFlow()` | Resolves `IAgent` from DI and returns a `TestFlow`. |
| `host.DisposeAsync()` | Stops the host. Use `await using` to dispose. |

### TestAdapter

| Member | Description |
| --- | --- |
| `TestAdapter.Create(...)` | Factory for a fully configured adapter. |
| `adapter.Conversation` | The `ConversationReference` used for all activities. |
| `adapter.ActiveQueue` | Queue of activities sent by the agent. |
| `adapter.Use(middleware)` | Attaches middleware. Returns `this` for chaining. |
| `adapter.AddUserToken(...)` | Prepopulates a user token for OAuth testing. |
| `adapter.AddExchangeableToken(...)` | Prepopulates an SSO-exchangeable token. |
| `adapter.ThrowOnExchangeRequest(...)` | Configures an exchange request to throw. |

### TestFlow methods

| Method | Description |
| --- | --- |
| `.Send(text)` | Sends a message activity. |
| `.Send(activity)` | Sends any activity type. |
| `.SendConversationUpdate()` | Sends a ConversationUpdate with the default user. |
| `.SendConversationUpdate(members)` | Sends a ConversationUpdate with specific members. |
| `.Test(input, expected)` | `.Send()` + `.AssertReply()` shorthand. |
| `.AssertReply(string)` | Exact text match \(trimmed\). |
| `.AssertReplyContains(string)` | Substring match. |
| `.AssertReplyOneOf(string[])` | Match any one of several strings. |
| `.AssertReply(Activity)` | Match by activity type and text. |
| `.AssertReply(Action<IActivity>)` | Custom sync validation; throw to fail. |
| `.AssertReplySatisfies(Func<IActivity, Task>)` | Custom async validation. |
| `.AssertReplySatisfies(IResponseValidator)` | Delegate to a validator object. |
| `.AssertTypingIndicator()` | Expects a Typing activity. |
| `.AssertNoMoreReplies()` | Fails if any activity arrives within 1 second. |
| `.Delay(ms)` | Inserts a pause in the flow. |
| `.StartTestAsync()` | Returns the task to await the configured flow's completion. |

### HttpSimulation

| Member | Description |
| --- | --- |
| `new HttpSimulation(options)` | Creates an isolated HTTP simulation with optional limits and capture settings. |
| `http.Expect(method, absoluteUri)` | Declares one required outbound request. |
| `http.ExpectSequence(method, absoluteUri)` | Declares successive required outcomes for one match. |
| `expectation.RespondJson(body, status)` | Supplies fresh JSON content and an optional status. |
| `expectation.Throw(exceptionFactory)` | Supplies a deliberate transport failure. |
| `expectation.WaitForCancellation()` | Keeps the request pending until cancellation or simulation disposal. |
| `expectation.Received` | Signals the expectation's first reserved attempt, not its completion. |
| `http.CreateClient(name)` / `http.CreateHandler(name)` | Creates a fresh explicit-injection wrapper over the shared simulation state. |
| `http.Exchanges` | Returns immutable, sanitized request and outcome snapshots. |
| `http.Verify()` | Checks required outcomes, recorded violations, and pending operations. |

### SemanticValidator

| Member | Description |
| --- | --- |
| `new SemanticValidator(chatClient, prompt)` | Creates a validator. `prompt` is a yes/no question about the reply. |
| `ValidateAsync(activity, ct)` | Passes if AI responds "yes"; throws if "no" or unexpected. |
