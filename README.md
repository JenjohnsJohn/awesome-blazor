# awesome-blazor

Blazor resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [learn.microsoft.com/aspnet/core/blazor](https://learn.microsoft.com/aspnet/core/blazor/)
- [dotnet.microsoft.com/apps/aspnet/web-apps/blazor](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
- [bunit.dev](https://bunit.dev/)
- [dotnet/aspnetcore](https://github.com/dotnet/aspnetcore)

## Practical comparison

Render a stock card with an editable quantity and reconnect the session. Check what happens to unsaved changes.

Compare server interactivity with WebAssembly for an offline editing requirement.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
