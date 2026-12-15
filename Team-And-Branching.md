**Team name:** Sprint Connect

| Member | Role | Responsibility |
| --- | --- | --- |
| Md Alamgir Hossain | Operations Specialist | Repository, README, GitHub Actions, pull request reviews and merges |
| Arijit Chakma | Developer | [US1](https://github.com/hossain8078/COMP268Final/wiki/US1-Find-Orders): find and search for my orders |
| Md Moksudul Haque | Developer | [US2](https://github.com/hossain8078/COMP268Final/wiki/US2-Delivery-Status): delivery status of an order |

## How we work

```mermaid
flowchart LR
    A["Branch from main"] --> B["Commit"] --> C["Pull request"] --> D["CI build"] --> E["Teammate review"] --> F["Merge"] --> G["Delete the branch"]
```

| Type | Used for | Example |
| --- | --- | --- |
| `feature` | A user story | `feature/arijit-us1-orders` |
| `fix` | A bug | `fix/startup-config` |
| `ops` | Pipeline and repo setup | `ops/github-actions-workflow` |
| `docs` | README and documents | `docs/readme-update` |

## Pull requests

| PR | Branch | What it brought |
| --- | --- | --- |
| [#1](https://github.com/hossain8078/COMP268Final/pull/1) | `fix/startup-config` | Connection string, dependency injection and logger fixes |
| [#2](https://github.com/hossain8078/COMP268Final/pull/2) | `UserHistory2-DeliveryStatus` | US2, delivery status |
| [#3](https://github.com/hossain8078/COMP268Final/pull/3) | `docs/readme-update` | README with team, vision, features and branching |
| [#4](https://github.com/hossain8078/COMP268Final/pull/4) | `feature/arijit-us1-orders` | US1, order list and search |
| [#5](https://github.com/hossain8078/COMP268Final/pull/5) | `ops/github-actions-workflow` | The CI build |
| [#6](https://github.com/hossain8078/COMP268Final/pull/6) | `docs/architecture-diagram` | Architecture diagrams |
| [#7](https://github.com/hossain8078/COMP268Final/pull/7) | `fix/alamgir-review-cleanup` | Test requests, and removed unused starter code |
| [#8](https://github.com/hossain8078/COMP268Final/pull/8) | `ops/add-publish-step` | Publish and upload steps |
| [#9](https://github.com/hossain8078/COMP268Final/pull/9) | `docs/readme-final-check` | Final README check |
