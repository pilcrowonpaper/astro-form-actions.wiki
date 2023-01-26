These can be imported from `astro-form-actions`:

```ts
import { action } from "astro-form-actions";
```

## `action()`

Handles all POST requests sent to the page.

```ts
const action: (
  astroGlobal: Astro,
  handle: (
    formData: FormData
  ) => Promise<ResolveResponse | RejectResponse | RedirectResponse>,
  enableCSRFProtection?: boolean // default: true
) => Promise<ResolvedResult | RejectedResult | RedirectResult>;
```

```ts
type ResolvedResult = {
  type: "resolved";
  response: Response | null;
  body: Record<string, any>;
  inputValues: Record<string, string | undefined>;
  error: null;
  redirectLocation: null;
};

type RejectedResult = {
  type: "rejected";
  response: Response | null;
  body: null;
  inputValues: Record<string, string | undefined>;
  error: Record<string, any>;
  redirectLocation: null;
};

type RedirectResult = {
  type: "redirect";
  response: Response;
  body: null;
  inputValues: Record<string, string | undefined>;
  error: null;
  redirectLocation: string;
};
```

## `redirect()`

```ts
const redirect: (status: number, location: string) => RedirectResponse;
```

## `reject()`

```ts
const reject: (status: number, data?: Record<string, any>) => RejectResponse;
```

## `resolve()`

```ts
const resolve: (body?: Record<string, any>) => ResolveResponse;
```
