Version 1.0 introduces some breaking changes in the API for `effects` and `guards`:

- Both functions receive a single object with multiple keys instead of multiple parameters.
- Effects now receive the context.
- The context updater function inside `effect` is now called `setContext` instead of `update`.

Here's a diff between the fetch example on versions 0.x.x and 1.0.0:

<img width="1911" alt="Screen Shot 2021-06-14 at 10 19 43 AM" src="https://user-images.githubusercontent.com/33676/121916961-3d768580-ccfa-11eb-9099-d6ba74fd6018.png">
