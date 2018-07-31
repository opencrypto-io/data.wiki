
# Rules

## Git Repository
### Commits

1. Split changes to separate commits by project.
2. Commit message:
    1. Use prefix `(projectname)`. For example: `(ethereum) Update logos`. When you updating webids, then prefix will be `(webids)` and so on.

### Pull Requests (PR)

## Database

### Project 
1. `id`
    1. Don't fill. Its automatically generated from project directory name.
2. `web`
    1. Only official web page(s).
    2. Use array only when there is 2 or more items.
3. `team`
    1. Only humans, please.
    2. `team.name`
        1. Nicknames or fictional names are allowed, when real name is not known.
    3. `team.roles`
        1. Each role separate by comma (`,`). For example: `Co-founder, CEO`