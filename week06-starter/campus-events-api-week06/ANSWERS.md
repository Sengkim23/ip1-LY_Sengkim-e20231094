## 1. Idempotency of `DELETE /events/2`

Idempotent means repeating the same request produces the same server state after the first call as doing it once, even if the HTTP status code differs. The first `DELETE /events/2` removes event 2 and returns `204`, leaving event 2 absent from the store. A second `DELETE /events/2` finds no event to delete and returns `404`, while the server state remains unchanged (event 2 is still deleted). Therefore, `DELETE` is still idempotent because repeated calls do not cause additional side effects or remove anything else.

## 2. Browser CORS vs. `curl`

The user's web browser (such as Chrome or Firefox) enforces Cross-Origin Resource Sharing (CORS) and blocks the Vue app on port 5173 from reading responses from port 3000 when the proper `Access-Control-Allow-Origin` headers are missing. CORS is a browser same-origin security policy rather than a firewall or a block on the server receiving the request. `curl` is a command-line HTTP client rather than a browser, so it does not enforce same-origin browser CORS rules and can read the response body directly.

## 3. NestJS Dependency Injection for `EventsService`

The NestJS IoC container creates `EventsService` when the application starts and initializes modules. It inspects `EventsController`'s constructor parameters, instantiates `EventsService`, and injects that instance into the controller automatically. By default, providers have singleton scope in NestJS, so one shared instance of `EventsService` is created (per injector/module context) and reused across consumers rather than creating a new one on every request.

## 4. Rejecting `booked: 50` in `ValidationPipe`

`forbidNonWhitelisted: true` inside `new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })` in `src/setup.ts` causes NestJS to reject requests containing properties not decorated on the target DTO with a `400` error. Without `forbidNonWhitelisted: true`, `whitelist: true` would strip `booked` from the DTO object, or if `whitelist: false` were used, `booked: 50` could reach the service layer. If that value were copied onto the event (for example, via object spreading `{ ...dto }`), a client could bypass booking rules and set an arbitrary `booked` count directly on creation.

## 5. Why Seat Capacity Lives in `BookingsService`

Checking remaining seats (`capacity - booked`) belongs in `BookingsService` because capacity rules are core business domain logic that must stay consistent regardless of how a request enters the API. `BookingsController` should stay thin and focus on HTTP routing, request parameters/body extraction, and status codes while delegating domain rules to the service. Validating only in the Vue form is not enough because any client—such as `curl`, scripts, or direct API callers—can bypass the frontend and send requests directly to the endpoint, and concurrent bookings require server-side checks against current state.