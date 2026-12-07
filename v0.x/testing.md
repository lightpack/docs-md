# Testing

> **Lightpack** extends `PHPUnit` to support integration tests for your HTTP routes, responses, and API endpoints. To feature test a route and its response, create a test class in `tests/Http` folder in your project root. 

You can see an example of a test class provided in `tests/` folder.

```php
<?php

namespace Tests\Http;

use Lightpack\Testing\TestCase;

class HomeTest extends TestCase
{
    public function testItRendersHomePage()
    {
        $this->request('GET', '/');
        $this->assertResponseStatus(200);
    }
}
```

## Making Requests

To test an HTTP route, use `request()` method. For testing a **JSON** API route, use `requestJson()` method. Both of these methods are used to simulate an HTTP request.

### request()

This method takes 3 parameters:

* Request method,
* HTTP route,
* Optional payload.

For example, to make a `GET` request to `/homepage` route:

```php
$this->request('GET', '/homepage');
```

For example, to make a `POST` request to `/products` route:

```php
$this->request('POST', '/products', ['name' => 'Lightpack']);
```

### requestJson()

Use this method to make **JSON** requests. It accepts the same parameters that `request()` method does. For example, to make a **JSON** `POST` request to `/products` route:

```php
$this->requestJson('POST', '/products', ['name' => 'Lightpack']);
```

## Asserting HTML Responses

Once you have made a request to a route, you can then assert returned response using following assertion methods:

```php
$this->assertRouteNotFound();
$this->assertResponseStatus();
$this->assertResponseBody();
$this->assertResponseBodyContains();
```

- **assertRouteNotFound()** 
  
Sets up an expectation that the next request to the given route will throw a `RouteNotFoundException`. Pass the route as the argument — the method internally makes the `GET` request and expects the exception.

```php
$this->assertRouteNotFound('/invalid-route');
```

- **assertResponseStatus()** 

Asserts that the response status code matches the expected value. Pass the desired HTTP status code (e.g., 200 for OK, 302 for redirect, 404 for not found).

```php
$this->request('POST', '/login', [
    'email' => 'foo@bar.com', 
    'password' => 'secret'
]);

$this->assertResponseStatus(302);
```

- **assertResponseBody()**: 
  
Asserts that the response body matches the given string exactly. Use this to confirm the precise output returned by the route.

```php
$this->request('GET', '/hello');
$this->assertResponseBody('Hello, World!');
```

- **assertResponseBodyContains()**
  
Asserts that the response body contains the given string. Use this for partial matches when you don't need to check the entire response.

```php
$this->request('GET', '/page');
$this->assertResponseBodyContains('Welcome');
```

## Asserting JSON Responses

```php
$this->assertResponseHasValidJson();
$this->assertResponseJson();
$this->assertResponseJsonHasKey();
$this->assertResponseJsonKeyValue();
$this->assertResponseJsonKeyMissing();
```

- **assertResponseHasValidJson()**
  
  Asserts that the response body is valid JSON. Use this to ensure your endpoint returns a properly formatted JSON response.

  ```php
  $this->request('GET', '/api/products');
  $this->assertResponseHasValidJson();
  ```

- **assertResponseJson()**
  
  Asserts that the response JSON matches the given array exactly. Use this to check for a full match with the expected JSON structure and values.

  ```php
  $this->request('GET', '/api/products/1');
  $this->assertResponseJson(['id' => 1, 'name' => 'Lightpack']);
  ```

- **assertResponseJsonHasKey()**
  
  Asserts that a specific key exists in the response JSON. Supports dot notation for nested keys.

  ```php
  $this->request('GET', '/api/user');
  $this->assertResponseJsonHasKey('profile.email');
  ```

- **assertResponseJsonKeyValue()**
  
  Asserts that a specific key in the JSON response has the expected value. Supports dot notation for nested keys.

  ```php
  $this->request('GET', '/api/user');
  $this->assertResponseJsonKeyValue('profile.email', 'john@example.com');
  ```

- **assertResponseJsonKeyMissing()**
  
  Asserts that a specific key is absent from the response JSON. Supports dot notation for nested keys.

  ```php
  $this->request('GET', '/api/user');
  $this->assertResponseJsonKeyMissing('password');
  ```

## Asserting Redirect Responses

```php
$this->assertRedirectUrl();
$this->assertRedirectRoute();
$this->assertResponseIsRedirect();
```

- **assertRedirectUrl()**
  
  Asserts that the response is a redirect to the specified URL. Use this to confirm the correct redirect location after an action.

  ```php
  $this->request('POST', '/login', [
      'email' => 'foo@bar.com',
      'password' => 'secret'
  ]);
  $this->assertRedirectUrl('/dashboard');
  ```

- **assertRedirectRoute()**
  
  Asserts that the response is a redirect to a named route. Accepts route name and optional route parameters. Use this instead of `assertRedirectUrl()` when your redirect uses named routes.

  ```php
  $this->request('POST', '/login', [
      'email' => 'foo@bar.com',
      'password' => 'secret'
  ]);
  $this->assertRedirectRoute('dashboard');
  ```

  With route parameters:

  ```php
  $this->assertRedirectRoute('profile.show', ['id' => 1]);
  ```

- **assertResponseIsRedirect()**
  
  Asserts that the response is a redirect (any 3xx status code). Use this to check if the action results in a redirect, regardless of destination.

  ```php
  $this->request('POST', '/logout');
  $this->assertResponseIsRedirect();
  ```

## Asserting Sessions

```php
$this->withSession();
$this->assertSessionHas();
$this->assertSessionMissing();
$this->assertSessionHasErrors();
$this->assertSessionHasNoErrors();
$this->assertSessionHasOldInput();
```

- **withSession()**
  
  Sets session data before making a request. Use this to simulate a session state, such as a logged-in user or pre-filled data.

  ```php
  $this->withSession(['user_id' => 1]);
  $this->request('GET', '/dashboard');
  ```

- **assertSessionHas()**
  
  Asserts that the session contains the given key (and optionally, the expected value). Use this to check if session data is set after a request.

  ```php
  $this->request('POST', '/login', [
      'email' => 'foo@bar.com',
      'password' => 'secret'
  ]);
  $this->assertSessionHas('user_id');
  ```

  With expected value:

  ```php
  $this->assertSessionHas('status', 'active');
  ```

- **assertSessionMissing()**
  
  Asserts that the session does not contain the given key. Use this to verify that session data was cleared after an action.

  ```php
  $this->request('POST', '/logout');
  $this->assertSessionMissing('user_id');
  ```

- **assertSessionHasErrors()**
  
  Asserts that the session contains validation errors for the given fields. Use this to verify validation error handling.

  ```php
  $this->request('POST', '/register', [
      'email' => '',
      'password' => ''
  ]);
  $this->assertSessionHasErrors(['email', 'password']);
  ```

  Without arguments, asserts that the session has at least one validation error:

  ```php
  $this->assertSessionHasErrors();
  ```

- **assertSessionHasNoErrors()**
  
  Asserts that the session contains no validation errors. Use this to verify that a successful request did not produce validation errors.

  ```php
  $this->request('POST', '/register', [
      'email' => 'foo@bar.com',
      'password' => 'secret'
  ]);
  $this->assertSessionHasNoErrors();
  ```

- **assertSessionHasOldInput()**
  
  Asserts that the session contains old input data for the specified fields. Useful for checking form repopulation after validation errors.

  ```php
  $this->request('POST', '/register', [
      'email' => 'foo@bar.com',
      'password' => ''
  ]);
  $this->assertSessionHasOldInput(['email']);
  ```

## Asserting Headers

```php
$this->withHeaders();
$this->assertResponseHasHeader();
$this->assertResponseHeaderEquals();
```

- **withHeaders()**
  
  Sets custom HTTP headers for the next request. Use this to simulate requests with specific headers (e.g., authentication, content type).

  ```php
  $this->withHeaders([
      'Authorization' => 'Bearer token',
      'Accept' => 'application/json'
  ]);
  $this->request('GET', '/api/data');
  ```

- **assertResponseHasHeader()**
  
  Asserts that the response contains the specified header. Use this to check if a header is present in the response.

  ```php
  $this->request('GET', '/api/data');
  $this->assertResponseHasHeader('Content-Type');
  ```

- **assertResponseHeaderEquals()**
  
  Asserts that a response header matches the expected value. Use this to verify the exact value of a header in the response.

  ```php
  $this->request('GET', '/api/data');
  $this->assertResponseHeaderEquals('Content-Type', 'application/json');
  ```

## Asserting Signed URLs

```php
$this->assertInvalidUrlSignature();
```
  
  Asserts that the request will throw an `InvalidUrlSignatureException` with a 403 status code. 
  
  Use this before making a request to a signed URL that should fail due to a tampered, invalid, expired, or missing signature.

  ```php
  $this->assertInvalidUrlSignature();
  $this->request('GET', '/download/123?signature=bad');
  ```

## Asserting Cookies

```php
$this->withCookies();
$this->assertCookieHas();
$this->assertCookieEquals();
$this->assertCookieMissing();
```

- **withCookies()**
  
  Sets cookies for the next request. Use this to simulate requests with specific cookie values (e.g., authentication, preferences).

  ```php
  $this->withCookies(['theme' => 'dark', 'token' => 'abc123']);
  $this->request('GET', '/profile');
  ```

- **assertCookieHas()**
  
  Asserts that a cookie exists in the response.

  ```php
  $this->request('GET', '/set-cookie');
  $this->assertCookieHas('theme');
  ```

- **assertCookieEquals()**
  
  Asserts that a cookie exists and has the expected value.

  ```php
  $this->request('GET', '/set-cookie');
  $this->assertCookieEquals('theme', 'dark');
  ```

- **assertCookieMissing()**
  
  Asserts that a cookie does not exist in the response.

  ```php
  $this->request('GET', '/set-cookie');
  $this->assertCookieMissing('old_token');
  ```

## Asserting Authentication

```php
$this->assertGuest();
$this->assertAuthenticated();
```

- **assertGuest()**
  
  Asserts that the current user is a guest (not authenticated).

  ```php
  $this->request('POST', '/logout');
  $this->assertGuest();
  ```

- **assertAuthenticated()**
  
  Asserts that the current user is authenticated.

  ```php
  auth()->loginAs($user);
  $this->assertAuthenticated();
  ```

## Asserting File Uploads

```php
$this->withFiles();
```

- **withFiles()**
  
  Simulates file uploads for the next request. Accepts file specs keyed by form field name. Each spec may contain `name`, `content`, and `mime` — all optional with sensible defaults.

  Storage is automatically faked to an isolated temp directory so that `store()` never writes to the real storage directory. All temp files and the temp storage directory are cleaned up after the test.

  **Single file upload:**

  ```php
  $this->withFiles([
      'avatar' => ['name' => 'photo.jpg', 'mime' => 'image/jpeg'],
  ])->request('POST', '/settings/avatar');
  ```

  **Multiple files on the same field:**

  ```php
  $this->withFiles([
      'images' => [
          ['name' => 'photo1.jpg', 'mime' => 'image/jpeg'],
          ['name' => 'photo2.jpg', 'mime' => 'image/jpeg'],
          ['name' => 'photo3.png', 'mime' => 'image/png'],
      ],
  ])->request('POST', '/gallery');
  ```

  **With custom content:**

  ```php
  $this->withFiles([
      'document' => ['name' => 'report.pdf', 'content' => '%PDF-1.4...', 'mime' => 'application/pdf'],
  ])->request('POST', '/upload');
  ```

- **fakeStorage()**
  
  Replaces the `storage` service in the container with a `LocalStorage` instance pointing to an isolated temp directory. This ensures `store()`, `delete()`, and other storage operations during your test never touch the real `storage/` directory.

  **You usually don't call this directly** — `withFiles()` calls it automatically when faking file uploads.

  **Call it manually** only when you need storage faking without a file upload. For example, testing a route that deletes a file from storage:

  ```php
  public function testDeleteFileRoute()
  {
      // Fake storage so delete() operates on a temp dir, not real storage
      $dir = $this->fakeStorage();

      // Create a fake file in the temp storage so the route can delete it
      file_put_contents($dir . '/report.pdf', 'fake content');

      // Hit the DELETE route — it will call $storage->delete('report.pdf')
      $this->request('DELETE', '/files/report');

      // Assert the file was actually removed from temp storage
      $this->assertFalse(file_exists($dir . '/report.pdf'));
  }
  ```

  The temp directory and all its contents are automatically removed after the test.

## Asserting Emails

```php
$this->assertMailSent();
$this->assertMailNotSent();
$this->assertMailCount();
$this->assertMailSubject();
$this->assertMailContains();
$this->assertMailSentFrom();
$this->assertMailSentTo();
$this->assertNoMailSentTo();
$this->assertMailSentToAll();
$this->assertMailCc();
$this->assertMailCcAll();
$this->assertMailBcc();
$this->assertMailBccAll();
$this->assertMailReplyTo();
$this->assertMailReplyToAll();
$this->assertMailHasAttachment();
$this->assertMailHasAttachments();
$this->assertMailHasNoAttachments();
```

- **assertMailSent()**
  
  Asserts that at least one email was sent during the test.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertMailSent();
  ```

- **assertMailNotSent()**
  
  Asserts that no emails were sent during the test.

  ```php
  $this->request('GET', '/');
  $this->assertMailNotSent();
  ```

- **assertMailCount()**
  
  Asserts that an exact number of emails were sent.

  ```php
  $this->request('POST', '/invite-team', [
      'emails' => ['user1@example.com', 'user2@example.com']
  ]);
  $this->assertMailCount(2);
  ```

- **assertMailSubject()**
  
  Asserts that an email with the specified subject was sent.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertMailSubject('Welcome to Lightpack!');
  ```

- **assertMailContains()**
  
  Asserts that an email body contains the specified text.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertMailContains('Thank you for registering');
  ```

- **assertMailSentFrom()**
  
  Asserts that an email was sent from the specified address.

  ```php
  $this->request('POST', '/contact', ['message' => 'Hello']);
  $this->assertMailSentFrom('noreply@example.com');
  ```

- **assertMailSentTo()**
  
  Asserts that an email was sent to the specified recipient.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertMailSentTo('new@example.com');
  ```

- **assertNoMailSentTo()**
  
  Asserts that no email was sent to the specified recipient.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertNoMailSentTo('admin@example.com');
  ```

- **assertMailSentToAll()**
  
  Asserts that an email was sent to all specified recipients.

  ```php
  $this->request('POST', '/invite-team', [
      'emails' => ['user1@example.com', 'user2@example.com']
  ]);
  $this->assertMailSentToAll(['user1@example.com', 'user2@example.com']);
  ```

- **assertMailCc()**
  
  Asserts that an email was CC'd to the specified address.

  ```php
  $this->request('POST', '/send-report');
  $this->assertMailCc('manager@example.com');
  ```

- **assertMailCcAll()**
  
  Asserts that an email was CC'd to all specified addresses.

  ```php
  $this->request('POST', '/send-report');
  $this->assertMailCcAll(['manager@example.com', 'supervisor@example.com']);
  ```

- **assertMailBcc()**
  
  Asserts that an email was BCC'd to the specified address.

  ```php
  $this->request('POST', '/send-invoice');
  $this->assertMailBcc('accounting@example.com');
  ```

- **assertMailBccAll()**
  
  Asserts that an email was BCC'd to all specified addresses.

  ```php
  $this->request('POST', '/send-invoice');
  $this->assertMailBccAll(['accounting@example.com', 'archive@example.com']);
  ```

- **assertMailReplyTo()**
  
  Asserts that an email has the specified reply-to address.

  ```php
  $this->request('POST', '/contact', ['email' => 'customer@example.com']);
  $this->assertMailReplyTo('support@example.com');
  ```

- **assertMailReplyToAll()**
  
  Asserts that an email has all specified reply-to addresses.

  ```php
  $this->request('POST', '/contact');
  $this->assertMailReplyToAll(['support@example.com', 'sales@example.com']);
  ```

- **assertMailHasAttachment()**
  
  Asserts that an email has the specified attachment.

  ```php
  $this->request('POST', '/send-invoice');
  $this->assertMailHasAttachment('invoice.pdf');
  ```

- **assertMailHasAttachments()**
  
  Asserts that an email has all specified attachments.

  ```php
  $this->request('POST', '/send-documents');
  $this->assertMailHasAttachments(['contract.pdf', 'terms.pdf']);
  ```

- **assertMailHasNoAttachments()**
  
  Asserts that an email has no attachments.

  ```php
  $this->request('POST', '/send-notification');
  $this->assertMailHasNoAttachments();
  ```

## Asserting HTTP Requests

Fake outbound HTTP calls so tests never touch the network. `fakeHttp()` intercepts `request()`, `stream()`, and `download()` on every `Http` instance — requests are recorded and stubbed responses returned.

```php
$this->fakeHttp();
$this->assertRequestSent();
$this->assertRequestSentTo();
$this->assertRequestSentTimes();
$this->assertNothingSent();
```

Map URL patterns to stubs via `Http::fakeResponse()`, a string body, or a callable receiving the request. Patterns match by exact URL, `*` glob, or substring:

```php
use Lightpack\Http\Http;

$this->fakeHttp([
    'api.example1.com/*' => Http::fakeResponse(['id' => 'abc'], 201),
    'api.example2.com'   => 'OK',
    '*'                  => fn ($request) => Http::fakeResponse($request['data']),
]);

(new Http)->post('https://api.example.com/emails', ['to' => 'x@y.z']);

$this->assertRequestSent();
$this->assertRequestSentTo('api.example.com');
$this->assertRequestSentTimes(1);
```

Calling `fakeHttp()` with no arguments stubs every request with a `200` empty body. Fakes are cleared automatically between tests; `Http::clearFakes()` restores real requests manually.

Use `Http::recordedRequests()` for assertions beyond the helpers — each entry carries `method`, `url`, `data`, and `headers`.

- **assertRequestSent()**
  
  Asserts that at least one outbound HTTP request was made.

  ```php
  $this->request('POST', '/checkout', ['item_id' => 9]);
  $this->assertRequestSent();
  ```

- **assertRequestSentTo()**
  
  Asserts that a recorded request URL contains the given text.

  ```php
  $this->request('POST', '/checkout', ['item_id' => 9]);
  $this->assertRequestSentTo('api.stripe.com');
  ```

- **assertRequestSentTimes()**
  
  Asserts that an exact number of outbound requests were made.

  ```php
  $this->request('POST', '/checkout', ['item_id' => 9]);
  $this->assertRequestSentTimes(2);
  ```

- **assertNothingSent()**
  
  Asserts that no outbound requests were made.

  ```php
  $this->request('GET', '/products');
  $this->assertNothingSent();
  ```

## Asserting Jobs

Fake the job engine so `dispatch()` records jobs instead of executing them.

```php
$this->fakeJobs();
$this->assertJobDispatched();
$this->assertJobNotDispatched();
$this->assertJobDispatchedWith();
$this->assertJobCount();
$this->assertNoJobsDispatched();
```

Each dispatch is recorded with its handler, payload, delay, and queue:

```php
$this->fakeJobs();

app(RegisterUserAction::class)->run();

$this->assertJobDispatched(SendWelcomeMailJob::class);
$this->assertJobDispatchedWith(SendWelcomeMailJob::class, ['user_id' => 42]);
$this->assertJobNotDispatched(DangerJob::class);
```

Alternatively set `JOB_ENGINE=fake` in `phpunit.xml` to fake jobs for the whole suite. `fakeJobs()` returns the `FakeEngine`; its `dispatched()` exposes raw entries (`handler`, `payload`, `delay`, `queue`) for assertions beyond the helpers. To test what a job actually does, call `run()` on it directly — faking only records the dispatch.

- **assertJobDispatched()**
  
  Asserts that the job was dispatched at least once.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertJobDispatched(SendWelcomeMailJob::class);
  ```

- **assertJobNotDispatched()**
  
  Asserts that the job was never dispatched.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertJobNotDispatched(DeleteUserJob::class);
  ```

- **assertJobDispatchedWith()**
  
  Asserts that a dispatch carried (at least) the given payload keys.

  ```php
  $this->request('POST', '/register', ['email' => 'new@example.com']);
  $this->assertJobDispatchedWith(SendWelcomeMailJob::class, ['user_id' => 42]);
  ```

- **assertJobCount()**
  
  Asserts that an exact number of jobs were dispatched.

  ```php
  $this->request('POST', '/invite-team', ['emails' => ['a@x.com', 'b@x.com']]);
  $this->assertJobCount(2);
  ```

- **assertNoJobsDispatched()**
  
  Asserts that no jobs were dispatched.

  ```php
  $this->request('GET', '/products');
  $this->assertNoJobsDispatched();
  ```

## Asserting AI

Swap the AI provider for a scripted `Fake` — no API calls are made. Call `fakeAi()` before the code under test resolves `ai()`. Scripted responses are consumed in order; the last response repeats once the script is exhausted.

```php
$this->fakeAi();
$this->assertAiCalled();
$this->assertAiPromptContains();
$this->assertToolCalled();
$this->assertToolNotCalled();
$this->assertToolCalledWith();
```

To simulate a tool call, script the tool-decision JSON first, then the final answer:

```php
$fake = $this->fakeAi([
    '{"tool": "get_weather", "params": {"city": "Paris"}}',
    'Sunny in Paris.',
]);

app(WeatherAgent::class)->run();

$this->assertAiCalled();
$this->assertAiPromptContains('Paris');
$this->assertToolCalled('get_weather');
$this->assertToolCalledWith('get_weather', ['city' => 'Paris']);
$this->assertToolNotCalled('send_email');
```

`fakeAi()` returns the `Fake` provider: `requests()` exposes recorded calls and `respondWith()` re-scripts responses mid-test. `embed()` returns deterministic vectors, so `embed()` + `similar()` flows work end to end.

- **assertAiCalled()**
  
  Asserts that at least one AI request was made.

  ```php
  $this->request('POST', '/chat', ['message' => 'Hello']);
  $this->assertAiCalled();
  ```

- **assertAiPromptContains()**
  
  Asserts that some recorded AI request contained the given text.

  ```php
  $this->request('POST', '/chat', ['message' => 'Summarize this doc']);
  $this->assertAiPromptContains('Summarize');
  ```

- **assertToolCalled()**
  
  Asserts that the tool was invoked.

  ```php
  $this->request('POST', '/agent', ['task' => 'weather in Paris']);
  $this->assertToolCalled('get_weather');
  ```

- **assertToolNotCalled()**
  
  Asserts that the tool was never invoked.

  ```php
  $this->request('POST', '/agent', ['task' => 'weather in Paris']);
  $this->assertToolNotCalled('send_email');
  ```

- **assertToolCalledWith()**
  
  Asserts that a tool call carried (at least) the given params.

  ```php
  $this->request('POST', '/agent', ['task' => 'weather in Paris']);
  $this->assertToolCalledWith('get_weather', ['city' => 'Paris']);
  ```

## Database Testing

For tests that interact with the database, use the `DatabaseTrait` to automatically manage migrations and transactions.

```php
<?php

use Lightpack\Testing\TestCase;
use Lightpack\Testing\DatabaseTrait;

class UserDatabaseTest extends TestCase
{
    use DatabaseTrait;
    
    public function testUserCreation()
    {
        $user = new User();
        $user->email = 'test@example.com';
        $user->save();
        
        $this->assertNotNull($user->id);
    }
}
```

The `DatabaseTrait` provides:

- Runs migrations before all tests in the class
- Wraps each test in a database transaction
- Automatically rolls back changes after each test
- Ensures clean database state between tests

### Database Assertions

```php
$this->assertDatabaseHas();
$this->assertDatabaseMissing();
$this->assertDatabaseCount();
```

- **assertDatabaseHas()**
  
  Asserts that a database table contains a row matching the given conditions. Use this to verify that a record was created or updated correctly.

  ```php
  $this->request('POST', '/register', [
      'email' => 'foo@bar.com',
      'password' => 'secret'
  ]);
  
  $this->assertDatabaseHas('users', ['email' => 'foo@bar.com']);
  ```

- **assertDatabaseMissing()**
  
  Asserts that a database table contains no row matching the given conditions. Use this to verify that a record was deleted or never created.

  ```php
  $this->request('DELETE', '/users/1');
  
  $this->assertDatabaseMissing('users', ['id' => 1]);
  ```

- **assertDatabaseCount()**
  
  Asserts that a database table has the given number of rows.

  ```php
  $this->request('POST', '/users/bulk', ['count' => 5]);
  
  $this->assertDatabaseCount('users', 5);
  ```

## Authentication Testing

Use `auth()->loginAs()` to simulate a logged-in user without requiring credentials.

```php
public function testAuthenticatedUserCanAccessDashboard()
{
    $user = new User(1);

    auth()->loginAs($user);
    
    $this->request('GET', '/dashboard');
    $this->assertResponseStatus(200);
}
```

Testing protected routes:

```php
public function testGuestCannotAccessProtectedRoute()
{
    $this->request('GET', '/admin/users');
    $this->assertResponseStatus(302);
    $this->assertRedirectRoute('login');
}
```

Testing API authentication:

```php
public function testApiRequiresAuthentication()
{
    $this->requestJson('GET', '/api/users');
    $this->assertResponseStatus(401);
}

public function testApiWithValidToken()
{
    $this->withHeaders(['Authorization' => 'Bearer valid-token'])
         ->requestJson('GET', '/api/users');
    $this->assertResponseStatus(200);
}
```

## Method Chaining

All assertion methods return `$this`, allowing you to chain multiple assertions:

```php
$this->request('POST', '/login', [
        'email' => 'user@example.com',
        'password' => 'secret'
    ])
    ->assertResponseStatus(302)
    ->assertRedirectRoute('dashboard')
    ->assertSessionHasNoErrors()
    ->assertMailSent()
    ->assertMailSentTo('user@example.com');
```
