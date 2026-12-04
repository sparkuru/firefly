# Add page authoring to content CLI

## Goal

Allow an author to create a new Firefly page from `content/add.py`, alongside the existing post and memo workflows.

## Background

- `content/add.py` offers interactive `post` and `memo` creation and a `format PATH` command for existing Markdown, but has no page-creation entry point.
- The existing `tooling/new-article.py` creator accepts the `pages` collection, collects page layout and slug, and delegates metadata validation to the existing organizer.
- The content workspace contract places newly authored pages at `pages/<safe-slug>.md` and requires schema-valid metadata. The existing CLI locates the content workspace beside `add.py` and uses the configured Firefly tooling checkout.

## Requirements

1. Provide both a `page` subcommand and a page choice in the existing no-subcommand menu. Present page-specific help and prompts, and accept the existing applicable editor, configuration, logging, and draft options.
2. Create one new Markdown file directly under the workspace's `pages/` directory. Allow the author to choose a safe filename; do not overwrite or follow an existing file or symlink. Reuse the existing article creation and metadata validation behavior for pages, including page layout and slug, editor invocation, and final save confirmation.
3. Apply the existing configurable draft default and precedence to pages, including the `--draft` override. Preserve cancellation and actionable failure behavior without leaving an unintended page behind.
4. Preserve existing post, memo, `format`, and initialization behavior and the existing workspace/tooling configuration boundary. Describe page creation in CLI help.

## Acceptance Criteria

- [x] Both `python3 content/add.py page` and the interactive menu can create a page in an isolated synthetic content workspace. The saved file has the selected filename and body, a valid page layout and slug, and metadata accepted by the existing page schema.
- [x] The flow allows the existing page-layout and slug choices, editor configuration, and final save confirmation. Draft defaults and explicit overrides behave consistently with post creation.
- [x] Existing filenames and symlinks are not overwritten, unsafe filenames are rejected, and cancellation or creator/editor failure does not create a page.
- [x] Existing post and memo creation, `format PATH`, initialization, and their argument/help behavior remain compatible.
- [x] Focused automated checks exercise both page entry points, metadata and draft choices, cancellation, collisions, invalid input, and relevant existing workflows using synthetic temporary files. Run appropriate Python syntax/lint and existing metadata-organizer regression checks, recording any unavailable prerequisite.

## Out of Scope

- Appending text to an existing page, bulk creation or formatting, changing page routes or the content schema, and adding nested page-folder selection.
- Editing owner-managed external copies of `add.py`, deploying or publishing the site, or committing and archiving without a separate owner instruction.
