
# Rules

## Git workflow
### Commits

* [GC-1] Split changes to separate commits by project.
* Commit messages:
    * [GC-2] Use prefix `(projectname)`. For example: `(ethereum) Update logos`. When you updating webids, then prefix will be `(webids)` and so on. 

### Pull Requests (PR)
TODO

## Directory structure
TODO

## Database

### Common properties

* `webids`
    * [DCP-1] Custom services is linkable via webid with `custom/` prefix. These webids dont have any definitions, and value is URL.
        * Example: 
          ```yaml
          custom/forum: https://forum.project.org    # valid
          custom/anything: https://anything.org      # valid too
          ```
* `start_date` / `end_date`
    * [DCP-2] Dates are written in format `YYYY-MM-DD`. For example: `2018-07-31`.

### Project 
* `id`
    * [DPR-1] Don't fill. Its automatically generated from project directory name.
* `name`
    * [DPR-2] Must be official name, usually with capital letter.
* `web`
    * [DPR-3] Only official web page(s).
    * [DPR-4] Use array only when there is 2 or more items.
* `team`
    * [DPR-5] Only humans, please.
    * `team.name`
        * [DPR-6] Nicknames or fictional names are allowed, when real name is not known.
    * `team.roles`
        * [DPR-7] Roles is separated by comma (`,`). For example: `Co-founder, CEO`.
* `whitepapers`
    * [DPR-8] Only whitepapers created direcly by project. One document = one whitepapers item.
    * `whitepapers.url`
        * [DPR-9] Only direct link to specific document/PDF.
* `tags` - TODO
* `partners` - TODO
* `history` - TODO
* `resources` - TODO

### Network

* `id` - TODO
* `name` - TODO

### WebIDs definition (webids.yaml)

* [WI-1] Don't create duplicate definitions, firstly look if definition not exists.
* Services with more types of webids:
    * [WI-2] Separate webids item for each purpose. Main purpose is without suffix, other purposes is written with `/<purpose>` suffix. For example: `reddit` webid points to Reddit thread and `reddit/user` points to Reddit user profile.