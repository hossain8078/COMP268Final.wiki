The workflow is in [`.github/workflows/main.yml`](https://github.com/hossain8078/COMP268Final/blob/main/.github/workflows/main.yml). It runs on every push and pull request to `main`, and by hand from the **Actions** tab.

![CI Build](https://github.com/hossain8078/COMP268Final/actions/workflows/main.yml/badge.svg)

| Step | Command | Fails when |
| --- | --- | --- |
| 1. Checkout code | `actions/checkout` | |
| 2. Setup .NET | `actions/setup-dotnet`, version 9 | |
| 3. Restore | `dotnet restore` | A package can not be found |
| 4. Build | `dotnet build --configuration Release` | There is a compile error |
| 5. Format check | `dotnet format --verify-no-changes` | Spacing or style is not clean |
| 6. Publish | `dotnet publish` | The API can not be packaged |
| 7. Upload artifact | `actions/upload-artifact` | |

The last step keeps the published API as a file named `wwi-api`. Anyone on the team can download it from the run page.

## CI, not deployment

The pipeline builds and packages the API. It does not put it on a server. It also has no database, so the endpoints are tested by hand. See [How to run and test](https://github.com/hossain8078/COMP268Final/wiki/How-To-Run-And-Test).

## When the check is red

1. Open the [Actions tab](https://github.com/hossain8078/COMP268Final/actions) and choose the red run.
2. Open the step with the X and read the last lines.
3. For the format check, run this on your computer and commit the result:

```bash
dotnet format WWI.WebAPI.sln
```
