These can be imported from `astro-form-actions/client`:

```ts
import { submitForm } from "astro-form-actions/client";
```

## `submitForm()`

Submits a form with `fetch()`. Will redirect the user using `window.location.href` if `handleRedirect` is not provided.

```ts
const submitForm: <Body extends {} = {}, ErrorData extends {} = {}>(
  formElement: HTMLFormElement,
  handleRedirect?: (location: string) => void
) => Promise<ResolvedJsonResult | RejectedJsonResult | RedirectJsonResult>;
```

```ts
type ResolvedJsonResult = {
	type: "resolved";
	body: Record<string, any>;
	error: null;
	redirectLocation: null;
};
type RejectedJsonResult = {
	type: "rejected";
	body: null;
	error: Record<string, any>;;
	redirectLocation: null;
};
type RedirectJsonResult = {
	type: "redirect";
	body: null;
	error: null;
	redirectLocation: string;
};
```
