# Forms, Input Handling, and Uploads

## Input Validation and Error Prevention

* Validate user inputs on blur or submit with clear, specific inline messages before sending requests.
* Prevent invalid states early using native input types (`type="email"`, `type="tel"`, `type="url"`, `inputmode="numeric"`).
* Verify `res.ok` before redirecting or resetting form fields on async submissions, and on failure preserve the user's typed values while showing an accessible `role="alert"` inline error message.

## Autofill and Forgiving Normalization

* Add standard HTML `autocomplete` attributes (`name`, `email`, `organization`, `current-password`, `new-password`, `street-address`, `postal-code`, `cc-number`) so browsers and password managers autofill cleanly.
* Trim leading/trailing whitespace and lowercase email inputs before validation and submission.
* Allow apostrophes, hyphens, spaces, and accented characters in name fields (for example, `O'Connor`, `Jean-Luc`, `María`). Never reject valid names with overly strict regex.

## Mobile Photo Uploads

* Compress and resize large camera uploads (especially multi megabyte Android/iOS photos) on the client before uploading, and validate file type and maximum file size with a clear error message.
