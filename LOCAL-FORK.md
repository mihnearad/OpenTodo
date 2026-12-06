# About this fork

This is a personal fork of [OpenTodoApp/OpenTodo](https://github.com/OpenTodoApp/OpenTodo) (AGPL-3.0-only). The default branch is `local`. It is not the upstream project and carries no support from it.

What differs from upstream:

- `patches/statusbar-fade.patch`: one CSS rule that fades the iPhone status bar strip into the header glow. The same change is applied to the source in this branch.
- Upstream's workflows, Dependabot, CODEOWNERS and funding files are removed, so none of them run here.
- `.github/workflows/local-build.yml` builds `ghcr.io/mihnearad/opentodo` every night from the newest upstream `main` plus the patches. It publishes the image only; it does not push merged source.

Images:

- `:local` is the latest build.
- `:src-<12 characters>` names the upstream commit the build came from.

Add a change: put a `git diff` of it in `patches/`, with a name that sorts after the existing ones. If a patch stops applying, the workflow opens one issue.

Source offer (AGPL-3.0 section 13): the complete source of the running build is this repository's `local` branch together with the upstream commit named in the image tag.
