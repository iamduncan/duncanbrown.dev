# EmDash upgrade work order

This file is the handoff for upgrading the project at `/home/duncan/development/github/iamduncan/duncanbrown.dev` to the npm `latest` release. The updater resolved the direct packages, changed and installed them where needed, refreshed the project EmDash skills, and compared the installed core migration manifests. It did not edit application code, apply a database migration, or deploy the site.

## Package changes

- `@emdash-cms/cloudflare`: `0.35.0` → `1.7.1` (`^0.35.0` → `^1.7.1`)
- `@emdash-cms/plugin-forms`: `0.2.4` → `0.2.16` (`^0.2.4` → `^0.2.16`)
- `@emdash-cms/plugin-webhook-notifier`: `0.2.0` → `0.2.4` (`^0.2.0` → `^0.2.4`)
- `emdash`: `0.35.0` → `1.7.1` (`^0.35.0` → `^1.7.1`)

## Release entries to assess

These are the complete authored major, minor, and patch entries crossed by the direct EmDash packages in this project. Changesets dependency-bump entries and attribution wrappers have been removed. Check whether each entry affects code or configuration in this project. Do not adopt an unrelated feature merely because it appears here.

### Change 1

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch)  
Source: [#5296](https://github.com/emdash-cms/emdash/pull/5296)

Fixes Cloudflare AI Search returning scheduled content once its scheduled time passed, even if it had not been published yet. Scheduled entries now appear in search results only after they are published. If you upgrade with scheduled entries already indexed, they appear once publication re-indexes them; reindex from the AI Search settings page if a published entry is missing.

### Change 2

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch)  
Source: [#5025](https://github.com/emdash-cms/emdash/pull/5025)

Fixes the `durableObjects()` database adapter retrying every coalesced read one by one after the Durable Object rejects the batch as overloaded, which added load to an object that was already overloaded. Those reads now fail with the original overload error.

### Change 3

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch), `emdash@1.7.1` (patch)  
Source: [#2449](https://github.com/emdash-cms/emdash/pull/2449)

Fixes Cloudflare image renditions ignoring Astro's `fit` and single-keyword `position` options. Images requested with `fit="cover"` now crop to fill their box, and `cover`, `contain`, and `inside` never enlarge small sources. `fill` uses Cloudflare's `squeeze` mode, which can enlarge small sources.
  
  Cached renditions that revalidate by ETag refresh after upgrading, and renditions with different crop positions no longer share an ETag. Image requests with a `fit` value that is not valid in an HTTP header no longer fail with a 500 error, and on Cloudflare the same holds for `position`.

### Change 4

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch)  
Source: [#5311](https://github.com/emdash-cms/emdash/pull/5311)

Speeds up sandboxed plugin storage `putMany()` on Cloudflare D1 by writing records in batches instead of making a separate request for every record.
  
  Failure recovery changes: writes commit in chunks of up to 100 items. Previously, each successful item remained committed when a later item failed. A failed write now rolls back the entire failing chunk, including earlier writes and revision changes in that chunk. Completed chunks remain committed, and later chunks are not attempted. After a rejection, read stored values before deciding what to retry. Use sequential individual `put()` calls if recovery depends on per-item commits.

### Change 5

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch), `emdash@1.7.1` (patch)  
Source: [#5299](https://github.com/emdash-cms/emdash/pull/5299)

Fixes site settings and redirect rules on requests that use a per-session database, such as playground sessions and Durable Object preview sessions created with `createPreviewMiddleware()`. Each session now reads its own `getSiteSettings()` values and redirect rules. Previously, sessions that shared a Worker isolate could receive the title, tagline and other settings, or the redirects, of a different session.

### Change 6

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch)  
Source: [#5299](https://github.com/emdash-cms/emdash/pull/5299)

Updates the playground reset endpoint, `/_playground/reset`, to start a new session only on a `POST` request that sends the `X-EmDash-Request: 1` header. Following a link to the endpoint no longer clears the current playground session. The playground toolbar's reset button and the loading page's retry button send the new request, and the toolbar shows "Reset failed" when the reset does not complete.

### Change 7

Applies to: `@emdash-cms/cloudflare@1.7.1` (patch)  
Source: [#5296](https://github.com/emdash-cms/emdash/pull/5296)

Updates the Cloudflare Stream media provider to hide videos that require signed URLs, matching how the Cloudflare Images provider treats signed-only images. These videos no longer appear in the media picker, and looking one up by ID returns nothing. Entries that already reference such a video keep their saved media value.

### Change 8

Applies to: `@emdash-cms/cloudflare@1.7.0` (minor)  
Source: [#5109](https://github.com/emdash-cms/emdash/pull/5109)

Adds a `matchGroupsBy` option to the Cloudflare Access adapter so `roleMapping` can be keyed by IdP group ID instead of group display name. Some identity providers allow several groups with the same name and let members create groups, so with name matching a group named like a mapped key receives that key's role.
  
  Name matching stays the default. If members of your directory can create or rename groups, set `matchGroupsBy: "id"` and replace each group-name key with the group's `id` as reported by Access:
  
  ```ts
  auth: access({
  	teamDomain: "myteam.cloudflareaccess.com",
  	matchGroupsBy: "id",
  	roleMapping: {
  		"0b5c8e2a-3f1d-4c7e-9a61-2d4f8b7c1e90": 50,
  	},
  }),
  ```
  
  The `[cf-access] Identity from Access` log line now includes each group's `id` as well as its name. Matching by ID only helps when those differ: some generic SAML and OIDC providers report the group name as its `id`, and in that case you should restrict who can create groups in your identity provider instead. GitHub team keys keep the `"organization-name/team-name"` form with either setting.

### Change 9

Applies to: `@emdash-cms/cloudflare@1.7.0` (minor), `emdash@1.7.0` (patch)  
Source: [#5152](https://github.com/emdash-cms/emdash/pull/5152)

Fixes scheduled Workers Cache purges by adding the named `EmDashWorker` entrypoint for sites that re-export it as their default Worker export.
  
  To enable the fix on an existing site, replace the object-style default export in `src/worker.ts` with this re-export:
  
  ```ts
  export {
  	EmDashWorker as default,
  	EmDashRoom,
  	EmDashRoomSite,
  	PluginBridge,
  } from "@emdash-cms/cloudflare/worker";
  ```
  
  Sites with custom fetch or scheduled handling should extend `EmDashWorker`; see the [Cloudflare deployment documentation](https://docs.emdashcms.com/deployment/cloudflare/#a-custom-fetch-handler) for the `handleRoomUpgrade` and `createScheduledHandler()` delegation points. Custom scheduled handlers must pass `invalidateViaDefaultEntrypoint: true` to opt into RPC invalidation. The legacy object default export and direct `createScheduledHandler()` usage remain compatible, but scheduled Workers Cache purges require `EmDashWorker` as the site's default. `emdash doctor` recognizes the subclass form and adds a migration hint for legacy object-style entrypoints while continuing to accept their scheduler wiring. Cache invalidation from co-editing rooms and the plugin bridge is unchanged.

### Change 10

Applies to: `@emdash-cms/cloudflare@1.7.0` (minor), `emdash@1.7.0` (minor)  
Source: [#4686](https://github.com/emdash-cms/emdash/pull/4686)

Adds editorial comments: threads that staff leave on an entry while reviewing it, separate from the public comments visitors post.
  
  A thread points at the whole entry, a field, a Portable Text block, or a range of text in a block, and holds a conversation that can be resolved and reopened. Threads are private to staff and never appear on the site.
  
  In the entry editor, select text in any Portable Text field and choose **Comment** in the formatting toolbar, or press ⌘⌥M (Ctrl+Alt+M), to start a thread beside it. To comment on an image, embed, divider or other non-text block, choose **Comment** in its block menu (or, without edit access, select the block and choose **Comment** in the toolbar above it), and to comment on a whole field, use the comment button at the end of the field's label row. The comment button in the editor bar, just before the settings panel toggle, shows or hides the margin and shows how many threads are open. Commenting needs no edit access: Contributors who can't edit an entry, and anyone viewing an entry while someone else holds its edit lock, can still select text and comment. Commented text stays highlighted as you edit, and a thread whose text was deleted is listed as detached with the text it referred to. Links of the form `?thread=<id>` open the editor with that thread selected and its text in view, and **Go to text** on an open thread selects the text it refers to.
  
  The API lives under each entry, at `/_emdash/api/content/{collection}/{id}/threads`, with routes to list and start threads, reply, edit and delete comments, resolve and reopen threads, and store anchors after the entry's content changes. Each thread and comment in a response carries `can` flags that say what the caller may do with it.
  
  #### Mentions and email
  
  Type `@` in a comment to mention someone who can take part in threads. A comment body stores each mention as `<@USER_ID>`, and every thread in a response lists the users it mentions under `mentions`, with their current names, so a renamed user shows the new name. `GET …/threads/mentionable?q=` returns up to 10 people to mention, matched by display name, without email addresses. A new comment, or an edit that adds a mention, fails with `VALIDATION_ERROR` when it mentions a user who doesn't exist or can't take part. Mentions already in a comment don't stop it being edited.
  
  When the site has an email provider, a new comment emails the people it mentions, the thread's creator and the authors of its earlier comments that weren't deleted, except its own author, anyone who can no longer take part, and users whose email address isn't verified. Editing a comment to mention someone new emails only that person. The email has the entry's title, an excerpt of the comment and a link to the thread. Without an email provider, nothing is sent, and the comment is still saved. See [Comment on an entry](https://docs.emdashcms.com/guides/working-with-content/#comment-on-an-entry) for mentions and comment emails.
  
  #### MCP tools
  
  AI agents can review entries through five MCP tools: `editorial_thread_list`, `editorial_mentionable_list`, `editorial_thread_create`, `editorial_comment_create` and `editorial_thread_resolve`. A token needs the `content:read` scope for `editorial_thread_list` and `editorial_mentionable_list`, and the `content:write` scope for the other three. `editorial_mentionable_list` finds the user IDs that comment bodies mention as `<@USER_ID>`. The user behind the token needs the `editorial:comment` and `content:read_drafts` permissions for every tool.
  
  `editorial_thread_create` starts a thread on the whole entry, or on one field when you pass `field`. To comment on specific text, pass `field` and the exact `quote`, with optional `prefix` and `suffix` to tell repeated text apart. The tool finds the quote in the entry's current draft. Passing `prefix` or `suffix` without `quote` fails with `VALIDATION_ERROR`.
  
  #### Visual editing
  
  Editors can review threads on the site itself. In edit mode, each element bound with `{...entry.edit}` or `{...entry.edit.field}` shows a badge with the number of its open threads; threads on text and blocks in a field count toward that field's badge, and threads on a field the page doesn't show count toward the entry's badge. Hover over or tab to a bound element to show its comment button, which opens a popover where you can reply, resolve a thread you're allowed to resolve, follow **Open in admin**, and start a new thread on the entry or field.
  
  A Portable Text field rendered with `<PortableText>` in edit mode gets a badge of its own even when no element around it is bound with `{...entry.edit.field}`. Its text and block threads are highlighted in the page editor, and clicking a highlight opens a popover next to it with just the threads on that text while the cursor stays in the text, and the field's badge still lists all of them; press ⌘⌥M (Ctrl+Alt+M) in a highlight to move to its reply box instead. To start a thread on text, select it and choose **Comment** in the formatting toolbar, or press ⌘⌥M (Ctrl+Alt+M). When you edit text that a thread points at, the thread moves with it on the next save. The page editor now keeps each block's `_key` when it saves, instead of giving every block a new one, so links to a block from comments and other content survive edits made on the page.
  
  The toolbar loads threads with one request per entry on the page, at most four at a time, and only for signed-in users in edit mode who can take part in threads. The popover's code loads the first time someone opens it, from the editor-only `/_emdash/visual-editing/comments` page, which the site's Astro build bundles with `@astrojs/react`, as it does the inline editor. Pages for logged-out visitors don't change.
  
  #### Permissions
  
  Two permissions are new in `@emdash-cms/auth`. Every editorial route also needs `content:read_drafts`.
  
  - `editorial:comment` (Contributor and above): read threads, start them, and reply.
  - `editorial:manage` (Editor and above): resolve, reopen and delete any thread, and delete anyone's comment.
  
  A thread's creator may also resolve and reopen it, and so may the entry's author when they hold `content:edit_own`. A creator may delete their own thread until someone else replies, and only a comment's author may edit it. Storing recomputed anchors needs edit access to the entry and its current `_rev`.
  
  New playground sessions open with example threads on the "Building for the Long Term" post, from a demo reviewer, so visitors can reply, resolve and add their own.
  
  #### Upgrading
  
  A migration adds two tables, `_emdash_editorial_threads` and `_emdash_editorial_comments`. Threads stay while an entry is in the trash, where their comments and threads can still be deleted but not added, edited, resolved or moved, and are deleted with the entry or its collection. Site transfer leaves them out.

### Change 11

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch), `emdash@1.7.0` (patch)  
Source: [`822ac68`](https://github.com/emdash-cms/emdash/commit/822ac68065a54a72252192919d8782846678a131)

On sites with an Astro `base`, admin and API requests under the base path, such as `/blog/_emdash/api/...`, now get the same authentication and request checks as the unprefixed paths. This includes the external auth provider, the `X-EmDash-Request` header, the admin Content-Security-Policy, the setup redirect and the write checks that run during a site transfer. Redirect rules, 404 logging and the visual editing toolbar no longer apply to these paths. This also covers a base with spaces or non-ASCII characters, such as `/my blog` or `/über`, whose requests arrive percent-encoded.
  
  API tokens sent to paths under the base were previously ignored. They are now accepted and scope-checked as on the unprefixed paths.
  
  In `@emdash-cms/cloudflare`, preview mode and playground mode now apply their route restrictions to paths under the base, and Hyperdrive no longer serves `_emdash` reads under the base from the cached binding.

### Change 12

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch), `emdash@1.7.0` (patch)  
Source: [#5106](https://github.com/emdash-cms/emdash/pull/5106)

Fixes the D1 and Durable Object read-replica bookmark cookies (`__em_d1_bookmark`, `__em_do_bookmark`) being set on requests that carry an `Authorization: Bearer` header the site never verified. The cookie is now set only for a signed-in session or a token the site has accepted, so a valid token sent to a public page no longer receives one. Requests with a Bearer header are still routed to the primary database.

### Change 13

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch)  
Source: [#5027](https://github.com/emdash-cms/emdash/pull/5027)

Fixes Cloudflare Access `roleMapping` ignoring GitHub teams and assigning `defaultRole` to new users. Use organization-qualified team names as mapping keys, such as `"my-org/Web Admins": 50`; bare team names are not matched because users can create identically named teams in other organizations. Teams are matched in the order returned by Access, after any IdP groups. Existing users keep their assigned roles unless `syncRoles` is enabled.

### Change 14

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch), `emdash@1.7.0` (patch)  
Source: [#5143](https://github.com/emdash-cms/emdash/pull/5143)

Fixes the visual editing toolbar and Cloudflare preview toolbar overflowing on narrow screens. Both toolbars now wrap to fit the viewport, keeping the visual editing toolbar's **Publish** button, close buttons, and long status or error messages visible on mobile and in languages with longer labels.

### Change 15

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch), `emdash@1.7.0` (patch)  
Source: [#4701](https://github.com/emdash-cms/emdash/pull/4701)

Fixes media served through EmDash's media route (R2 or local storage without a public bucket URL) being served as full-size originals in production when `siteUrl` isn't set in `astro.config.mjs` and neither `EMDASH_SITE_URL` nor `SITE_URL` is set at build time, as in the Cloudflare templates. On pages rendered on demand, the `Image` and `Gallery` components from `emdash/ui` now get resized WebP renditions and a responsive `srcset` without extra configuration, through the Cloudflare Images binding with the Cloudflare adapter's default image service, or through sharp on Node. Prerendered pages still need `siteUrl`, `EMDASH_SITE_URL` or `SITE_URL` when `astro build` runs. These images are served as the original file instead of failing when the Cloudflare Images binding returns an error, for example after the plan's monthly transformations run out, or on Node without `sharp` installed.

### Change 16

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch), `emdash@1.7.0` (patch)  
Source: [#5164](https://github.com/emdash-cms/emdash/pull/5164)

Makes `emdash media repair-usage` stop safely before exhausting D1's per-request query allowance on Workers Paid, leaving queries available to release write leases and save status. Repair returns `CONTENT_USAGE_QUERY_LIMIT` and preserves its indexed-source count instead of returning a generic failure. This does not enable large collections to finish: resumable batches are not yet supported, and repeated runs restart at the first entry. Use `--json` and check the returned status rather than treating exit code `0` as complete coverage. The lower query allowance on Workers Free is not covered by this safeguard.

### Change 17

Applies to: `@emdash-cms/cloudflare@1.7.0` (patch)  
Source: [`770d9c8`](https://github.com/emdash-cms/emdash/commit/770d9c84c183b1fb47853227bcd42afb0c299e87)

Updates the plugin bridge for sandboxed plugins on Cloudflare to declare its internal helper methods as JavaScript private (`#`) members instead of TypeScript `private`. The bridge methods that plugins call are unchanged.

### Change 18

Applies to: `@emdash-cms/cloudflare@1.6.0` (minor), `emdash@1.6.0` (minor)  
Source: [#4911](https://github.com/emdash-cms/emdash/pull/4911)

Caches EmDash image files for one year on sites with a compatible route-cache provider, such as `cacheCloudflare()`. Original files from `/_emdash/api/media/file/` and eligible resized variants from `/_image` share the tag `emdash:media:<storageKey>`. Replacing an image, or deleting one whose stored file is removed, purges that tag. Deletes from the admin media library and media picker, the MCP `media_delete` tool and `ctx.media.delete()` in plugin routes are covered, subject to the [purge limitations](https://docs.emdashcms.com/deployment/route-caching/#media-files).
  
  Astro's `memoryCache()` does not receive automatic media cache entries at any response size; page caching is unaffected. Other providers must preserve distinct source URLs and transform options in their cache keys and support conditional requests. Audio, video, partial responses and original-file URLs with query strings are not stored. Variants are eligible only when their `href` is a plain EmDash media path or that path prefixed with the request's origin, without a nested query or fragment.
  
  Automatic variant caching and query normalization apply only to Astro's stock sharp service on Node and `@astrojs/cloudflare/image-service-workerd` on Cloudflare. With these services, `/_image` URLs for EmDash media redirect with a `301` when their outer query contains unknown or repeated parameters, uses a different parameter order or encodes values differently. This also applies without a cache provider. Stock-service URLs built by `<Image>` and `getImage()` are unaffected. Custom image services retain their existing handling and parameters without these redirects or automatic variant caching.

### Change 19

Applies to: `@emdash-cms/cloudflare@1.6.0` (patch), `@emdash-cms/plugin-forms@0.2.14` (patch)  
Source: [#4940](https://github.com/emdash-cms/emdash/pull/4940)

Updates `@cloudflare/kumo` to 2.19.0. These packages now require exactly `@cloudflare/kumo@2.19.0`, so sites and plugins that install Kumo themselves should upgrade to that version to match the admin's prebuilt styles. Update `emdash` and the Forms, Field Kit, AI Moderation and AI Search plugins together, since their earlier releases require Kumo 2.15.0.
  
  In the admin, date pickers use Kumo's refreshed day and month buttons, and button labels are vertically centred.
  
  Plugin admin pages built with Kumo may need changes for `Radio.Group` tests, `DatePicker` style overrides and `Dialog` maximum heights. [Upgrade to Kumo 2.19](https://docs.emdashcms.com/plugins/creating-native-plugins/distributing/#upgrade-to-kumo-219) describes each change, and [Match the admin's Kumo version](https://docs.emdashcms.com/plugins/creating-native-plugins/distributing/#match-the-admins-kumo-version) explains how a plugin pins Kumo.

### Change 20

Applies to: `@emdash-cms/cloudflare@1.6.0` (patch), `emdash@1.6.0` (patch)  
Source: [#4968](https://github.com/emdash-cms/emdash/pull/4968)

Fixes media usage tracking missing files linked by their `/_emdash/api/media/file/` URL. **Used in** now includes Portable Text paragraph link marks, HTML block `href` and `src` attributes, and whole string or URL field values, including fields inside blocks and repeaters.
  
  Counts both root-relative URLs and full same-site URLs copied from the Media Library. Full URLs must match the site origin resolved from configuration or environment, the Site URL setting, or the setup URL when neither is set. The Site URL setting is used only for HTTPS or loopback HTTP addresses; for other HTTP sites, configure `siteUrl` instead (or `EMDASH_SITE_URL` on Node.js). External URLs and URLs embedded in plain text are not counted. Deleting media still requires reviewing its references first; usage tracking does not prevent deletion.
  
  Playground sessions now record their setup origin automatically, so full URLs from **Copy URL** are counted without setting Site URL manually.
  
  #### Upgrade action
  
  Existing entries are not re-indexed automatically. After upgrading, run `npx emdash media repair-usage --all` against the upgraded instance (use `--url` to select the site), or save the affected entries again. Alternatives are the `media_usage_repair` MCP tool or `POST /_emdash/api/admin/media-usage/repair`, both with `{ "scope": "all" }`. Until repair completes or the entries are saved again, coverage can still show as complete and a linked file can show **No tracked references found**. See the [upgrade instructions](https://docs.emdashcms.com/deployment/updating/#fixed-media-url-link-usage) for connection options and verification.

### Change 21

Applies to: `@emdash-cms/cloudflare@1.6.0` (patch), `emdash@1.6.0` (minor)  
Source: [#4787](https://github.com/emdash-cms/emdash/pull/4787)

Fixes scheduled entries going live up to a minute after their scheduled time.
  
  On Cloudflare, each Cron Trigger run waits up to 70 seconds for upcoming entries and publishes each one at its scheduled time, so an entry scheduled about a minute or more ahead no longer depends on when the next trigger starts. Waiting uses no CPU time, but while entries are scheduled within that window a scheduled invocation stays open for up to about a minute, so consecutive invocations can overlap in Workers logs and metrics. Sites that use `createScheduledHandler()` from `@emdash-cms/cloudflare/worker` get this automatically.
  
  On Node.js, the scheduler runs the publishing sweep at the start of every minute, so an entry scheduled for a whole minute, as the admin sets it, goes live at that minute. A schedule with seconds, which only the API and MCP can set, can still go live up to a minute late.
  
  A scheduled publish that another scheduler run or an editor has already completed no longer runs `content:beforePublish` hooks, so a hook cannot record a rejection for an entry that is already live.
  
  A custom Worker entry point that calls `runScheduledTasks()` from `emdash/middleware` publishes only entries that are already due. To wait for upcoming entries, pass the new `publishUpcomingWithinMs` option:
  
  ```ts title="src/worker.ts"
  await runScheduledTasks({ publishUpcomingWithinMs: 70 * 1000 });
  ```

### Change 22

Applies to: `@emdash-cms/cloudflare@1.6.0` (patch), `emdash@1.6.0` (patch)  
Source: [#4866](https://github.com/emdash-cms/emdash/pull/4866)

Fixes registry and marketplace plugin routes intermittently returning `404 Plugin route not found` on warm Cloudflare isolates after an install, update, or uninstall. Requests to `/_emdash/api/plugins/*` check for plugin-state changes before checking route permissions, without requiring a redeploy. Only newer generation-tagged snapshots are applied, so replica lag can delay a change but cannot restore older plugin code or permissions.
  
  Plugin route requests return `503 PLUGIN_SYNC_ERROR` if state cannot be read or the requested plugin fails to load. Bundle and sandbox-load failures retry after a five-second backoff, or immediately when the plugin's stored state changes.
  
  On Durable Object SQL deployments, upgrade core and the Cloudflare adapter together so plugin state and its generation are committed atomically.
  
  Durable Object SQL also executes existing atomic batches for content saves, menus, seeding and block-type updates as single primary transactions instead of separate statements.

### Change 23

Applies to: `@emdash-cms/cloudflare@1.5.0` (minor), `emdash@1.5.0` (minor)  
Source: [#4695](https://github.com/emdash-cms/emdash/pull/4695)

Adds real-time co-editing to the admin editor, off by default for now. With `coEditing: true`, in collections with revisions, several people can edit an entry at the same time: each person sees the others' avatars, the field each one is in and their cursors in rich text, concurrent rich-text edits merge, and undo reverts only your own edits. A room for each entry saves everyone's edits together, with the same permissions, validation, hooks and revisions as other saves, and changes from the REST API, MCP, the CLI, the visual editor and plugins appear in open editors.
  
  Without co-editing, opening an entry takes an edit lock, and everyone else can only **Open read-only** or **Take over**. With it on, edit locks apply only in single-editor mode, which the editor uses, for example, in collections without revisions, on hosts that can't run rooms, and in browsers that can't open WebSocket connections. Admin tabs opened before co-editing is turned on keep single-editor mode until they reload. [Edit with other people](https://docs.emdashcms.com/guides/working-with-content/#edit-with-other-people) describes what editors see.
  
  - **Saved** appears once a save holds all of your own edits. After 5 seconds without a connection, the button shows **Offline**: typing continues and merges on reconnect, and **Preview**, publishing and the other operations are disabled until then.
  - Publishing, scheduling, unpublishing, discarding changes, restoring a version and moving to Trash first save everyone's edits, then run.
  - Fields other than rich text keep one of two simultaneous changes, except bylines, reference fields and taxonomy terms, which keep what each person adds and removes. **Turn into**, dragging, deleting, wrapping, joining or indenting a block loses text someone else types inside it at the same moment.
  - Edits that can't merge are saved as a recovery revision.
  
  Public pages run no new queries, with co-editing on or off. Where rooms run, opening an entry adds a join request and a WebSocket connection. A room saves 2 seconds after the latest change, and at least every 10 seconds while people keep typing, however many people edit. Measured on Node.js with an in-memory SQLite database, saving a 2,000-word entry took 2.27 ms of CPU time at the median (3.83 ms at the 95th percentile), about two thirds of it the site's own draft save. Merging a write from outside the editor took 0.80 to 1.19 ms, and a notification with nothing to merge 0.67 ms ([CPU time](https://docs.emdashcms.com/deployment/nodejs/#cpu-time)).
  
  #### What should I do?
  
  Nothing, unless you want co-editing. To turn it on, set the option and rebuild and deploy the site:
  
  ```js
  emdash({
  	coEditing: true,
  });
  ```
  
  On Node.js with `@astrojs/node`, in standalone or middleware mode, co-editing runs in the site's own process and the site starts as before. Check these cases first, which [Co-editing on Node.js](https://docs.emdashcms.com/deployment/nodejs/#co-editing) covers in detail:
  
  - A reverse proxy must forward WebSocket upgrades on `/_emdash/api/content/{collection}/{id}/room`. Otherwise each browser session falls back to single-editor mode after three failed connections, and the server logs a `[co-editing]` warning.
  - Several processes on one database: route each room path to one process, for example by hashing the path, or leave co-editing off.
  - `node:cluster` workers, including PM2's cluster mode, keep single-editor mode.
  - Another WebSocket handler on the same server must leave room paths alone. Replace a `ws` server created with `{ server }`, `express-ws` or `@fastify/websocket` with a `ws` server created with `noServer: true` that handles only your paths, or leave co-editing off.
  - On Node.js 22.16 to 22.20, 23, and 24.0 to 24.8, a server whose only `upgrade` listener is EmDash's answers upgrade requests on other paths, such as `Upgrade: h2c`, with `404`. Node.js 22.21 and later, and 24.9 and later, serve them as before.
  - While rooms are open, EmDash handles `SIGTERM` and `SIGINT` and stops the process up to 5 seconds later. Give process managers a kill timeout over 5 seconds, such as PM2's `kill_timeout`, which defaults to 1.6 seconds.
  
  On Cloudflare, sites created from this release's templates already have the binding and the room exports, so they need only `coEditing: true`. For an existing site, also add the binding and the `exports` entry to `wrangler.jsonc`, as [Co-editing on Cloudflare](https://docs.emdashcms.com/deployment/cloudflare/#co-editing) shows:
  
  ```jsonc
  "durable_objects": { "bindings": [{ "name": "EMDASH_ROOMS", "class_name": "EmDashRoom" }] },
  "exports": { "EmDashRoom": { "type": "durable-object", "storage": "sqlite" } }
  ```
  
  A Worker that uses the `migrations` array, which can't be combined with `exports`, adds `{ "tag": "emdash-rooms", "new_sqlite_classes": ["EmDashRoom"] }` to it instead. Then re-export the room classes from the Worker entry point:
  
  ```ts
  import handler, {
  	createScheduledHandler,
  	EmDashRoom,
  	EmDashRoomSite,
  	PluginBridge,
  } from "@emdash-cms/cloudflare/worker";
  
  export { EmDashRoom, EmDashRoomSite, PluginBridge };
  
  export default {
  	...handler,
  	scheduled: createScheduledHandler(),
  } satisfies ExportedHandler;
  ```
  
  A Worker with its own `fetch` calls `handleRoomUpgrade(request, env)` first and returns its response when it isn't `null`. A site without the binding keeps single-editor mode.
  
  #### Changes for API clients and plugins
  
  These apply only on sites with co-editing on.
  
  - While people co-edit an entry, it has no edit lock: writes that got `409 ENTRY_LOCKED` land and merge into the editor. Writers that send `_rev` can get `409 CONFLICT` more often, because the room saves every few seconds, and MCP publish, unpublish, schedule and discard conflict while the room holds unsaved edits.
  - The lock route's `POST` deletes user locks while a room holds the entry, instead of granting one.
  - A room saves as one user, the actor, but a save can hold several people's edits. A hook that checks the actor's role before accepting content should check everyone in `editedBy`. In a room, `content:beforeSave` hooks get only the fields a save changed, as they do for visual-editor saves.
  - While a room is open, editor-draft requests skip the `baseRevision` check, and the editor refuses a plugin's patch only when a field it changes was edited after the capture.
  
  These apply on every site, with co-editing on or off:
  
  - `PUT /_emdash/api/content/{collection}/{id}` takes an optional `expected` object with the `bylines` and reference selections (`references`, every page of a field) that a change was based on, as a read returned them. `POST /_emdash/api/content/{collection}/{id}/terms/{taxonomy}` takes an optional `expected` list of term ids. When a stored list differs, nothing is written and the request fails with `409 LIST_CONFLICT`: read the entry again, apply the change to the list it holds now, and retry. Requests without `expected` work as before.
  - `POST /_emdash/api/content/{collection}/{id}/room` joins an entry's room. It needs a signed-in session rather than an API token, and answers `{ "mode": "single-editor" }` unless the site runs co-editing.
  - A migration adds the `_emdash_rooms` and `_emdash_room_updates` tables, which hold co-editing rooms. Site transfer never copies them.
  - `GET` and `POST /_emdash/api/content/{collection}/{id}/lock` responses include a `room` field, which is `true` only while a co-editing room holds the entry.

### Change 24

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch)  
Source: [#4555](https://github.com/emdash-cms/emdash/pull/4555)

Fixes Cloudflare Access logins without identity-provider groups, such as one-time PIN logins, failing when `roleMapping` is configured. These logins now receive `defaultRole` (30 if not configured).

### Change 25

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch), `emdash@1.5.0` (patch)  
Source: [#4582](https://github.com/emdash-cms/emdash/pull/4582)

Fixes `@emdash-cms/cloudflare` installing its own copy of `emdash` when the site has a different `emdash` version. The adapter now declares `emdash` as a peer dependency with its exact matching version, so a site always has a single `emdash`.
  
  Keep both packages on the same version and update them together:
  
  ```sh
  npm install emdash@latest @emdash-cms/cloudflare@latest
  ```
  
  A project with mismatched versions now fails `npm install` with an `ERESOLVE` error instead of installing a second copy. pnpm and Yarn print a peer dependency warning, and `astro build` and `astro dev` warn as before.

### Change 26

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch), `emdash@1.5.0` (patch)  
Source: [#4716](https://github.com/emdash-cms/emdash/pull/4716)

Fixes the preview path for Cloudflare Stream videos stuck at `0:00` in the Media Library detail panel. The panel uses Stream's hosted player instead of the browser's native HLS/DASH support. Stream preview URLs ending in `/watch` are converted to the embeddable `/iframe` URL. Media providers can supply an optional `playerUrl` for admin video previews; providers without one keep native video playback.
  
  If you use Astro's content security policy, allow the Stream player host in `frame-src` so the preview can load. EmDash's default admin policy already allows HTTPS frames.

### Change 27

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch)  
Source: [#3115](https://github.com/emdash-cms/emdash/pull/3115)

Fixes `emdash migrate` on D1 failing with no hint about how to select a database. When neither `--d1` nor `--wrangler-config` is given, the error now names both options and the binding the build expects, and says that a Wrangler config in the project root is not read unless it is named.

### Change 28

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch), `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4308](https://github.com/emdash-cms/emdash/pull/4308)

Updates `@cloudflare/kumo` to 2.15.0. These packages now require exactly `@cloudflare/kumo@2.15.0`, so sites and plugins that install Kumo themselves should upgrade to that version to match the admin's prebuilt styles. Update `emdash` and the Forms, Field Kit, AI Moderation and AI Search plugins together: their earlier releases require Kumo 2.6.0, and these plugin releases need an `emdash` release with this change. Updating only one side leaves Kumo 2.15 next to an admin built for 2.6.
  
  In the admin, Select menus now open below their field instead of over it, and text sized `text-base` or `text-lg` has a taller line (1.5), so labels and headings take slightly more height. Kumo's `DropdownMenu` now spaces item icons itself, so plugin admin pages should remove any margin classes such as `me-2` from the elements they pass as an item's `icon`.

### Change 29

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch), `emdash@1.5.0` (patch)  
Source: [#4668](https://github.com/emdash-cms/emdash/pull/4668)

Fixes `ctx.content.delete()` in sandboxed plugins, on Cloudflare and with `@emdash-cms/sandbox-workerd`, so it moves entries to Trash as the admin does. Sites with an `objectCache` no longer keep serving the trashed entry from the cache, and the entry's `updated_at` and `_rev` no longer change.

### Change 30

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch)  
Source: [#4712](https://github.com/emdash-cms/emdash/pull/4712)

Raises the default sandbox subrequest allowance from 10 to 30 per invocation, allowing plugins to make more settings, storage, and HTTP bridge calls before reaching the budget. On Cloudflare, 30 bridge calls is the maximum permitted by the platform's Worker-invocation cap. The Node.js workerd runner uses the same default value but does not enforce subrequest limits.
  
  CPU and wall-time limits are unchanged, and existing explicit `limits.subrequests` overrides still apply. No configuration changes are required.
  
  To retain the previous ceiling, supply a custom runner module through `emdash({ sandboxRunner: ... })`. Its exported `createSandboxRunner` factory must pass `limits: { subrequests: 10 }` in the `SandboxOptions` supplied to `CloudflareSandboxRunner` or `createSandboxRunner` from `@emdash-cms/cloudflare/sandbox`. These are runtime-only APIs; neither `sandbox()` nor `emdash()` accepts a direct `limits` option. See the [custom runner example](https://docs.emdashcms.com/deployment/plugin-sandbox/#custom-resource-limits).

### Change 31

Applies to: `@emdash-cms/cloudflare@1.5.0` (patch), `emdash@1.5.0` (patch)  
Source: [#4277](https://github.com/emdash-cms/emdash/pull/4277)

Fixes `ctx.kv` values disappearing when a plugin with the same ID moves between `plugins: []` and `sandboxed: []`. **This storage migration requires a coordinated upgrade; it cannot be deployed as a rolling upgrade.**
  
  Both sandbox runners share the in-process KV store. A database migration copies existing non-`settings:` sandbox values and revisions without overwriting in-process values, warns about conflicting plugin IDs and keys, and retains the original sandbox rows for recovery. Uninstalling a marketplace or registry plugin with data deletion removes its shared KV values and settings; failed-install rollback preserves existing data, including partial writes made by an installation hook before it fails. Plugin-test KV fixtures and inspection use the shared store; use the settings inspection API for `settings:` keys.
  
  #### What should I do?
  
  1. Back up the database.
  2. Stop all application instances and plugin jobs that write to it.
  3. Upgrade `emdash` and your sandbox runner together, then build the site without starting it.
  4. Run `pnpm emdash migrate` against the reviewed database target.
  5. Resolve conflicting KV copies before plugins can write again.
  6. Start or deploy the upgraded site.
  
  Do not rely on default `auto` migrations for this upgrade: they start plugins immediately after migrating, leaving no conflict-review window. Mixed package versions are not automatically rejected. See the [plugin upgrade guide](https://docs.emdashcms.com/plugins/upgrading-sites/#plugin-kv-storage-when-changing-execution-mode) for target selection, recovery queries, and rollback instructions. Downgrading packages alone hides post-upgrade KV writes; restoring the pre-upgrade database backup discards all site changes made since it was taken.

### Change 32

Applies to: `@emdash-cms/cloudflare@1.4.0` (patch)  
Source: [#4186](https://github.com/emdash-cms/emdash/pull/4186)

Fixes the Cloudflare image endpoint (`/_image` for EmDash media URLs) holding the R2 object read open after it answers with `304 Not Modified`, answers a `HEAD` request for a file it serves without transforming, or fails to transform an image.

### Change 33

Applies to: `@emdash-cms/cloudflare@1.4.0` (patch)  
Source: [#4281](https://github.com/emdash-cms/emdash/pull/4281)

Fixes sandboxed plugins with the `email:send` capability being unable to send mail on Cloudflare Workers. `ctx.email.send()` could reject with "Email is not configured" even though a host email provider was configured and the host's own emails were delivered.

### Change 34

Applies to: `@emdash-cms/cloudflare@1.4.0` (patch)  
Source: [#4278](https://github.com/emdash-cms/emdash/pull/4278)

Fixes `sandbox()` turning off sandboxed plugins in projects that have a `cloudflare.config.ts` (the config file used by `@astrojs/cloudflare` 15). When that file exists in the project root, `sandbox()` now selects the Worker Loader runner without reading any Wrangler config and without requiring `wrangler` to be installed. Add the binding with `LOADER: bindings.workerLoader()` under `worker.env`. If it is missing, EmDash logs a warning when the Worker starts instead of during the build.

### Change 35

Applies to: `@emdash-cms/cloudflare@1.4.0` (patch), `emdash@1.4.0` (patch)  
Source: [#4394](https://github.com/emdash-cms/emdash/pull/4394)

Fixes sandboxed plugin `ctx.taxonomies` mutations (`createTerm()`, `addEntryTerms()`, and `removeEntryTerms()`), `ctx.content.create()`, versioned content actions (`getVersioned()`, `publish()`, `unpublish()`, `schedule()`, `unschedule()`, `getTrashedVersioned()`, and `restore()`), and `ctx.comments.setStatus()` on Cloudflare when requests run across multiple Worker isolates. Content creation consistently uses runtime validation and hooks and preserves `translationOf` links instead of falling back to a plain database insert.
  
  Runner-created invocations without a content-create callback now receive `Content creation is not configured` rather than a database insert that bypasses runtime behavior. `createPluginTestHost()` supplies a database-backed callback with content-handler validation so transport-level tests can continue creating content and linked translations without starting the full EmDash runtime. It preserves the transport host's support for `data.slug` and `data.status`.
  
  Await these operation promises before returning from a plugin route or hook. Their RPC connection now lasts only for that invocation; unlike the previous loopback binding, it cannot support work that outlives the invocation.
  
  Publication after-hooks remain deferred. Same-entry actions attempted while an after-hook is running can return `CONTENT_ACTION_REENTRANT`; faster callback routing can expose this overlap in tests that assumed hooks had already finished. In runtime-host tests, call `await host.waitForDeferredTasks()` after an action before inspecting its after-hook effects or starting another action on the same entry. This method waits for queued deferred runtime work, including work those tasks enqueue; it does not run future scheduled tasks or wait for arbitrary unawaited plugin operations.

### Change 36

Applies to: `@emdash-cms/cloudflare@1.3.1` (patch)  
Source: [#4234](https://github.com/emdash-cms/emdash/pull/4234)

Fixes imports of `d1()`, `r2()`, `kvCache()`, and other config descriptors when `wrangler` is not installed. Wrangler is now an optional peer dependency and is only loaded when calling `sandbox()`. Projects using `sandbox()` must still install `wrangler`.

### Change 37

Applies to: `@emdash-cms/cloudflare@1.3.0` (patch)  
Source: [#3886](https://github.com/emdash-cms/emdash/pull/3886)

Fixes sandboxed plugins' `ctx.media.readBytes()` calls failing with "Media storage is not configured" under concurrent requests on Cloudflare Workers with an R2 `MEDIA` binding. Sites without that binding continue to use the existing storage callback fallback.
  
  Updates `createPluginRuntimeTestHost()` to store media fixtures and uploads in its local R2 binding, so plugins can read their bytes through the production bridge.

### Change 38

Applies to: `@emdash-cms/cloudflare@1.3.0` (patch)  
Source: [#4047](https://github.com/emdash-cms/emdash/pull/4047)

Fixes the Playground toolbar covering the end of site pages on narrow screens. Site pages now leave room below their last content, so footer links and buttons such as the theme switcher can be scrolled clear of the toolbar and clicked.

### Change 39

Applies to: `@emdash-cms/cloudflare@1.3.0` (patch), `emdash@1.3.0` (patch)  
Source: [#4053](https://github.com/emdash-cms/emdash/pull/4053)

Fixes the `defaultRole` and `roleMapping` hover text for external auth providers and Cloudflare Access, which called role 30 "Editor" and role 40 "Developer". Role 30 is Author and can publish its own content, and role 40 is Editor. Only the descriptions and examples changed, not how roles resolve.
  
  #### What should I do?
  
  If you set `defaultRole` or a `roleMapping` entry to `30` because the hover text said Editor, check that Author access is what you meant. Use `20` (Contributor) for people who should not publish. The Access `defaultRole` still defaults to `30`.

### Change 40

Applies to: `@emdash-cms/cloudflare@1.2.0` (minor), `emdash@1.2.0` (minor)  
Source: [#3875](https://github.com/emdash-cms/emdash/pull/3875)

Adds a `syncName` option to external auth providers such as Cloudflare Access. By default, EmDash still replaces a user's name with the provider's name on every authenticated request, so a name edited in the admin is restored on that user's next request. Set `syncName: false` to keep names edited in the admin; the provider's name is then used only when the user is first provisioned.
  
  ```js
  auth: access({
  	teamDomain: "myteam.cloudflareaccess.com",
  	syncName: false,
  }),
  ```

### Change 41

Applies to: `@emdash-cms/cloudflare@1.2.0` (patch), `emdash@1.2.0` (patch)  
Source: [#3828](https://github.com/emdash-cms/emdash/pull/3828)

Fixes videos served from `/_emdash/api/media/file/` not playing in Safari and on iOS, and not seeking past the buffered part in other browsers. With the local, S3, and R2 storage adapters, the media route answers `Range` requests with `206 Partial Content`, or `416 Range Not Satisfiable` for a range past the end of the file, and sends `Accept-Ranges: bytes`.
  
  Custom storage adapters can serve ranges by accepting the optional `options.range` argument to `download()` and setting `range` on the result, as described in [the storage interface docs](https://docs.emdashcms.com/deployment/storage/#byte-ranges). Adapters that ignore the argument still work: range requests to them receive the whole file, or `416` for a range past the end of the file.

### Change 42

Applies to: `@emdash-cms/cloudflare@1.2.0` (patch), `emdash@1.2.0` (patch)  
Source: [#3855](https://github.com/emdash-cms/emdash/pull/3855)

Adds `ETag` and `Last-Modified` validators to media file responses and `/image` transforms, and returns `304 Not Modified` when a browser's `If-None-Match` or `If-Modified-Since` precondition matches. This lets cached mutable media (images that can be replaced under the same storage key) be revalidated with a single header exchange instead of re-downloaded on every visit. Storage backends now report `lastModified` with downloads where available (local filesystem, S3-compatible, and R2). The short `public, max-age=0, must-revalidate` cache lifetime for images is unchanged, so replacements still appear immediately.

### Change 43

Applies to: `@emdash-cms/cloudflare@1.2.0` (patch), `emdash@1.2.0` (patch)  
Source: [#3776](https://github.com/emdash-cms/emdash/pull/3776)

Fixes plugin `ctx.storage.<collection>.getMany()` and `deleteMany()` failing on D1 with `too many SQL variables` when passed more than 98 ids. Both now accept any number of ids, in trusted and sandboxed plugins alike.

### Change 44

Applies to: `@emdash-cms/cloudflare@1.2.0` (patch), `emdash@1.2.0` (patch)  
Source: [#3681](https://github.com/emdash-cms/emdash/pull/3681)

Fixes stored cross-site scripting through the editor toolbar. EmDash inserted the toolbar before the first `</body>` in a response, but Astro leaves `<` and `>` unescaped in attribute values, so content such as an image's alt text could contain `</body>` and move the toolbar inside that attribute, turning the rest of the text into live markup. The editor toolbar, and the Cloudflare preview and playground toolbars, now go only before the closing body tag of a whole HTML document, never into server island or partial page responses.
  
  Before this fix:
  
  - Unless a site set `toolbar: false`, an Author's published content could run script for any signed-in Author, Editor, or Admin who viewed it, and a Contributor's draft could do the same to a signed-in Author, Editor, or Admin who previewed it.
  - With `toolbar: "client"`, published content could also run script for every visitor.
  - In preview Workers built with `createPreviewMiddleware`, published content could run script for anyone who opened a preview link, whatever the `toolbar` setting.

### Change 45

Applies to: `@emdash-cms/cloudflare@1.1.0` (patch)  
Source: [#3633](https://github.com/emdash-cms/emdash/pull/3633)

Fixes Kysely `numAffectedRows` on the Durable Object SQL database backend and the preview database: writes now report the number of changed table rows (SQLite `changes()`) instead of `rowsWritten`, which also counts index entries. This resolves false `stale` outcomes when fencing a collection for deletion with media-usage tracking enabled, and fixes any other `numAffectedRows` / `numUpdatedRows` comparisons against indexed tables.

### Change 46

Applies to: `@emdash-cms/cloudflare@1.0.1` (patch), `emdash@1.0.1` (patch)  
Source: [#3515](https://github.com/emdash-cms/emdash/pull/3515)

Releases EmDash 1.0. This release includes breaking changes, such as removing APIs deprecated during 0.x. Before upgrading from 0.42, read the [upgrade guide](https://docs.emdashcms.com/upgrade-to-v1/), which lists each change and how to migrate.
  
  From this release, breaking changes ship only in a new major version.

### Change 47

Applies to: `@emdash-cms/cloudflare@1.0.1` (patch), `emdash@1.0.1` (patch)  
Source: [#3518](https://github.com/emdash-cms/emdash/pull/3518)

Moves the subpaths that only EmDash itself loads under `emdash/internal/`, and the D1 and Hyperdrive migration executors under `@emdash-cms/cloudflare/internal/`. These paths are not public API: their exports can change or be removed in any release.
  
  Sites that use `emdash()` in `astro.config.mjs` need no changes. The integration, the database, cache and media adapter helpers, and the first-party Cloudflare, workerd sandbox and plugin-test packages all load the new paths automatically.
  
  The following subpaths are removed:
  
  | Removed subpath                                   | Now loaded from                                            |
  | ------------------------------------------------- | ---------------------------------------------------------- |
  | `emdash/routes/*`                                 | `emdash/internal/routes/*`                                 |
  | `emdash/middleware/auth`                          | `emdash/internal/middleware/auth`                          |
  | `emdash/middleware/redirect`                      | `emdash/internal/middleware/redirect`                      |
  | `emdash/middleware/request-context`               | `emdash/internal/middleware/request-context`               |
  | `emdash/middleware/setup`                         | `emdash/internal/middleware/setup`                         |
  | `emdash/middleware/media-usage-write-fence`       | `emdash/internal/middleware/media-usage-write-fence`       |
  | `emdash/image-endpoint`                           | `emdash/internal/image-endpoint`                           |
  | `emdash/media/local-runtime`                      | `emdash/internal/media/local-runtime`                      |
  | `emdash/object-cache/memory`                      | `emdash/internal/object-cache/memory`                      |
  | `emdash/db/sqlite-migrations`                     | `emdash/internal/db/sqlite-migrations`                     |
  | `emdash/db/libsql-migrations`                     | `emdash/internal/db/libsql-migrations`                     |
  | `emdash/db/postgres-migrations`                   | `emdash/internal/db/postgres-migrations`                   |
  | `emdash/database/migration-lock`                  | `emdash/internal/database/migration-lock`                  |
  | `emdash/database/pg-migration-lock`               | `emdash/internal/database/pg-migration-lock`               |
  | `emdash/plugins/host`                             | `emdash/internal/plugins/host`                             |
  | `emdash/plugins/http-wire`                        | `emdash/internal/plugins/http-wire`                        |
  | `emdash/plugins/adapt-sandbox-entry`              | `emdash/internal/plugins/adapt-sandbox-entry`              |
  | `emdash/plugin-test-runtime`                      | `emdash/internal/plugin-test-runtime`                      |
  | `emdash/testing/registry`                         | `emdash/internal/testing/registry`                         |
  | `@emdash-cms/cloudflare/db/d1-migrations`         | `@emdash-cms/cloudflare/internal/db/d1-migrations`         |
  | `@emdash-cms/cloudflare/db/hyperdrive-migrations` | `@emdash-cms/cloudflare/internal/db/hyperdrive-migrations` |
  
  #### What should I do?
  
  If your project or package imports one of the removed subpaths directly, replace the import with a public entrypoint:
  
  - To configure a database, object cache or media provider, use `sqlite()`, `libsql()` or `postgres()` from `emdash/db`, `memoryCache()` from `emdash/astro`, or `localMedia()` from `emdash/media`, instead of writing their entrypoints by hand.
  - To test a plugin, use `@emdash-cms/plugin-test` instead of `emdash/plugin-test-runtime`.
  - To run your own middleware before EmDash's, set the `middleware.outer` option of `emdash()`. The internal auth, setup, redirect and request-context middleware have no public replacement.
  
  Rebuild after upgrading. `emdash migrate` rejects a migration manifest written by an earlier EmDash version.

### Change 48

Applies to: `@emdash-cms/cloudflare@1.0.1` (patch)  
Source: [#3519](https://github.com/emdash-cms/emdash/pull/3519)

Removes the deprecated `cloudflareCache()` route-cache provider and its `@emdash-cms/cloudflare/cache` and `@emdash-cms/cloudflare/cache/config` entry points. Sites that still import `cloudflareCache` fail to build after upgrading.
  
  Switch to native Workers Caching with the Astro Cloudflare adapter's provider. The adapter enables Workers Cache in the generated deployment configuration when this provider is set:
  
  ```diff title="astro.config.mjs"
  - import { cloudflareCache } from "@emdash-cms/cloudflare";
  + import { cacheCloudflare } from "@astrojs/cloudflare/cache";
  
   export default defineConfig({
   	cache: {
  -		provider: cloudflareCache(),
  +		provider: cacheCloudflare(),
   	},
   });
  ```
  
  Invalidation moves to `cache.purge()` from `cloudflare:workers`, so the `CF_ZONE_ID` and `CF_CACHE_PURGE_TOKEN` secrets are no longer needed and can be deleted. The KV object cache (`kvCache()` and `@emdash-cms/cloudflare/cache/kv`) is unchanged.

### Change 49

Applies to: `@emdash-cms/cloudflare@1.0.1` (patch), `emdash@1.0.1` (patch)  
Source: [#3519](https://github.com/emdash-cms/emdash/pull/3519)

Adds a startup warning when an installed or configured plugin declares deprecated capability names such as `read:content`, `network:fetch` or `page:inject`. The warning appears once per plugin and lists each current replacement, for example `read:content → content:read`. The deprecated names keep working throughout 1.x. If a plugin you use triggers the warning, update it, or ask its author to publish a version that uses the current names.
  
  `aiSearch()` from `@emdash-cms/cloudflare` now declares `content:read`, so it no longer triggers the warning.

### Change 50

Applies to: `@emdash-cms/cloudflare@0.42.0` (minor)  
Source: [#3394](https://github.com/emdash-cms/emdash/pull/3394)

Adds the `bylines:read` plugin capability, which lets plugins read public byline profiles and the bylines credited on content entries through `ctx.bylines`.
  
  `ctx.bylines` provides `get()` and cursor-paginated `list()` for profiles, plus `getEntriesBylines()` for credits. `getEntriesBylines()` resolves up to 100 entries of one collection in a single call, so a search indexer or feed plugin can attach author names to a page of `ctx.content.list()` results:
  
  ```ts
  const page = await ctx.content.list("posts", { limit: 100 });
  const credits = await ctx.bylines.getEntriesBylines(
  	"posts",
  	page.items.map((entry) => entry.id),
  );
  ```
  
  Credits match what the site renders: the credits assigned in the editor, or the author's linked byline, marked `source: "inferred"`, when an entry has none. They resolve at the entry's own locale. Profiles omit the linked user account, guest flag, and byline custom field values.
  
  The capability is independent of `content:read` and `users:read`. It is available to native plugins and to sandboxed plugins on Cloudflare Worker Loader and Node.js workerd. Installation and update consent list it as a new permission.

### Change 51

Applies to: `@emdash-cms/cloudflare@0.42.0` (patch)  
Source: [#3335](https://github.com/emdash-cms/emdash/pull/3335)

Fixes sandboxed plugins on Cloudflare reporting that media storage is not configured when `ctx.media.readBytes()` reads an R2-backed media item.

### Change 52

Applies to: `@emdash-cms/cloudflare@0.40.0` (minor)  
Source: [#3333](https://github.com/emdash-cms/emdash/pull/3333)

Adds optional `cc` and `replyTo` fields to plugin email messages, including from sandboxed plugins:
  
  ```ts
  await ctx.email.send({ to, cc: ["team@example.com"], replyTo: visitorEmail, subject, text });
  ```
  
  `ctx.email.send()` throws when `cc` is not an array of strings or `replyTo` is not a string. `email:beforeSend`, `email:deliver`, and `email:afterSend` hooks receive both fields on `event.message`, and the development console provider prints them. The Cloudflare email provider delivers both, and a message's `replyTo` overrides the provider's configured `replyTo`. Custom `email:deliver` providers should pass `cc` and `replyTo` to their email service.

### Change 53

Applies to: `@emdash-cms/cloudflare@0.40.0` (patch)  
Source: [#3352](https://github.com/emdash-cms/emdash/pull/3352)

Fixes `emdash migrate` on Cloudflare D1 failing with `D1 response is too large` in `079_datetime_normalization`. The REST transport refused any response over 1 MiB, and a batch of fifty revisions with their bodies is several MiB on a site with real content. The default bound is now 64 MiB; `maxResponseBytes` still tightens it.

### Change 54

Applies to: `@emdash-cms/cloudflare@0.40.0` (patch)  
Source: [#3151](https://github.com/emdash-cms/emdash/pull/3151)

Fix `cloudflareEmail()` silently failing to reach `binding.send()` on some Astro Cloudflare builds, and make email delivery errors visible in runtime logs.
  
  - The provider now resolves `cloudflare:workers` `env` through a dedicated helper module (`cloudflare-email-env.ts`) so the Worker runtime evaluates it as a static import rather than a direct dynamic import of the built-in specifier. This avoids bundler/runtime paths where `import("cloudflare:workers")` inside the bundled Worker did not resolve.
  - `EmailPipeline.send()` now `console.error`s the provider and recipient before re-throwing a delivery error, so failures are not lost when callers (e.g. magic-link routes) intentionally swallow the error to avoid leaking whether an account exists.
  
  No configuration changes are required; existing `send_email` bindings continue to work.

### Change 55

Applies to: `@emdash-cms/cloudflare@0.40.0` (patch)  
Source: [#3346](https://github.com/emdash-cms/emdash/pull/3346)

Updates sandboxed plugin content writes to respect the site transfer write fence. While a site import is writing, or after a failed or cancelled import until it is abandoned, `ctx.content` create, update, and delete calls fail with `503 TRANSFER_IMPORT_IN_PROGRESS`. When the fence cannot be checked, they now fail with `TRANSFER_FENCE_CHECK_FAILED` instead of `MEDIA_USAGE_ACTIVATION_CHECK_FAILED`.

### Change 56

Applies to: `@emdash-cms/cloudflare@0.40.0` (patch)  
Source: [#3114](https://github.com/emdash-cms/emdash/pull/3114)

Fixes `ctx.kv.set()` and storage collection `put()` and `putMany()` writes for sandboxed plugins on Cloudflare. Overwrites retain creation timestamps, and unique constraint failures preserve existing records.

### Change 57

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3180](https://github.com/emdash-cms/emdash/pull/3180)

Adds binary-safe `ctx.http.fetch()` behavior to sandboxed plugins on Cloudflare Worker Loader and Node/workerd. Request and response bodies are buffered with an 8 MiB decoded limit, and the returned WHATWG `Response` preserves bytes, status text, headers, final URL, redirect state, and clones across both runners.
  
  Redirected requests follow Fetch method and body rules. The Node/workerd runner also applies the installed version's current network capability and host list immediately after a plugin update.
  
  #### Reading binary responses
  
  Read bytes from the buffered response with the standard Response API:
  
  ```ts
  const response = await ctx.http!.fetch("https://api.example.com/report");
  const bytes = new Uint8Array(await response.arrayBuffer());
  ```
  
  #### Testing external HTTP
  
  `createPluginRuntimeTestHost()` adds `http.respond()`, `http.requests()`, and `http.clear()` for deterministic production-bridge tests:
  
  ```ts
  await host.http.respond("https://api.example.com/report", new Response(new Uint8Array([0, 255])));
  await host.transport.invokeRoute("import-report");
  expect(host.http.requests()).toContainEqual(
  	expect.objectContaining({ url: "https://api.example.com/report" }),
  );
  ```

### Change 58

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3171](https://github.com/emdash-cms/emdash/pull/3171)

Adds capability-gated schema, translation, public URL, and content revision discovery for plugins.
  
  Declare `schema:read` to list collection and field definitions through `ctx.schema`. Existing `content:read` access can inspect safe content identity, discover locale siblings with `getTranslations()`, and resolve published routes with `getPublicUrl()`. Public URL resolution follows the site's collection pattern, locale routing, and trailing-slash policy and returns `null` for content without a public route.
  
  Revision snapshots require the separate `content:revisions:read` capability because retained history can contain field values that an administrator removed later. This capability implies ordinary `content:read` access. Installation and plugin updates show both new authorities for consent, and the native, Cloudflare Worker Loader, and Node.js workerd runtimes expose the same methods.

### Change 59

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3184](https://github.com/emdash-cms/emdash/pull/3184)

Adds capability-gated redirect access for sandboxed plugins. Declare `redirects:read` to list redirect rules with cursor pagination and read a rule with an opaque `_rev`. Declare `redirects:write` to create, update, and delete redirect rules; write access implies read access and installation consent states that the plugin can change where visitors are sent.
  
  Redirect mutations use EmDash's redirect validation and cache invalidation path. Writes are serialized across runtimes so duplicate-source and loop validation use a consistent rule graph. The expanded redirect schema remains compatible with writes from previous host processes during rolling deployments. Loop validation runs when a rule is created or its source or destination changes; enabled-only updates retain the host API's existing behavior. Updates and deletes require the latest `_rev`, reject concurrent changes with `CONFLICT`, and do not let plugins set the host-owned automatic redirect marker. The Cloudflare Worker Loader and Node.js workerd runners expose the same API, and `createPluginRuntimeTestHost()` includes redirect fixtures and inspection for production-boundary tests.

### Change 60

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3170](https://github.com/emdash-cms/emdash/pull/3170)

Adds `comments:read` and `comments:moderate` for sandboxed plugins. `ctx.comments` can get, count, and cursor-page through non-trashed comments, and can change a comment between `approved`, `pending`, and `spam` when the caller supplies the status it previously observed.
  
  `comments:read` exposes comment bodies, author names and email addresses, pseudonymous IP hashes, user agents, and moderation metadata. It does not expose the linked EmDash user-account ID. `comments:moderate` implies that read access, and installation or an update that requests either capability requires operator consent.
  
  Status changes use the core moderation path. A stale expected status rejects with `COMMENT_STATUS_CONFLICT`, and an overlapping transition can reject with `COMMENT_MODERATION_IN_PROGRESS`; a successful transition runs `comment:afterModerate` once with the calling plugin's origin and preserves approval notifications. Hard deletion and bulk status replacement are not included.

### Change 61

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3172](https://github.com/emdash-cms/emdash/pull/3172)

Adds separate sandboxed-plugin capabilities for reading media bytes and editing media metadata.
  
  Declare `media:bytes:read` to use `ctx.media.readBytes()`. Reads are available only for ready media, default to a 10 MiB limit, enforce the caller's limit while consuming the storage stream, and cannot request more than 16 MiB. The result includes the content hash; ordinary `media:read` metadata excludes content hashes, storage keys, and author identity.
  
  Ready-media metadata URLs use an authenticated media ID route. Authenticated callers with the `media:read` permission can fetch the asset without receiving its storage key; logged-out requests are rejected before the route queries media.
  
  Declare `media:metadata:write` to use `ctx.media.updateMetadata()` for alt text, captions, and focal points. This capability cannot upload, replace, move, or delete media. It does not imply `media:read` or `media:bytes:read`.
  
  `@emdash-cms/plugin-test` also provides binary media fixtures and inspection through the runtime-backed host so plugin tests can exercise the production Worker Loader bridge.

### Change 62

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3173](https://github.com/emdash-cms/emdash/pull/3173)

Adds `ctx.settings` for plugin configuration and encrypts fields declared as `type: "secret"` before writing them to the database. Native plugins, Cloudflare Worker Loader plugins, and Node/workerd plugins share the same versioned AES-GCM envelope and plugin-scoped API. `@emdash-cms/plugin-test` can update generated settings through the runtime host and inspect their raw persisted envelope.
  
  Set `EMDASH_ENCRYPTION_KEY` in the runtime process environment before saving secret settings. A standalone Node server does not load `.env` automatically. To rotate the key, place the new key first in a comma-separated list and retain old keys until every plugin secret has been saved again. EmDash does not currently report which key IDs remain in use, so track each resaved credential and verify its integration before removing an old key. Restores need both the database and every encryption key referenced by its stored envelopes.
  
  Cloudflare sites using `nodejs_compat` with a compatibility date before `2025-04-01` must also add `nodejs_compat_populate_process_env` before saving secrets through the generated admin form. Cloudflare enables that behavior by default for later compatibility dates.
  
  Existing plaintext secrets remain readable and are encrypted when saved again. The `ctx.kv.get("settings:<key>")` compatibility alias remains available throughout the EmDash 0.x release line; new plugin code should use `ctx.settings.get("<key>")`.
  
  Only fields declared as `type: "secret"` in `admin.settingsSchema` use this encryption path. Arbitrary plugin KV and state values are unchanged; credentials stored by the bundled AT Protocol and webhook notifier plugins are not migrated by this release.

### Change 63

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3194](https://github.com/emdash-cms/emdash/pull/3194)

Adds separately consented publication and restore actions to native and sandboxed plugin contexts.
  
  Plugins with `content:publish` can read an entry with an opaque revision and publish, unpublish, schedule, or unschedule it through the same runtime behavior as REST and MCP. Each mutation requires the revision returned by the read or preceding action, and a plugin cannot recursively run the same action for the same entry. The capability implies `content:read` but not `content:write`.
  
  Plugins with `content:restore` can read and restore trashed entries without receiving ordinary content-read or write authority. Restore is revision-fenced and returns the next revision. Existing plugin installations receive neither capability unless a new version declares it and the administrator approves the expanded access.

### Change 64

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3185](https://github.com/emdash-cms/emdash/pull/3185)

Adds `hooks.content-policy:register` for sandboxed and native plugins that need to inspect and reject publication, scheduling, or unpublication without receiving content read, write, or publication-action access.
  
  Policy plugins can register `content:beforePublish`, `content:beforeSchedule`, and `content:beforeUnpublish`. Each event identifies the API, MCP, visual editor, plugin, scheduler, or system origin and includes the authenticated actor when one exists. Return `{ cancel: true, reason }` to reject the action with a stable error code. EmDash validates the reason as 1–500 plain-text characters. For allowed actions, the revision read before policy evaluation becomes the mutation precondition.
  
  Scheduled content runs `content:beforePublish` again when it becomes due. A policy rejection unschedules the entry, lists its public-safe reason and entry link on the dashboard, and avoids retrying the same permanent rejection on every scheduler tick. Successful rescheduling, publication, or deletion clears the record; administrators can dismiss stale records. `@emdash-cms/plugin-test` exposes stored scheduler rejections through `inspect.scheduledPolicyRejections()`.

### Change 65

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3190](https://github.com/emdash-cms/emdash/pull/3190)

Adds declared request and raw response contracts for sandboxed plugin routes across the native,
  Cloudflare Worker Loader, and Node/workerd runtimes.
  
  Use `methods` to have the host reject other HTTP methods with `405 Method Not Allowed`. Use
  `request.body` with `json`, `text`, `bytes`, `form-data`, or `none` for bounded buffered parsing, and
  list the safe request headers the handler needs. Undeclared routes retain their existing
  method-agnostic JSON and query-string behavior.
  
  Routes with `response: "raw"` return `pluginResponse()` with an unwrapped text or byte body, status,
  and allowlisted representation, download, or redirect headers. Raw responses are limited to 8 MiB.
  The host removes all other plugin-supplied headers, applies the route's cache and browser security
  policy, and rejects active same-origin content types.
  
  `pluginRoute()` infers a sandboxed handler's input from its declared body mode.
  `definePluginRoute()` provides the equivalent inference for trusted native routes.
  `createPluginRuntimeTestHost()` accepts `rawBody` for testing the production request parser with
  text, bytes, URL-encoded data, and multipart form data.

### Change 66

Applies to: `@emdash-cms/cloudflare@0.39.0` (minor)  
Source: [#3169](https://github.com/emdash-cms/emdash/pull/3169)

Adds the `taxonomies:write` sandboxed-plugin capability for creating taxonomy terms and adding or removing term assignments through `ctx.taxonomies`.
  
  Assignment methods accept term row IDs or translation-group IDs and apply idempotent deltas, so they do not replace existing assignments and concurrent additions are preserved. EmDash validates collection attachment, entry existence, term ownership, configured locales, translation identity, and hierarchy before changing taxonomy state. Sandboxed `createTerm()` rejects `parentId` for a non-hierarchical taxonomy instead of ignoring it. The capability implies `taxonomies:read` and requires renewed consent when an installed plugin first declares it.
  
  Existing REST and MCP term mutations also reject creating or updating a term with a parent in a non-hierarchical taxonomy. Callers that assign parents must mark the taxonomy as hierarchical before creating or reparenting terms.
  
  This release includes migration `082_taxonomy_translation_locale_unique`, which enforces one term per translation group and locale. If an existing database contains duplicate rows, the migration preserves them as independent term groups and copies their assignments before adding the unique index. It can restart safely after any completed statement.
  
  `@emdash-cms/plugin-test` adds taxonomy fixtures and an assignment inspector for production-boundary tests. Taxonomy definition management, assignment replacement, term updates, and term deletion remain unavailable to sandboxed plugins.

### Change 67

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch), `emdash@0.39.0` (patch)  
Source: [#3272](https://github.com/emdash-cms/emdash/pull/3272)

Fixes revision restore on Cloudflare D1 so the restored content and its audit revision commit atomically. If either write fails, the entry and its revision history remain unchanged.

### Change 68

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3164](https://github.com/emdash-cms/emdash/pull/3164)

Fixes concurrent core migrations on Cloudflare D1 failing partway with errors such as `table "_plugin_storage" already exists`. `emdash migrate` and runtime migrations in `auto` mode take a migration lock in the D1 database. A second run waits up to 10 seconds: it succeeds without applying anything if the first run finishes in that time, and otherwise fails without applying migrations.
  
  A run that stops before releasing the lock leaves it held, because it may have stopped partway through a migration. This happens when a CI job is cancelled during `emdash migrate`, when a Worker in `auto` mode stops during a runtime migration, or when a development server is stopped while it applies migrations. Until the lock is released, pending migrations do not run and a D1 site in `auto` mode fails to initialize EmDash. Once the lock is older than a minute, migration runs fail at once with the lock's time and id, and the runtime retries after its migration-failure backoff.
  
  Adds `emdash migrate --release-lock <id>` to release such a lock. `emdash migrate --status` reports the lock and its id. After confirming that no migration is running, release the lock with that id:
  
  ```sh
  pnpm emdash migrate --release-lock 1788264000000
  ```
  
  Releasing the lock of a remote D1 database needs a build manifest and an API token with D1 Edit permission. A lock in the local D1 database of a development server is released with Wrangler. See [Release a stuck migration lock](https://docs.emdashcms.com/deployment/core-migrations/#release-a-stuck-migration-lock) for both procedures.

### Change 69

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3095](https://github.com/emdash-cms/emdash/pull/3095)

Fixes `emdash migrate --d1 <name>` failing for every database name with "Cloudflare D1 database list total_pages is invalid". The D1 list endpoint does not return `total_pages`, so the page count is now derived from `total_count` and `per_page` when it is absent. A preview database whose name only contains the requested name (the `name` filter matches substrings) no longer fails the lookup either.

### Change 70

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3244](https://github.com/emdash-cms/emdash/pull/3244)

Fixes playground retries reusing a partially initialized database after setup fails, which could make every retry return another 500 error. Trying again now discards the incomplete session and creates a fresh playground database.

### Change 71

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3052](https://github.com/emdash-cms/emdash/pull/3052)

Fixes sandboxed `ctx.content.create()` accepting `author_id` and `primary_byline_id` from plugin data on Cloudflare and Workerd. Those values are ignored during creation, and sandboxed reads omit the raw `primary_byline_id` field from `item.data`.

### Change 72

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3176](https://github.com/emdash-cms/emdash/pull/3176)

Fixes `cloudflareImages()` and `cloudflareStream()` so their `*EnvVar` options (`accountIdEnvVar`, `accountHashEnvVar`, `apiTokenEnvVar`) read `process.env` on the Node adapter. Previously they only checked Cloudflare Workers bindings, so a Node-hosted site with credentials exported as environment variables failed with a "Missing ..." error even though the variable was set. A Cloudflare Workers binding of the same name still takes precedence when one exists.

### Change 73

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3152](https://github.com/emdash-cms/emdash/pull/3152)

Fixes standard sandboxed plugins so lifecycle, content, media, comment, email, cron, and page metadata hooks run through the same ordered, capability-gated host pipeline as trusted plugins on Cloudflare Workers and Node.js.
  
  Sandbox contexts now expose canonical capabilities, database-backed `ctx.cron`, complete content metadata and filtering, and a real `Response` shape from `ctx.http.fetch()`. Cloudflare response bodies still cross the bridge as text. Admin-managed settings now share the `ctx.kv` settings namespace, lifecycle hooks run once at the correct install/enable boundary, and uninstall cleanup runs before plugin data or bundles are removed.
  
  Plugin builds also preserve hook, route permission and cache, MCP, settings, and field-widget metadata in registry bundles and npm descriptors.

### Change 74

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch), `emdash@0.39.0` (patch)  
Source: [#3199](https://github.com/emdash-cms/emdash/pull/3199)

Adds `emdash/plugins/host` as a narrow runtime entry for platform sandbox adapters. The Cloudflare Worker loads scheduled maintenance and sandbox bridge dependencies when those capabilities first run, reducing startup CPU while preserving existing Worker exports and behavior.

### Change 75

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3162](https://github.com/emdash-cms/emdash/pull/3162)

Adds `createPluginRuntimeTestHost()` for sandboxed plugin tests that must exercise EmDash orchestration instead of invoking an isolate directly. The host separates direct transport calls, fixtures, production actions, observable-state inspectors, scheduled time control, cold restart, and disposal.
  
  Runtime actions cover the shipped content lifecycle, plugin activation and deactivation, media upload, public comment submission, comment moderation, plugin-route policy, and scheduled task execution. The controlled scheduler clock applies to cron tasks and scheduled publishing. `restart()` retains D1, plugin storage, media storage, and plugin state while replacing runtime and isolate memory. The host captures delivered email for assertions.
  
  `createPluginTestHost()` and its top-level `invokeHook()` and `invokeRoute()` methods remain compatible for fast transport-level tests. `emdashPluginTest()` supplies the runtime modules required by the documented Vitest configuration. Generated plugin projects continue to use Worker Loader by default and describe Node/workerd parity as an opt-in test for runner-sensitive behavior.

### Change 76

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3174](https://github.com/emdash-cms/emdash/pull/3174)

Adds structured Block Kit navigation and host-attested administrator locale context for sandboxed plugin pages and dashboard widgets.
  
  Plugins can return `link` elements that target saved content, another page declared by the same plugin, generated plugin settings, or an external HTTP, HTTPS, or `mailto:` URL. EmDash constructs internal admin URLs and opens external links with `noopener noreferrer`. Links never dispatch block actions and cannot appear as form fields.
  
  Block Kit route handlers receive `routeCtx.ui` with the validated surface, administrator locale, and text direction. The host validates every sandboxed page and widget response before rendering it, rejects undeclared plugin-page targets and active URL protocols, and permits external images only over HTTPS to hosts declared in `allowedHosts` under `network:request` consent or under `network:request:unrestricted` consent. Responses are limited to 256 KiB, 20 levels, 2,000 nodes, 1,000 items per array, and 64 KiB per string.
  
  `createPluginRuntimeTestHost()` adds `admin.loadPage()`, `loadWidget()`, `act()`, and `submit()` helpers that exercise the private production route, Worker Loader isolate, host UI context, and response validation.
  
  This is a breaking security tightening for sandboxed plugins that return an external Block Kit image without matching network authority. EmDash rejects the complete page or widget response instead of allowing the administrator's browser to contact an unapproved host.
  
  #### What should I do?
  
  If a plugin returns external Block Kit images, add `network:request` and every image hostname to `allowedHosts`, or add `network:request:unrestricted` when the plugin genuinely requires any hostname. Publish a plugin update so administrators can review and approve the expanded authority. Root-relative images need no manifest change.

### Change 77

Applies to: `@emdash-cms/cloudflare@0.39.0` (patch)  
Source: [#3182](https://github.com/emdash-cms/emdash/pull/3182)

Adds translation-aware sandboxed plugin content creation through `ctx.content.create(collection, data, { locale, translationOf })`.
  
  The source must be an active entry in the same collection. The new entry joins its translation group, inherits its byline credits and taxonomy assignments, and takes non-translatable field values from the source. Content validation and save hooks run in both the Cloudflare Worker Loader and Node/workerd runners. Save-hook-originated creates do not re-enter save hooks, and the creating plugin's own `content:afterSave` hook is not re-entered.
  
  Each translation group permits one active entry per locale. Duplicate locale creates return `CONFLICT`, missing sources return `NOT_FOUND`, invalid or unconfigured locales return `VALIDATION_ERROR`, and save hooks can return `SAVE_REJECTED`.

### Change 78

Applies to: `@emdash-cms/cloudflare@0.38.0` (minor)  
Source: [#3105](https://github.com/emdash-cms/emdash/pull/3105)

Fixes scheduled publishing cache invalidation so newly published content is served after the scheduled task completes.
  
  This release requires stable Astro 6.0.0 or later. Astro 6 prereleases no longer satisfy the package's peer dependency range.
  
  #### What should I do?
  
  Upgrade Astro to version 6.0.0 or later before updating `@emdash-cms/cloudflare` if the site still uses an Astro 6 prerelease.

### Change 79

Applies to: `@emdash-cms/cloudflare@0.38.0` (minor)  
Source: [#2980](https://github.com/emdash-cms/emdash/pull/2980)

Adds `getVersioned`, `compareAndSet` and `compareAndDelete` to plugin storage collections and `ctx.kv`. Native and sandboxed plugins can create an absent key or condition a replacement or deletion on the revision they read, preventing concurrent requests from silently overwriting each other.
  
  Pass an explicit `null` revision to create only when absent. A successful replacement returns its new revision; a conflict returns `{ applied: false }`. Invalid input, permission failures and database failures reject the promise. Atomicity applies to one key, so changes spanning multiple records still require an application-level protocol.
  
  Update core and the sandbox adapter together and apply the host database migrations before using the methods. The migration initializes existing records without a backfill. Stored values are preserved, and existing unconditional writes continue to work while invalidating old revisions. Conditional keys are limited to 1,024 JavaScript string characters and values to 1 MiB of UTF-8 JSON.

### Change 80

Applies to: `@emdash-cms/cloudflare@0.38.0` (patch), `emdash@0.38.0` (patch)  
Source: [#3065](https://github.com/emdash-cms/emdash/pull/3065)

Fixes Cloudflare binding failures during runtime startup returning `NOT_CONFIGURED` from EmDash API routes. Missing D1, R2, KV, Durable Object, and Hyperdrive bindings now return `BINDING_NOT_FOUND` with the binding-specific setup message. Invalid KV and Hyperdrive binding configuration returns `CONFIGURATION_ERROR`.

### Change 81

Applies to: `@emdash-cms/cloudflare@0.38.0` (patch)  
Source: [#2169](https://github.com/emdash-cms/emdash/pull/2169)

Adds `ctx.storage.<collection>.updateIf(id, { where, set?, delta? })` for atomic conditional updates to existing plugin documents. Use `where` to check stored fields, `set` to replace field values, and `delta` to increment or decrement integer counters. The method returns `{ applied: true, data }` with the updated document, or `{ applied: false }` when the document is absent or the condition fails. It never inserts a document.
  
  Malformed update arguments reject without writing. Deltas require safe integer operands and results; missing or `null` counters start at `0`. Invalid stored counters, overflow, and non-object documents return `{ applied: false }` without changing any fields.
  
  Available to native plugins and sandboxed plugins on Cloudflare and Workerd, with SQLite, D1, and PostgreSQL support. PostgreSQL serialization failures and deadlocks expose `code: "STORAGE_SERIALIZATION_FAILURE"` and `retryable: true`, including across sandbox transports. Retry standalone calls with bounded backoff, or restart the entire explicit transaction.

### Change 82

Applies to: `@emdash-cms/cloudflare@0.38.0` (patch)  
Source: [#2351](https://github.com/emdash-cms/emdash/pull/2351)

New Cloudflare projects leave the paid-plan Worker Loader binding disabled so they can deploy on the Workers free plan. Enable sandboxed plugins in the scaffold prompt or with `--sandboxed-plugins`.
  
  The Cloudflare `sandbox()` helper now selects the runner from the `LOADER` binding in `wrangler.jsonc`, including the named environment selected with `CLOUDFLARE_ENV`. Without it, config-based sandboxed plugins do not load and marketplace or registry installs return `SANDBOX_NOT_AVAILABLE`, while browsing remains available.

### Change 83

Applies to: `@emdash-cms/cloudflare@0.38.0` (patch)  
Source: [#3041](https://github.com/emdash-cms/emdash/pull/3041)

Adds the cause to the `SANDBOX_NOT_AVAILABLE` error and to the "Plugin sandbox is configured but not available on this platform" startup warning when a configured sandbox runner cannot run plugins. On Cloudflare Workers the message names the missing `worker_loaders` binding or `PluginBridge` export; on Node.js it says that the `workerd` binary did not run.
  
  Sandbox runners report the cause through a new optional `unavailableReason()` method on `SandboxRunner`. Runners without it keep the previous messages.

### Change 84

Applies to: `@emdash-cms/cloudflare@0.37.0` (patch), `emdash@0.37.0` (minor)  
Source: [#2861](https://github.com/emdash-cms/emdash/pull/2861)

Adds cropping for JPEG, PNG, and WebP images stored by EmDash on local disk, Cloudflare R2, or S3-compatible storage.

  Move and resize a rule-of-thirds crop frame with corner handles for fixed ratios and eight handles for Freeform. Choose the original ratio, Freeform, or a common aspect ratio. **Create cropped copy** creates a separate media item with any ratio and names it for the selected ratio or output dimensions. **Replace original** uses the original ratio and replaces the existing item under the same ID and URL, so every reference uses the cropped image without rewriting or republishing content. Local media and responsive renditions revalidate their stable URLs so sites load the replacement instead of keeping a stale cached image. The original bytes and crop history are not retained.

### Change 85

Applies to: `@emdash-cms/cloudflare@0.37.0` (patch)  
Source: [#2756](https://github.com/emdash-cms/emdash/pull/2756)

Fixes deployment-managed D1 migrations failing on a completely empty database before Kysely can create its migration tables. Migration status now reports empty history without writing, and apply can initialize and run the pending migrations.

### Change 86

Applies to: `@emdash-cms/cloudflare@0.37.0` (patch)  
Source: [#2932](https://github.com/emdash-cms/emdash/pull/2932)

Updates the Playground setup stepper to use slower completion transitions: 900 ms for checkmarks and color changes, 750 ms for connector fills, and a 300 ms handoff to the next step. Progress remains timer-based.

### Change 87

Applies to: `@emdash-cms/cloudflare@0.36.0` (minor), `emdash@0.36.0` (minor)  
Source: [#2538](https://github.com/emdash-cms/emdash/pull/2538)

Removes scheduled media usage recovery. Media usage tracking now advances only while an administrator keeps its settings page visible. This breaks Cloudflare deployments that configure `mediaUsageCron` and Node.js integrations that provide a custom `CronScheduler`.

  #### What should I do?

  On Cloudflare, remove the dedicated media usage Cron Trigger and the `mediaUsageCron` option. Keep the general Cron Trigger unchanged; no replacement trigger is required.

  If you provide a custom Node.js scheduler, remove `setMediaUsageMaintenance()`. A custom `CronScheduler` now implements only `start()`, `stop()`, `reschedule()`, and `setSystemCleanup()`.

  Keep **Settings → Media usage tracking** open until it shows **Ready**. If the page closes, return to continue from saved progress.

### Change 88

Applies to: `@emdash-cms/cloudflare@0.36.0` (patch)  
Source: [#2802](https://github.com/emdash-cms/emdash/pull/2802)

Fixes new Playground sessions so the seven demo images appear in the Media Library and remain protected from upload and delete operations.

### Change 89

Applies to: `@emdash-cms/cloudflare@0.36.0` (patch)  
Source: [#2759](https://github.com/emdash-cms/emdash/pull/2759)

Fixes the Playground setup screen with a left-aligned animated stepper and stable status width, preventing layout shifts before the admin opens.

### Change 90

Applies to: `@emdash-cms/cloudflare@0.36.0` (patch), `emdash@0.36.0` (minor)  
Source: [#2802](https://github.com/emdash-cms/emdash/pull/2802)

Adds `handleMediaUsageActivationAdvance`, `handleMediaUsageProgress`, and `handleMediaUsageRepair` to the `emdash` package root so integrations can activate Media Usage, rebuild usage data, and check when indexing is ready. Playground sessions use these handlers so `Used in` results are ready when the admin opens.

### Change 91

Applies to: `@emdash-cms/cloudflare@0.36.0` (patch), `emdash@0.36.0` (patch)  
Source: [#2463](https://github.com/emdash-cms/emdash/pull/2463)

Fixes media previews for streaming providers such as Cloudflare Stream. Video from these providers now shows its poster thumbnail in the media library grid and list, plays in the detail panel instead of stalling at 0:00, and reports the file size the provider supplies. Also exports `Media` from `emdash/ui`, so frontends can render provider-backed video and audio that `Image` cannot.

### Change 92

Applies to: `@emdash-cms/plugin-forms@0.2.16` (patch)  
Source: [#5295](https://github.com/emdash-cms/emdash/pull/5295)

Fixes form submission CSV exports so a value containing a carriage return is quoted and stays in one cell.

### Change 93

Applies to: `@emdash-cms/plugin-forms@0.2.16` (patch)  
Source: [#5246](https://github.com/emdash-cms/emdash/pull/5246)

Fixes radio and checkbox-group fields having no accessible name. The field label now renders as the group's `<legend>` inside the `<fieldset>` (still with the `ec-form-label` class) instead of a `<label>` that pointed at an element that does not exist, so screen readers announce the question together with its options. If your site styles forms with its own CSS, check any selectors that target `label.ec-form-label` or expect the label before the fieldset.

### Change 94

Applies to: `@emdash-cms/plugin-forms@0.2.16` (patch)  
Source: [#4419](https://github.com/emdash-cms/emdash/pull/4419)

Fixes two saves of the same form undoing each other's changes. A form update now leaves any field it does not send unchanged, instead of writing back the value it read at the start of the request. Saving a form in the editor no longer sets a form that was just paused from the forms list back to active, and pausing a form no longer reverts edits saved in the editor at the same moment.

### Change 95

Applies to: `@emdash-cms/plugin-forms@0.2.16` (patch)  
Source: [#5295](https://github.com/emdash-cms/emdash/pull/5295)

Fixes form file fields with an `accept` list allowing files whose declared content type is not in the list. An extension entry such as `.png` now matches only when the file name has that extension and the content type is the matching type, such as `image/png`, so `photo.png` sent as `image/jpeg` is rejected.

### Change 96

Applies to: `@emdash-cms/plugin-forms@0.2.15` (patch)  
Source: [#5127](https://github.com/emdash-cms/emdash/pull/5127)

Fixes form changes and submission counts overwriting each other. Recording a submission, deleting one and the retention cleanup now write only the form's submission counters, so a form paused, edited or deleted while a submission is being processed stays that way. Saving a form now writes only the fields it edits, so it no longer resets the submission count, and it returns not found instead of recreating a form that was deleted while the save was in progress. The submission count is recalculated from the stored submissions each time, which also corrects a count that was already wrong. The plugin now requires `emdash` 0.38.0 or later.

### Change 97

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4521](https://github.com/emdash-cms/emdash/pull/4521)

Fixes the Recent Submissions widget and Submissions page opening on a newer, empty form when another form has received submissions. Both now select the form with the latest submission, skipping forms with no remaining submissions.

### Change 98

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4488](https://github.com/emdash-cms/emdash/pull/4488)

Fixes a form saving its fields to session storage again after a successful submission had cleared them, when the visitor submitted within half a second of typing. The next page in that tab that showed the form restored those stale values.

### Change 99

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4466](https://github.com/emdash-cms/emdash/pull/4466)

Adds the missing form editor controls for daily digests, autoresponder emails, webhooks, field conditions, placeholders, help text, and default values. These existing options can now be viewed and changed in the admin instead of through the API. To disable a saved autoresponder through the update API, send `settings.autoresponder: null`.
  
  The editor now uses `@lingui/react` as a peer dependency for translations. On older EmDash hosts that do not share the admin's Lingui context, the new controls fall back to English.
  
  Fixes public form conditions controlled by a single checkbox or radio so unchecked controls count as empty. Dependents using "Is empty" now appear when the controller is unchecked, allowing required fields to be completed before submission. Placeholder and default-value inputs are only shown for field types that support them; file fields and checkbox groups are not offered as new condition controllers.

### Change 100

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4544](https://github.com/emdash-cms/emdash/pull/4544)

Fixes the Required checkbox on each field in the form editor sitting higher than the Type and Width dropdowns beside it. It now lines up with the dropdowns.

### Change 101

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4489](https://github.com/emdash-cms/emdash/pull/4489)

Fixes screen readers announcing an English "required" on forms in other languages. The required asterisk is now hidden from assistive technology, which already announces required fields from the input itself in the reader's language.

### Change 102

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4762](https://github.com/emdash-cms/emdash/pull/4762)

Fixes the Forms Submissions page showing Editors controls that return permission errors. Star, status, delete, and CSV/JSON export controls now appear only for administrators; Editors can still view submissions, filter them, and open their details.

### Change 103

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4505](https://github.com/emdash-cms/emdash/pull/4505)

Fixes the autoresponder and the notification Reply-To using a form's first email field even when it is optional. On a form with an optional business address before the submitter's own, the confirmation went to the business address, or nowhere when that field was left empty. They now use the first required email field that has a value, then any filled email field.

### Change 104

Applies to: `@emdash-cms/plugin-forms@0.2.13` (patch)  
Source: [#4552](https://github.com/emdash-cms/emdash/pull/4552)

Fixes telephone fields rejecting numbers that start with a parenthesized area code, such as `(555) 123-4567` or `(11) 90000-0000`.

### Change 105

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#4377](https://github.com/emdash-cms/emdash/pull/4377)

Fixes embedded forms resetting custom submit button labels to "Submit" after successful or failed submissions.

### Change 106

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#3373](https://github.com/emdash-cms/emdash/pull/3373)

Editors can now view forms and all their submissions instead of seeing "Failed to load forms" or "No forms yet". The webhook URL stays hidden from them, and changing or deleting forms and submissions, and the export, stay admin-only. When a role still cannot read forms, the pages and the Recent Submissions widget now say so, and a write action that returns 403 shows a permission message instead of doing nothing.

### Change 107

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#4294](https://github.com/emdash-cms/emdash/pull/4294)

Hides submitters' IP addresses, user agents and referers from Editors. The `submissions/list` and `submissions/get` routes now return them to Admins only; the admin UI never showed them.

### Change 108

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#4144](https://github.com/emdash-cms/emdash/pull/4144)

Fixes form notification emails so that replying to one reaches the person who submitted the form. Instant notifications now set Reply-To to the address entered in the form's email field; before, a reply went to the site's sender address. The daily digest is unchanged. Reply-To is only set when the address is a plain, valid email: forms without an email field, submissions that leave it empty, or addresses like `"Name"<someone@example.com>` send notifications without a Reply-To, as before. On sites that set `replyTo` on the Cloudflare email provider, replies to these notifications now go to the visitor instead of that address. The site's email provider plugin must deliver `replyTo` (see the `email:deliver` hook).

### Change 109

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#4345](https://github.com/emdash-cms/emdash/pull/4345)

Fixes required select fields without a default value preselecting their first option, so visitors must now pick an option before the form submits. The empty first option shows the field's `placeholder` when one is set.

### Change 110

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#4295](https://github.com/emdash-cms/emdash/pull/4295)

Fixes the Submissions page sometimes showing the submissions or load error of an earlier selection after switching forms or the status filter while the list was still loading. The Recent Submissions widget now says "Failed to load submissions" when the submissions request fails with a network error.

### Change 111

Applies to: `@emdash-cms/plugin-forms@0.2.12` (patch)  
Source: [#4078](https://github.com/emdash-cms/emdash/pull/4078)

Fixes the `FormEmbed` textarea so it starts empty instead of containing indentation from the component source. Previously the caret began on a second line, an untouched `required` textarea passed the browser's validation, and the stray whitespace also surrounded a configured default value and returned after a successful submit reset the form.

### Change 112

Applies to: `@emdash-cms/plugin-forms@0.2.11` (patch)  
Source: [#4249](https://github.com/emdash-cms/emdash/pull/4249)

Fixes conditional form fields remaining visible when their condition is false on sites using the forms plugin's default stylesheet.

### Change 113

Applies to: `@emdash-cms/plugin-forms@0.2.11` (patch)  
Source: [#4247](https://github.com/emdash-cms/emdash/pull/4247)

Fixes single `checkbox` fields so the input keeps its intrinsic width and sits next to its label, instead of stretching to full width and pushing the label away.

### Change 114

Applies to: `@emdash-cms/plugin-forms@0.2.11` (patch)  
Source: [#4248](https://github.com/emdash-cms/emdash/pull/4248)

Fixes single checkbox fields so a checked box is stored as `true` when the default submitted value is `"1"`. Required checkbox fields that are not checked are still rejected during validation.

### Change 115

Applies to: `@emdash-cms/plugin-forms@0.2.10` (patch)  
Source: [#3979](https://github.com/emdash-cms/emdash/pull/3979)

Fixes the daily digest. Creating a form with the digest on, or turning it on for an existing form, failed with an "Invalid task name" error, and a form created that way was saved with the digest on but never sent one. The digest is now scheduled, including for a duplicated form, and is rescheduled or cancelled when the form's digest settings change.

### Change 116

Applies to: `@emdash-cms/plugin-forms@0.2.10` (patch)  
Source: [#3031](https://github.com/emdash-cms/emdash/pull/3031)

Fixes duplicate element IDs when the same form is embedded more than once on a page. Field IDs were built from the form ID and the field name alone, so a form appearing in, say, a sidebar and a pop-up produced several elements sharing an ID: clicking a label focused the first copy rather than the one beside it, and anything resolving an ID — `aria-describedby`, a password manager, a test selector — reached the wrong instance. Each rendering now suffixes its IDs with a per-instance value, so labels, inputs and the honeypot stay paired within their own copy. Element IDs are not part of the plugin's API and nothing else references them; the client script scopes its lookups to the form element.

### Change 117

Applies to: `@emdash-cms/plugin-forms@0.2.10` (patch)  
Source: [#3032](https://github.com/emdash-cms/emdash/pull/3032)

Fixes embedded forms showing only the browser's validation bubble instead of the plugin's inline field errors. Native validation is turned off by the client script once it loads, so readers without JavaScript keep it.

### Change 118

Applies to: `@emdash-cms/plugin-forms@0.2.8` (patch)  
Source: [#3407](https://github.com/emdash-cms/emdash/pull/3407)

Fixes forms with a file field failing on every submission from the bundled form component. With JavaScript enabled, the component now sends a chosen file in the JSON submission body under `files.<fieldName>` as `{ filename, contentType, bytes }`, where `bytes` is the file encoded as base64. A required file field is now satisfied only by an attached file; a value for a file field in `data` is ignored, and a file sent for a field that its condition hides is not uploaded. A submission that attaches a file to one of the form's file fields now fails with a `500` error instead of being saved without it when the site has no media storage configured.

### Change 119

Applies to: `@emdash-cms/plugin-forms@0.2.8` (patch)  
Source: [#3405](https://github.com/emdash-cms/emdash/pull/3405)

Fixes public form submissions ignoring a file field's maximum file size, which let a visitor upload a file of any size. Submitted files are now checked against the field's `maxFileSize`, and no file can exceed 10 MB, even when the field's limit is higher or unset. Empty files are rejected. A file that fails its field's size or accepted-types check is rejected before any file in the submission is uploaded, and when a later upload fails, the files already uploaded for that submission are deleted.
  
  A file's `bytes` can now be sent as a base64 string, which is about a third larger than the file, instead of as an array of byte values, which is several times larger. Arrays of byte values are still accepted.
  
  Once `emdash` is also updated, file fields accept only PNG, JPEG, GIF, WebP, and AVIF images, video, audio, and PDF files. Submissions with any other file type are rejected with a `415` error, even when the field's accepted types list them, and a file with a malformed content type is rejected with a `400` error.

### Change 120

Applies to: `@emdash-cms/plugin-forms@0.2.8` (patch)  
Source: [#3207](https://github.com/emdash-cms/emdash/pull/3207)

Updating one form setting no longer resets the others. A partial `forms/update` previously filled in schema defaults for every setting the caller left out, so changing a notification address also reset the form's confirmation message, submit label, digest options, retention and — most seriously — its spam protection, silently turning off Cloudflare Turnstile.

### Change 121

Applies to: `@emdash-cms/plugin-forms@0.2.7` (patch)  
Source: [#3181](https://github.com/emdash-cms/emdash/pull/3181)

Fixes a form's webhook silently doing nothing. The call was never awaited or handed to the runtime, so on Cloudflare Workers it could be dropped once the visitor's confirmation had been sent; it now runs through `after()`, which registers it with the host so it is guaranteed to finish. A response that is not a success is also logged now: `fetch` only rejects on a transport error, so a 4xx, a 5xx, and the sign-in page an authenticated endpoint redirects to were all treated as if the webhook had worked, leaving no trace anywhere. The redirect case is detected by comparing the final URL rather than `Response.redirected`, because plugin HTTP access follows redirects itself and always reports `redirected: false`.

### Change 122

Applies to: `@emdash-cms/plugin-forms@0.2.7` (patch)  
Source: [#3139](https://github.com/emdash-cms/emdash/pull/3139)

Fixes checkbox-group validation so forms submit successfully when more than one option is selected.

### Change 123

Applies to: `@emdash-cms/plugin-forms@0.2.6` (patch), `emdash@0.37.0` (patch)  
Source: [#2864](https://github.com/emdash-cms/emdash/pull/2864)

Updates Zod to 4.5 while keeping EmDash and native plugin schemas on one compatible version. Existing minute-precision ISO datetimes remain valid, and URL content fields continue to enforce configured length and pattern rules.

### Change 124

Applies to: `@emdash-cms/plugin-forms@0.2.5` (patch)  
Source: [#2173](https://github.com/emdash-cms/emdash/pull/2173)

Fixes the documented `@emdash-cms/plugin-forms/ui` import so standalone forms can be embedded outside Portable Text content.

### Change 125

Applies to: `@emdash-cms/plugin-webhook-notifier@0.2.4` (patch)  
Source: [#4795](https://github.com/emdash-cms/emdash/pull/4795)

Fixes the Webhooks dashboard widget failing to load after a webhook URL is configured and webhooks are enabled, so it displays the Delivered and Failed counts.

### Change 126

Applies to: `@emdash-cms/plugin-webhook-notifier@0.2.3` (patch)  
Source: [#3362](https://github.com/emdash-cms/emdash/pull/3362)

Fixes the Webhook Settings page failing with `502 INVALID_BLOCK_RESPONSE` ("Plugin returned invalid Block Kit content") when the plugin runs sandboxed on EmDash 0.39. The Test Webhook button now uses `label`, and the "Enter a webhook URL first." and "Failed to save settings" banners use `title` and `variant`, as Block Kit requires. The Webhooks dashboard widget now loads: the plugin answers the `widget:status` id declared in its manifest instead of `widget:webhook-status`.

### Change 127

Applies to: `@emdash-cms/plugin-webhook-notifier@0.2.1` (patch)  
Source: [#3396](https://github.com/emdash-cms/emdash/pull/3396)

Fixes the webhook notifier never sending webhooks for content saves, content deletions, or media uploads: it now declares the `content:read` and `media:read` capabilities EmDash requires before it runs those hooks.

### Change 128

Applies to: `@emdash-cms/plugin-webhook-notifier@0.2.1` (patch)  
Source: [#3412](https://github.com/emdash-cms/emdash/pull/3412)

Fixes the webhook notifier ignoring its Events to Send and Include Content Data settings. "Content changes only" now sends only content create, update and delete webhooks, and "Media uploads only" sends only media upload webhooks. With Include Content Data on, content create and update payloads carry the saved entry's field values in `data`, and media upload payloads carry the file's `filename`, `mimeType` and `size`; delete payloads have no `data`. No earlier release sent `data`, and releases before the plugin declared `content:read` and `media:read` sent none of these webhooks, so there is no earlier payload shape to keep compatible.
  
  Content create and update payloads also carry `metadata.draftRevisionId`. In a collection with revisions, saving changes to an existing entry stages a draft, so `data` holds the draft's values; `draftRevisionId` names that draft and is `null` when the saved values are the entry's current ones.
  
  Also fixes the plugin's delivery counts always being 0. Each content or media webhook now records its outcome, HTTP status and duration in the plugin's `deliveries` storage collection, which prunes down to the 500 most recent deliveries after every write; the `status` route and the dashboard widget's Delivered and Failed counts read from that same pruned log, so they only ever total the 500 most recent deliveries. The Test Webhook button's sends are not recorded. Both the `status` route and the widget drop their Pending stat: nothing ever wrote a pending delivery, so it always read 0.

### Change 129

Applies to: `emdash@1.7.1` (patch)  
Source: [#5259](https://github.com/emdash-cms/emdash/pull/5259)

Fixes admin text resizing when Noto Sans finishes loading. The system-font fallback the admin shows first is now sized from the upright Latin face of Noto Sans rather than an italic Cyrillic one, so it closely matches the web font and text barely reflows when the font arrives.

### Change 130

Applies to: `emdash@1.7.1` (patch)  
Source: [#5300](https://github.com/emdash-cms/emdash/pull/5300)

Fixes the EmDash CLI sharing one stored login between every local dev server in the same project. Credentials saved by `emdash login` for a `localhost`, `127.0.0.1`, or `[::1]` URL now apply only to that exact scheme, host, and port, so dev servers on different ports keep separate logins.
  
  Existing local logins keep working: the first command you run against a local URL after upgrading moves the stored login to that URL. To use another local URL from the same project, run `emdash login --url <url>` for it.

### Change 131

Applies to: `emdash@1.7.1` (patch)  
Source: [#5300](https://github.com/emdash-cms/emdash/pull/5300)

Updates the EmDash CLI and `EmDashClient` from `emdash/client` to follow HTTP redirects only when they stay on the same origin. A redirect to a different scheme, host, or port, or a 307 or 308 redirect for a request with a body, is no longer followed with your stored token, refresh token, or `--header` values; the command reports the redirect status instead, and `emdash login` names the origin the site redirects to.
  
  If your site URL redirects elsewhere, for example from `http://` to `https://` or from `example.com` to `www.example.com`, pass the final URL with `--url` or `EMDASH_URL`, then run `emdash login` again for that URL.

### Change 132

Applies to: `emdash@1.7.1` (patch)  
Source: [#5300](https://github.com/emdash-cms/emdash/pull/5300)

Fixes EmDash CLI commands printing raw control characters from site responses in interactive terminal output. Line breaks, escape sequences, and other control characters in keys, values, and cursors now appear as visible escapes such as `\n` and `\x1b`, as do the site name, user details, and verification URL and code shown by `emdash login` and `emdash whoami`. Output with `--json`, or when stdout is not a terminal, is unchanged.

### Change 133

Applies to: `emdash@1.7.1` (patch)  
Source: [#5298](https://github.com/emdash-cms/emdash/pull/5298)

Updates client IP resolution on Cloudflare so EmDash no longer reads `X-Forwarded-For` implicitly when `CF-Connecting-IP` is absent. The IP used by auth rate limits, comment rate limits, comment reactions and plugin request metadata now comes from `CF-Connecting-IP` or from a header you list in `trustedProxyHeaders`.
  
  Requests from Cloudflare's edge always carry `CF-Connecting-IP`, so most sites see no change. If your Worker receives requests without it, for example through another proxy you control, add that proxy's header to `trustedProxyHeaders`, such as `trustedProxyHeaders: ["x-forwarded-for"]`.

### Change 134

Applies to: `emdash@1.7.1` (patch)  
Source: [#5220](https://github.com/emdash-cms/emdash/pull/5220)

Fixes long-running CLI commands failing when a stored login token expires. The CLI refreshes the token during the command and reuses it for later requests. If an import execution step still fails, the error includes the `emdash site import resume` command to continue it.

### Change 135

Applies to: `emdash@1.7.1` (patch)  
Source: [#5292](https://github.com/emdash-cms/emdash/pull/5292)

Decodes HTML entities (such as `&amp;` and `&#039;`) in WordPress site titles and taglines during WordPress plugin imports instead of storing them literally.

### Change 136

Applies to: `emdash@1.7.1` (patch)  
Source: [#5298](https://github.com/emdash-cms/emdash/pull/5298)

Fixes content saves by users who can edit only their own drafts, such as Contributors, so a save sent with an empty `_rev` fails with `409 CONFLICT` when the entry is published before the write, instead of changing the published entry's slug.

### Change 137

Applies to: `emdash@1.7.1` (patch)  
Source: [#5298](https://github.com/emdash-cms/emdash/pull/5298)

Fixes `POST /_emdash/api/content/{collection}/{id}/terms/{taxonomy}` for users who can edit only their own drafts, such as Contributors, so the request fails with `409 CONFLICT` when the entry is published while the request is in progress, instead of changing the published entry's terms.

### Change 138

Applies to: `emdash@1.7.1` (patch)  
Source: [#5285](https://github.com/emdash-cms/emdash/pull/5285)

Reduces server bundle size for sites that do not use the inline Portable Text editor or co-editing by keeping TipTap and ProseMirror out of the server build (for example, the Cloudflare blog template shrinks by about 240 KiB gzipped).

### Change 139

Applies to: `emdash@1.7.1` (patch)  
Source: [#5294](https://github.com/emdash-cms/emdash/pull/5294)

Fixes redundant layout-data reads on Cloudflare sites using both the object cache and Astro's route cache. Layout prefetch now reads fresh data in the page render's cache scope instead of reading the object cache and forcing the render to load the same data again.

### Change 140

Applies to: `emdash@1.7.1` (patch)  
Source: [#5242](https://github.com/emdash-cms/emdash/pull/5242)

Fixes dashboard Recent Activity showing an entry's slug instead of its title when the collection's `titleField` is set to a field other than `title`.

### Change 141

Applies to: `emdash@1.7.1` (patch)  
Source: [#5291](https://github.com/emdash-cms/emdash/pull/5291)

Fixes `getComments()` silently stopping at 100 approved comments on posts with larger threads by walking cursor pages up to the 500-comment cap.

### Change 142

Applies to: `emdash@1.7.1` (patch)  
Source: [#5018](https://github.com/emdash-cms/emdash/pull/5018)

Reduces SQLite and D1 rows read when listing plugin settings and other options by prefix, avoiding full-table scans while preserving existing prefix matching.
  
  Adds an index through a database migration. Sites using `check` migration mode must apply pending migrations before the upgraded application can initialize. Sites using `manual` mode can continue without the migration, but must apply it to benefit from the index.

### Change 143

Applies to: `emdash@1.7.1` (patch)  
Source: [#5287](https://github.com/emdash-cms/emdash/pull/5287)

Defers loading `sanitize-html` in `Embed` and `HtmlBlock` until raw HTML sanitization is needed. Pages rendering Portable Text without inline HTML or provider embed HTML no longer load the HTML sanitizer on cold start.

### Change 144

Applies to: `emdash@1.7.1` (patch)  
Source: [#5275](https://github.com/emdash-cms/emdash/pull/5275)

Reduces database work when loading dashboard content counts on large sites. On SQLite and D1, counts can use existing indexes without reading every full content row. Counts remain current on each load.

### Change 145

Applies to: `emdash@1.7.1` (patch)  
Source: [#5257](https://github.com/emdash-cms/emdash/pull/5257)

Adds each collection's `description` to the admin manifest, so the admin can size the Content Types list's loading rows before the full schema arrives. The field is present only when a collection has a description.

### Change 146

Applies to: `emdash@1.7.1` (patch)  
Source: [#5297](https://github.com/emdash-cms/emdash/pull/5297)

Limits marketplace plugin bundle downloads to 512 KB. Installing or updating a plugin from the marketplace now stops downloading a larger bundle and fails with `INVALID_BUNDLE`, instead of reading the whole response into memory before checking it. Bundles that unpack to more than 256 KB were already refused, so valid plugins are not affected.

### Change 147

Applies to: `emdash@1.7.1` (patch)  
Source: [#5297](https://github.com/emdash-cms/emdash/pull/5297)

Applies `maxUploadSize` to the whole request body of media uploads (`POST /_emdash/api/media`) and media replacements (`PUT /_emdash/api/media/{id}/replace`), including requests sent without a `Content-Length` header. The server now stops reading a multipart body once it exceeds `maxUploadSize` plus a 64 KB allowance for form fields and multipart framing, and responds with `413 PAYLOAD_TOO_LARGE`. Previously such a body was read in full before the file size was checked, and extra form fields were not counted. Clients that send larger bodies need a higher `maxUploadSize` in the EmDash integration options.

### Change 148

Applies to: `emdash@1.7.1` (patch)  
Source: [#5312](https://github.com/emdash-cms/emdash/pull/5312)

Returns mutable `no-store` `302` responses from `/_emdash/oauth/authorize` instead of `Response.redirect()`, so custom Astro middleware can add response headers without throwing `Can't modify immutable headers`.

### Change 149

Applies to: `emdash@1.7.1` (patch)  
Source: [#5300](https://github.com/emdash-cms/emdash/pull/5300)

Fixes rich text read through the CLI, MCP content tools, `EmDashClient`, or `portableTextToMarkdown` from `emdash/client` ending a preserved block's `<!--ec:block ... -->` comment early when the block's data contains `-->`. Markdown output now writes `<` and `>` in preserved block data as the JSON escapes `\u003c` and `\u003e`, which read back to the same block. Markdown written by earlier versions still reads back unchanged.

### Change 150

Applies to: `emdash@1.7.1` (patch)  
Source: [#5302](https://github.com/emdash-cms/emdash/pull/5302)

Fixes reference field limits on PostgreSQL so that two entries saved at the same moment can no longer both take the last slot on a relation limited by `maxParentsPerChild` or `maxChildrenPerParent`. The save that comes second is refused in the same way as a save made after the slot was taken. SQLite, libSQL and D1 already held the limit and are unaffected.

### Change 151

Applies to: `emdash@1.7.1` (patch)  
Source: [#5286](https://github.com/emdash-cms/emdash/pull/5286)

Omits client-only `react-day-picker/locale/*` calendar locales from SSR server bundles, and prunes excluded `react-day-picker/locale/*` chunks from client builds when `admin.locales` is configured.

### Change 152

Applies to: `emdash@1.7.1` (patch)  
Source: [#4917](https://github.com/emdash-cms/emdash/pull/4917)

Speeds up content saves, including admin autosave, on collections with revisions. Also fixes a save with a stale `_rev` that could store its draft over a schedule or unschedule landing at the same moment; it now returns `CONFLICT`.

### Change 153

Applies to: `emdash@1.7.1` (patch)  
Source: [#5297](https://github.com/emdash-cms/emdash/pull/5297)

Limits the size of remote images the Node.js image endpoint fetches for transformation to the site's `maxUploadSize` (50 MB by default). The endpoint now stops downloading a source image once it exceeds the limit and responds with `404`, instead of reading the whole response into memory. Sites that transform larger remote images can raise `maxUploadSize` in the EmDash integration options.

### Change 154

Applies to: `emdash@1.7.1` (patch)  
Source: [#5298](https://github.com/emdash-cms/emdash/pull/5298)

Updates co-editing presence so a user with no display name appears to others in the room as "Unnamed user", in each viewer's admin language, instead of by their email address. Give users a display name to have them shown by name.

### Change 155

Applies to: `emdash@1.7.1` (patch)  
Source: [#5302](https://github.com/emdash-cms/emdash/pull/5302)

Fixes co-editing on Node.js so a room socket that stops reading is disconnected once 8 MB of output is waiting to be sent to it, instead of the server holding an ever-growing queue in memory. The editor reconnects and resyncs as it does after any dropped connection.

### Change 156

Applies to: `emdash@1.7.1` (patch)  
Source: [#5264](https://github.com/emdash-cms/emdash/pull/5264)

Fixes content updates publishing draft edits when a collection schema read fails. The save now returns an error without changing content or revisions, rather than bypassing draft staging and field normalization.

### Change 157

Applies to: `emdash@1.7.1` (patch)  
Source: [#5271](https://github.com/emdash-cms/emdash/pull/5271)

Fixes local `$media.file` imports in the setup wizard and dev-bypass on Cloudflare Workers, including `astro dev`. Astro embeds referenced files from the seed directory so setup does not need runtime filesystem access. Embedded media increases the server bundle size and can exceed Cloudflare Workers script-size limits; use public URLs for large media collections.

### Change 158

Applies to: `emdash@1.7.1` (patch)  
Source: [#5302](https://github.com/emdash-cms/emdash/pull/5302)

Fixes the Node.js cron scheduler so that scheduling or cancelling several plugin cron tasks at once, or while a scheduled run is in progress, leaves a single wake-up. Previously, overlapping changes could leave extra timers that kept running cron and maintenance work more often than intended until the server restarted.

### Change 159

Applies to: `emdash@1.7.1` (patch)  
Source: [#5300](https://github.com/emdash-cms/emdash/pull/5300)

Fixes `emdash site export` accepting an export whose file index lists the same record chunk content under more than one path. Such an index never comes from a valid export. The command now stops with `TRANSFER_MANIFEST_INVALID` before downloading any files. A media file whose bytes match a record chunk is still downloaded once and written under both paths.

### Change 160

Applies to: `emdash@1.7.1` (patch)  
Source: [#5217](https://github.com/emdash-cms/emdash/pull/5217)

Fixes duplicate entries in revision history when publishing an unmodified draft. **Publish now** in the admin no longer saves first when there are no unsaved edits, and a content update (`PUT /_emdash/api/content/:collection/:id`) whose fields, slug, and reference selections match the current draft no longer creates a revision or stages a draft on a published entry. A manual save that matches an existing autosave now keeps that autosave revision instead of adding a copy.

### Change 161

Applies to: `emdash@1.7.1` (patch)  
Source: [#5216](https://github.com/emdash-cms/emdash/pull/5216)

Fixes media-usage maintenance getting stuck after an interrupted bulk repair, such as one that exceeded Cloudflare D1's per-invocation request limit. Maintenance can resume incremental reindexing 15 minutes after the last bulk repair attempt, allowing collection readiness and media usage counts to recover. Starting another bulk repair restarts that wait and can restart the maintenance scan from the first entry. A manual repair still running after 15 minutes can also be superseded by maintenance, including unbounded repairs on Node.js.

### Change 162

Applies to: `emdash@1.7.1` (patch)  
Source: [#5279](https://github.com/emdash-cms/emdash/pull/5279)

Fixes `emdash export-seed` leaving images in rich text, galleries, and content blocks pointing at the source database. Nested media now exports as `$media` references so seeding the export imports those images into the destination site.

### Change 163

Applies to: `emdash@1.7.1` (patch)  
Source: [#5204](https://github.com/emdash-cms/emdash/pull/5204)

Fixes JPEG image requests using Astro's `f=jpg` parameter falling back to the full-size original on Cloudflare. Both `jpg` and `jpeg` now select JPEG output for image transformations.

### Change 164

Applies to: `emdash@1.7.1` (patch)  
Source: [#5300](https://github.com/emdash-cms/emdash/pull/5300)

Fixes how `emdash import wordpress --execute` applies custom field mappings. A custom field mapped to `status`, or to a nested field under `status`, no longer replaces the `draft` status of a post that is password-protected in WordPress. Custom field names that contain a `__proto__`, `constructor`, or `prototype` segment, such as `section.__proto__.title`, are now skipped.

### Change 165

Applies to: `emdash@1.7.1` (patch)  
Source: [#5297](https://github.com/emdash-cms/emdash/pull/5297)

Limits the size of each attachment the WordPress importer downloads to the site's `maxUploadSize` (50 MB by default). An attachment over the limit is now reported as failed with "File exceeds the upload size limit", and the importer stops downloading it, instead of reading the whole file into memory. To import larger attachments, raise `maxUploadSize` in the EmDash integration options before running the import.

### Change 166

Applies to: `emdash@1.7.1` (patch)  
Source: [#5289](https://github.com/emdash-cms/emdash/pull/5289)

Removes a redundant redirect and settings freshness check on cacheable page requests to cold Workers, reducing database round trips before the response is returned.

### Change 167

Applies to: `emdash@1.7.0` (patch)  
Source: [#5104](https://github.com/emdash-cms/emdash/pull/5104)

Fixes Cloudflare Access sign-in for people whose Access email contains capital letters. New accounts are now stored with a lowercase email, so these sign-ins no longer fail with "Failed to provision user", and simultaneous first sign-ins no longer create a second account for the same person.

### Change 168

Applies to: `emdash@1.7.0` (patch)  
Source: [#5106](https://github.com/emdash-cms/emdash/pull/5106)

Fixes work deferred with `after()` possibly being dropped on Vercel and Netlify once the response is sent. `after()` now hands the task to the host's `waitUntil`: Netlify's request context, Vercel's request context, or `locals.waitUntil` when the site's own middleware sets one. Cloudflare keeps using its own `waitUntil`, and `@astrojs/node` still runs deferred work in the long-lived process.

### Change 169

Applies to: `emdash@1.7.0` (patch)  
Source: [#5106](https://github.com/emdash-cms/emdash/pull/5106)

Updates production responses from `/_emdash/api` routes to omit the `Server-Timing` header, so query counts and durations no longer vary between API requests that otherwise get the same answer. Pages and the admin still send the header, and `astro dev` still sends it on API responses.

### Change 170

Applies to: `emdash@1.7.0` (patch)  
Source: [#5116](https://github.com/emdash-cms/emdash/pull/5116)

Fixes Atmosphere sign-in leaving records in the database that were never removed. An OAuth state now stops working 10 minutes after the sign-in starts, as intended, and scheduled cleanup deletes the states of sign-ins that were started and never finished. Before, every abandoned attempt left a row in `_plugin_storage` that stayed there.
  
  Atmosphere sign-in also no longer stores the access and refresh tokens it receives from an account's provider. They were written for every completed callback, including accounts the site then refused, and never used again. Scheduled cleanup deletes the token sets stored by earlier versions.
  
  The cleanup of existing rows needs `emdash` upgraded, and the 10-minute state expiry and the end of token storage need `@emdash-cms/auth-atproto` upgraded.
  
  Also fixes `/.well-known/atproto-client-metadata.json` using the host of the incoming request for `client_id` and `redirect_uris`. It now uses `siteUrl` (or `EMDASH_SITE_URL`), the same origin the login route sends to the account's provider, so sign-in no longer fails behind reverse proxies that forward a different `Host`.

### Change 171

Applies to: `emdash@1.7.0` (patch)  
Source: [#5106](https://github.com/emdash-cms/emdash/pull/5106)

Updates `POST /_emdash/api/auth/magic-link/send` and `POST /_emdash/api/auth/signup/request` to respond before looking up the account and sending the email, so the response time is the same for every address and no longer depends on the email provider's speed. This applies on Cloudflare, `@astrojs/node`, Vercel and Netlify, and on sites whose own middleware sets `locals.waitUntil`. On other hosts the email is still sent before responding, as before. Delivery errors are still logged on the server.

### Change 172

Applies to: `emdash@1.7.0` (patch)  
Source: [#5145](https://github.com/emdash-cms/emdash/pull/5145)

Fixes admin content list and list API searches failing on Cloudflare D1 with long or multibyte search terms, whether collection search is enabled or disabled.

### Change 173

Applies to: `emdash@1.7.0` (patch)  
Source: [#5077](https://github.com/emdash-cms/emdash/pull/5077)

Fixes plugin routes on Cloudflare staying broken with the error "This promise was created by a request that has since ended, so it can never settle" after cancellation during storage index checks or creation. Later requests can recover, and requests that wait too long for synchronization receive a `503 STORAGE_INDEXES_NOT_READY` response instead of hanging.
  
  If cancellation interrupts an index removal whose outcome remains unknown, state-changing plugin routes stay blocked with 503. If its response never settles, this block lasts for the runtime's lifetime and a restart is required to clear it. Automatic recovery from an abandoned destructive schema operation is not included.

### Change 174

Applies to: `emdash@1.7.0` (patch)  
Source: [`69a77ad`](https://github.com/emdash-cms/emdash/commit/69a77ad6c74154ecd97781002c1b1176a4a47ad5)

Updates how EmDash decides that it is running in development. The development-only endpoints (`auth/dev-bypass`, `setup/dev-bypass`, `setup/dev-reset`, `dev/emails`, `dev/scheduled-tasks`, and `typegen`), the passkey sign-in fallback for external auth, the console email provider, the relaxed admin `Content-Security-Policy`, `Server-Timing` on `/_emdash/api` responses, and OAuth credentials read from build-time environment variables now apply only under the `astro dev` command. Before, a site built with `astro build` and `NODE_ENV` set to anything other than `production` also got them.

### Change 175

Applies to: `emdash@1.7.0` (patch)  
Source: [#5015](https://github.com/emdash-cms/emdash/pull/5015)

Fixes `emdash content get --published` returning draft values when an entry has a pending draft. It now returns the published values. `EmDashClient.get()` also accepts a `published: true` option.

### Change 176

Applies to: `emdash@1.7.0` (patch)  
Source: [#5088](https://github.com/emdash-cms/emdash/pull/5088)

`emdash login` and `emdash-plugin login` now open the sign-in page in your browser only when its address is an `http:` or `https:` URL. Any other address is still printed, so you can open it yourself. On Windows, `emdash-plugin login` now passes the full authorization URL to the browser, including the part after the first `&`.

### Change 177

Applies to: `emdash@1.7.0` (patch)  
Source: [#5172](https://github.com/emdash-cms/emdash/pull/5172)

Fixes `emdash login` giving up with "Token exchange failed: [object Object]" while it waits for approval. When the token endpoint's rate limit answers with 429, for example because a second login is polling from the same IP address, the command now waits for `Retry-After` and keeps polling. Other API errors are reported with their message.

### Change 178

Applies to: `emdash@1.7.0` (patch)  
Source: [#5042](https://github.com/emdash-cms/emdash/pull/5042)

Fixes Cloudflare dev servers reloading the worker several times on the first page an editor visits, which could make that request take ten seconds or more. The inline editor's dependencies are now optimized when the dev server starts, whether or not co-editing is enabled.

### Change 179

Applies to: `emdash@1.7.0` (patch)  
Source: [#5119](https://github.com/emdash-cms/emdash/pull/5119)

Updates `comment:beforeCreate` so that only the `authorName`, `authorEmail`, `body`, and `metadata` a handler returns are used. Changes a handler makes to `collection`, `contentId`, `parentId`, `authorUserId`, `ipHash`, or `userAgent` are now ignored, and the comment keeps the values from the submission. A plugin that rewrote those fields from this hook no longer can.

### Change 180

Applies to: `emdash@1.7.0` (patch)  
Source: [#5096](https://github.com/emdash-cms/emdash/pull/5096)

Limits the length of two values stored from public requests:
  
  - The public comment endpoint now rejects an author email address longer than 254 characters with a `400` validation error, as it already does for over-long names and comment bodies. The `<CommentForm>` email input has a matching `maxlength`. Comments stored before upgrading are not changed.
  - The 404 log no longer records requests whose path is longer than 2,048 characters. Visitors still get the same 404 response.

### Change 181

Applies to: `emdash@1.7.0` (patch)  
Source: [#5090](https://github.com/emdash-cms/emdash/pull/5090)

Fixes the public comment endpoints returning comments for entries that are drafts, unpublished, or in the trash. `GET /_emdash/api/comments/:collection/:contentId` now answers `404 Content not found` for such an entry, as submitting a comment to it already did. The reactions endpoint on the same path returns no counts for such an entry and no longer accepts reactions on its comments.

### Change 182

Applies to: `emdash@1.7.0` (patch)  
Source: [`00367c1`](https://github.com/emdash-cms/emdash/commit/00367c12f4494f34b09ec97de7f42cbbabce5ff5)

Changes `GET /_emdash/api/content/{collection}/authors` so it includes each author's `email` only for callers who hold `users:read` (admins), and for API tokens only when they also carry the `admin` scope. Contributors, authors, editors and narrower tokens receive `id`, `name` and `avatarUrl`. The content list's author filter labels an author with no name "Unnamed user".
  
  If you call the exported `handleContentAuthors` directly, it now omits `email` unless you pass `{ includeEmail: true }`.

### Change 183

Applies to: `emdash@1.7.0` (patch)  
Source: [#5115](https://github.com/emdash-cms/emdash/pull/5115)

Applies link scheme checks to more of the places content stores a URL.
  
  - The `src`, `url`, and `previewUrl` of `image` and `file` values, including a `darkVariant` and image sub-fields of repeaters, now accept only `http:` and `https:` URLs and paths without a scheme. The content API, MCP tools, seeds, and plugin content writes reject other schemes, such as `javascript:`, `data:`, and `blob:`, with a validation error. Seeds and plugin content writes check these values outside `blocks` fields, and also reject a URL that is not text.
  - Seeds, plugin content updates, and site imports reject a `url` field value that is not text, or text that starts with `[` or `{`. Queries return stored text that looks like JSON as an array or object, so such a value did not read back as the text that was checked.
  - Site import analysis reports a `dangling_reference` blocker for a block in an entry or revision whose block type or version is not in the package. Previously the URL fields of such a block were not checked.
  - `getEmDashEntry()` and `getEmDashCollection()` drop a `__proto__` key in stored content instead of turning it into the prototype of the returned object, so a repeater row no longer exposes values that were stored under that key as its own fields. Search indexing ignores the key as well.
  
  Existing entries are not changed. A stored value that the new checks reject is still returned by queries, but saving or duplicating that entry fails until the field is corrected. To render older values safely, pass the URL through `sanitizeHref()` before putting it in an `href`.

### Change 184

Applies to: `emdash@1.7.0` (patch)  
Source: [#5098](https://github.com/emdash-cms/emdash/pull/5098)

Fixes the single-entry content API answering differently for missing and existing entries when the caller's role can never perform the action. Updating, deleting, locking, publishing, unpublishing, scheduling, restoring or discarding the draft of an entry, restoring a revision, saving a recovery revision, joining an entry's co-editing room, and calling a plugin's editor panel or action now answer `403` to such a caller whether or not the entry exists. Previously a missing entry answered `404` and an existing one `403`. Roles that can perform the action still get `404` for a missing entry.

### Change 185

Applies to: `emdash@1.7.0` (patch)  
Source: [#5013](https://github.com/emdash-cms/emdash/pull/5013)

Fixes `decodeSlug()` so a slug containing a NUL byte (for example `/posts/%00`) returns `undefined`. On PostgreSQL, routes that decode their slug with it now show their 404 for such URLs instead of failing the content query with a 500.

### Change 186

Applies to: `emdash@1.7.0` (patch)  
Source: [#5091](https://github.com/emdash-cms/emdash/pull/5091)

Fixes feeds, JSON endpoints and other responses that are not full HTML pages keeping their route's `Cache-Control` header when rendered for an editor with the toolbar's edit mode on. These responses include unpublished revisions, so a CDN or caching reverse proxy in front of the site could store one and serve it to visitors. Every edit-mode response is now sent with `Cache-Control: private, no-store`, as pages showing the toolbar already were. This also applies to pages on sites that set `toolbar: false`. Stored media served through the image endpoint stays cacheable.

### Change 187

Applies to: `emdash@1.7.0` (patch)  
Source: [#5212](https://github.com/emdash-cms/emdash/pull/5212)

Updates the editorial comments UI so the page editor and the admin match. Each comment shows the person's photo or generated avatar with their name and time on one line, long threads collapse their middle replies, and the reply box keeps its send button in place. Opened from highlighted text, the page editor's comments popover no longer repeats the field name or the quoted text, and it fits short screens and long names.

### Change 188

Applies to: `emdash@1.7.0` (patch)  
Source: [#4828](https://github.com/emdash-cms/emdash/pull/4828)

Fixes `emdash types` typing blocks fields as `unknown[]`. The generated `.emdash/types.ts` now types each blocks field as the union of its block types, with every retained version, matching the `emdash-env.d.ts` the dev server writes. The site that `emdash types` connects to generates the types, so a site you reach with `--url` needs this release before the output changes.

### Change 189

Applies to: `emdash@1.7.0` (patch)  
Source: [#5104](https://github.com/emdash-cms/emdash/pull/5104)

Fixes setup getting stuck when the first admin is created through GitHub, Google, Microsoft, or AT Protocol sign-in but linking the sign-in account fails partway through. Signing in again with the same account now finishes setup; any other account is still refused.
  
  `canSelfSignup`'s `createUser` function in `@emdash-cms/auth` now also receives the account being linked, as `createUser(user, account)`, and may return an existing user for `findOrCreateOAuthUser()` to link that account to.

### Change 190

Applies to: `emdash@1.7.0` (patch)  
Source: [#4306](https://github.com/emdash-cms/emdash/pull/4306)

Fixes the WordPress plugin import review screen so it lists the source site's navigation menus, letting you see which menus will be imported before running the import. Reports skipped menus when a same-named menu already exists, so the import result shows how many were created vs. skipped instead of silently dropping them.

### Change 191

Applies to: `emdash@1.7.0` (patch)  
Source: [#5118](https://github.com/emdash-cms/emdash/pull/5118)

Fixes isolated HTML blocks seeing the full address of the page they are on, including its query string and fragment, when the block's JavaScript removes the frame's `<base>` element. `document.baseURI` in an isolated block is now always the site's root address, in the admin preview as well as on the site.
  
  The block's document now sits in a second sandboxed frame inside the block's frame. Blocks render, resize and open links as before. A few details change:
  
  - **Block JavaScript:** `parent` is now the outer frame, so it is no longer the same as `top`, and `document.referrer` is empty. Send messages to the page with `parent.postMessage()`, not `top.postMessage()`: the outer frame passes them on, and the site only accepts messages from it. Messages from the page arrive with the outer frame as `event.source` and an `origin` of `"null"`.
  - **Sites with a content security policy:** if the policy blocks the block's styles, the block's content stays 150 pixels tall even if your site's styles make the frame taller. If the policy sets `base-uri 'none'`, isolated blocks don't load; allow `'self'` in `base-uri` to show them.
  - **Browser tests:** a test that looks inside an isolated block needs one more frame step, such as `page.frameLocator("iframe[data-emdash-html-block]").frameLocator("iframe")`.
  - **`buildHtmlBlockFrame()`** from `@emdash-cms/admin/html-block` accepts an optional `title` for the inner frame.

### Change 192

Applies to: `emdash@1.7.0` (patch)  
Source: [#5053](https://github.com/emdash-cms/emdash/pull/5053)

Fixes WordPress imports dropping the alt text and caption of every media item. Media imported from a WXR file or through the EmDash Exporter now keeps the alt text and caption set in the WordPress media library. Media imported before this release keeps its empty alt text and caption, even if you rerun the media step, because the import reuses files it has already stored; add them in the media library. `parseWxr()` and `parseWxrString()` return each attachment's caption as `caption`, and `parseWxrString()` now fills each attachment's `meta`, as `parseWxr()` already did.

### Change 193

Applies to: `emdash@1.7.0` (patch)  
Source: [#5056](https://github.com/emdash-cms/emdash/pull/5056)

Fixes WordPress imports placing every category and hierarchical term at the top level. Categories and terms imported from a WXR file or through the EmDash Exporter now keep their WordPress parent when the EmDash taxonomy is hierarchical. Terms that already exist in EmDash keep their current parent, so importing again does not rearrange the categories of an earlier import. To nest those, edit each term in the admin and choose its parent.

### Change 194

Applies to: `emdash@1.7.0` (patch)  
Source: [#5153](https://github.com/emdash-cms/emdash/pull/5153)

The visual editor now reads and saves rich text with the admin editor's schema and converter, so a Portable Text field saves the same way from either editor. When you edit on the page, spans and link definitions keep their `_key`s (as blocks already did). Tables, galleries, embeds, videos and plugin blocks still show as placeholders to edit in the admin, and they save the way the admin editor saves them. If a field contains a table the admin editor can't open, the visual editor says so instead of loading the field.
  
  Both editors now keep the `_key`, dimensions, display size, alignment, link and blur placeholder (`blurhash` and `dominantColor`) of an image block stored with only a `url` and no `asset`, such as imported content. Before, the admin editor dropped them on save.

### Change 195

Applies to: `emdash@1.7.0` (patch)  
Source: [#5114](https://github.com/emdash-cms/emdash/pull/5114)

Fixes the Image, Gallery, Cover and Columns Portable Text blocks and the `Image` component so they render stored color and size values only when each is a single valid CSS value.
  
  `dominantColor` and `overlayColor` must be a color, a keyword or a `var()` reference. `minHeight` and a column's `width` must be a length, a percentage, a keyword such as `auto`, a `calc()`, `min()`, `max()` or `clamp()` of numbers and units, or a `var()` reference. A `var()` fallback must itself be one of these values. `overlayOpacity` can be a number, a numeric string or a percentage, and a gallery's `columns` must be a positive integer. Any other value is ignored and the block uses its default: a 300px minimum height, a black overlay at the block's opacity, an automatic column width, or three gallery columns. When an image block's own `dominantColor` is ignored, the color stored with the media is used.

### Change 196

Applies to: `emdash@1.7.0` (patch)  
Source: [#5090](https://github.com/emdash-cms/emdash/pull/5090)

Fixes comment reactions and per-client rate limits treating each address in an IPv6 /64 network as a separate visitor. IPv6 clients are now counted by their /64 network for comment reactions and for the comment, sign-in, signup, and OAuth rate limits; IPv4 clients are still counted by address. Reactions already stored by IPv6 visitors keep counting, but each of those visitors can react to the same comment once more. For IPv6 commenters, the comment `ipHash` passed to comment hooks and returned by the admin comments API now identifies the /64 network, and differs from hashes stored before the upgrade, so plugins that match comments on `ipHash` should expect older and newer hashes of the same visitor not to match.

### Change 197

Applies to: `emdash@1.7.0` (patch)  
Source: [#5094](https://github.com/emdash-cms/emdash/pull/5094)

Fixes several behaviours of the legacy `marketplace` option. Sites that do not set `marketplace` are unaffected.
  
  - Plugin and theme search and detail lookups, update checks, installs, and updates follow redirects only while they stay on the marketplace origin. A redirect to another host is refused: installs and updates fail with `MARKETPLACE_REDIRECT_UNTRUSTED`, search and detail lookups fail with their usual error, and update checks skip the affected plugin. The install statistics request follows no redirects.
  - The plugin icon and theme thumbnail proxies relay only PNG, JPEG, and WebP images, served as downloads. Other responses, including the marketplace's generated SVG fallback avatars, return `502 PROXY_ERROR`; an upstream 404 returns `404 NOT_FOUND`. Rejected upstream response bodies are no longer passed through.
  - Installing a marketplace plugin fails with `PLUGIN_ID_CONFLICT` when the ID is already used by a `sandboxed: []` plugin or by a plugin installed from another source.
  - Plugin bundles whose file names repeat, including `package/backend.js` next to `backend.js`, are refused with `INVALID_BUNDLE`.

### Change 198

Applies to: `emdash@1.7.0` (patch)  
Source: [#5099](https://github.com/emdash-cms/emdash/pull/5099)

Fixes `PUT /_emdash/api/media/{id}/replace` storing a file for a media item that was deleted while the replacement was still uploading. The route now checks the item again once the upload has arrived and responds with `404` if it is gone. If the item is deleted while the new file is being written, the route removes that file.

### Change 199

Applies to: `emdash@1.7.0` (patch)  
Source: [#5099](https://github.com/emdash-cms/emdash/pull/5099)

Fixes S3 signed media uploads so a confirmed file can no longer change afterwards. The upload URL from `POST /_emdash/api/media/upload-url` stays valid for an hour, and confirming the upload kept the file at the key that URL writes, so a later upload to the same URL replaced the confirmed file. Confirming a signed upload, through `POST /_emdash/api/media/{id}/confirm` or the MCP `media_create` tool, now copies the file to a new storage key and makes the item ready under that key.
  
  The confirmed item's `storageKey` and `url` therefore differ from the `storageKey` in the upload URL response, as they already did for uploads sent through EmDash. Clients should use the values from the confirm response. Storage adapters can implement the new optional `copy()` method to copy files inside the storage service, as the S3 adapter does; adapters without it download and re-upload the file.

### Change 200

Applies to: `emdash@1.7.0` (patch)  
Source: [`0f67ed9`](https://github.com/emdash-cms/emdash/commit/0f67ed9e852a0a238cf6476987e0be47e6c893dd)

On sites that use an external auth provider such as Cloudflare Access, the OAuth consent page (`/_emdash/oauth/authorize`) now checks the provider on every request, as the admin and API routes do, including on sites with a non-root Astro `base`. With `syncRoles: true`, role changes from the provider apply before the page grants scopes. A request without a valid provider identity now gets a `401` instead of being identified by the EmDash session alone.

### Change 201

Applies to: `emdash@1.7.0` (patch)  
Source: [#5100](https://github.com/emdash-cms/emdash/pull/5100)

Fixes GitHub, Google, and Microsoft sign-in so the callback only signs in the browser that started the sign-in. Opening a callback link that was started in another browser now returns to the login page with `invalid_state` and leaves the current session unchanged.
  
  Starting a sign-in now sets a short-lived `HttpOnly` cookie named `emdash_oauth_state_` followed by part of the sign-in's state, which the callback checks. Sign-ins started in several tabs of one browser can each finish. A sign-in that is in progress during the upgrade has to be started again. If you set a site URL, start sign-in from that host name: a sign-in started on another host name, such as `www.` instead of the bare domain, fails with `invalid_state`.

### Change 202

Applies to: `emdash@1.7.0` (patch)  
Source: [`ef0e581`](https://github.com/emdash-cms/emdash/commit/ef0e5816fcf60e50bf20b43c07c841479262de89)

Updates the OAuth consent page at `/_emdash/oauth/authorize` and the device authorization page in the admin. The Approve and Authorize buttons now respond only after the page has been visible and in focus for one second; a bar fills the button while it waits, and Deny works at once. On the consent page, the delay comes from a script served by the site at `/_emdash/oauth/authorize-guard`, and the page's `Content-Security-Policy` allows only same-origin scripts. If that script cannot run, Approve stays disabled and the page says the script is needed. A consent form opened before a different user signs in on the same browser is rejected; reload the page to get a fresh one. The consent page can no longer be displayed inside a frame, and its form is accepted only when the browser submits it from the consent page on the same site. A script that posts the consent form directly must send the site's `Origin` header. A site behind a proxy that terminates HTTPS must set `siteUrl` (or `EMDASH_SITE_URL`) to its public address, or the form is rejected as cross-origin.

### Change 203

Applies to: `emdash@1.7.0` (patch)  
Source: [#5101](https://github.com/emdash-cms/emdash/pull/5101)

Fixes `ctx.content.restore()` in plugins so restoring an entry that is not in the trash fails with `NOT_FOUND`, the same error a missing entry gets, instead of `CONFLICT`. Restoring trashed entries is unchanged.

### Change 204

Applies to: `emdash@1.7.0` (patch)  
Source: [#5102](https://github.com/emdash-cms/emdash/pull/5102)

Fixes updating a disabled marketplace or registry plugin so it stays disabled. The update installs the new version, and the plugin's hooks and routes stay off until an admin enables it again.

### Change 205

Applies to: `emdash@1.7.0` (patch)  
Source: [#4648](https://github.com/emdash-cms/emdash/pull/4648)

Fixes WordPress imports from sites translated with Polylang. Posts in a WordPress export of **All content** are linked to their translations, and translated categories, tags, and other terms arrive in their own language, under their own names, linked to their translations. Previously each post arrived unlinked, and every term was created in the default locale and copied into the others under its slug, so posts outside the default locale showed slugs such as `past` instead of category names, and each locale listed the terms of every other. An export of **Posts** leaves out the translations of categories and tags, so its posts still arrive unlinked. Polylang's internal taxonomies are no longer reported as missing.
  
  Imported terms join their translations that already exist on the site. When a term's existing translations sit in different translation groups, the import stops with a conflict that names them, because existing terms can't be linked. This happens when you import a Polylang site again after importing it with an earlier version: delete the entries, terms, and menus the earlier import created, empty those entries from the trash, then import again.

### Change 206

Applies to: `emdash@1.7.0` (patch)  
Source: [#5092](https://github.com/emdash-cms/emdash/pull/5092)

Fixes several gaps in preview links and the published-only snapshot:
  
  - `POST /_emdash/api/content/{collection}/{id}/preview-url` now requires an API or OAuth token to hold `content:read` as well as `content:write`. A token without `content:read` gets `403 INSUFFICIENT_SCOPE`. Signed-in admin sessions are unaffected.
  - The same endpoint now accepts an `expiresIn` of at most seven days and responds with `400 VALIDATION_ERROR` for a longer, zero, negative, or unrecognized value instead of signing it. The admin uses the one-hour default and is unaffected; API clients that request longer links must ask for `"7d"` or less.
  - Links from that endpoint are now always signed for the entry's database ID, so a link requested by slug no longer opens a different entry that later takes the same slug.
  - The published-only snapshot (`GET /_emdash/api/snapshot` with a preview signature, or without `?drafts=true`) no longer includes SEO metadata or the social image of an unpublished entry whose translation is published, and exports `draft_revision_id` and `scheduled_at` as `NULL` on content rows. Snapshots with `?drafts=true` and backups are unchanged.
  
  Preview links issued before upgrading stay valid until they expire. To end them sooner, rotate the preview secret, then restart or redeploy every serving instance so none keeps using the old secret. When `EMDASH_PREVIEW_SECRET` is set, change it; deleting the `emdash:preview_secret` option has an effect only when no environment override is set. See [Preview secret](https://docs.emdashcms.com/deployment/secrets/#preview-secret) for the rotation steps.

### Change 207

Applies to: `emdash@1.7.0` (patch)  
Source: [#5069](https://github.com/emdash-cms/emdash/pull/5069)

Fixes image fields losing alt text and other media metadata when saving legacy values that contain a URL in `src` without an ID or provider, including images inside repeaters.

### Change 208

Applies to: `emdash@1.7.0` (patch)  
Source: [#5158](https://github.com/emdash-cms/emdash/pull/5158)

Fixes links into the public site on sites that set Astro's `base` (for example `/blog`). These links now include the base instead of 404ing:
  
  - Preview links from the admin and the preview URL API, when they come from the collection's URL pattern or the default `/{collection}/{id}` path. A `pathPattern` in the request or `EMDASH_PREVIEW_PATH_PATTERN` is still used exactly as given.
  - Menu items that point to content, taxonomy terms, and collection archives. Custom menu URLs are unchanged.
  - The admin's View Site, Live View, View published, and calendar View live links.
  - Links you insert with the editor's link picker from now on. Links already saved in your content keep their old paths.
  - URLs returned by the plugin content API's `getPublicUrl()`, for trusted and sandboxed plugins.
  
  If you worked around this, remove the workaround after upgrading, or the base will appear twice:
  
  - A base written into a collection's URL pattern.
  - A template that puts the base in front of `item.url` from `getMenu()`.
  - A plugin that adds the base to what `getPublicUrl()` returns.

### Change 209

Applies to: `emdash@1.7.0` (patch)  
Source: [#5122](https://github.com/emdash-cms/emdash/pull/5122)

Fixes redirects from public raw plugin routes on sites behind a TLS-terminating proxy. The host now checks a plugin's `Location` against the site's public origin from `siteUrl` or `EMDASH_SITE_URL`, not the internal request URL, and treats a value with a scheme, such as `http:other.example/path`, as an absolute URL. As a result, an absolute redirect to the site's public `https://` address is accepted, and one to another host or to the same host over `http://` is refused. When `siteUrl` or `EMDASH_SITE_URL` is set, absolute redirects must use that origin, so use a relative path such as `/thanks` to stay on whichever host served the request. Relative redirects are unaffected.

### Change 210

Applies to: `emdash@1.7.0` (patch)  
Source: [#5120](https://github.com/emdash-cms/emdash/pull/5120)

Fixes `PUT /_emdash/api/content/{collection}/{id}` with `status: "draft"` so it unpublishes a published or scheduled entry the same way `POST .../unpublish` and the `content_update` MCP tool do. The request now needs `content:publish_own` or `content:publish_any`, a `content:beforeUnpublish` hook can reject it, `content:afterUnpublish` hooks run, and the live revision and any pending schedule are cleared. Other fields in the same request are saved first. If the unpublish then fails, the error says the fields were saved, and its `details._rev` is the `_rev` of that save. A draft that still has a live revision or pending schedule from an earlier version is unpublished the same way. On any other draft, `status` is ignored.

### Change 211

Applies to: `emdash@1.7.0` (patch)  
Source: [`46f8a08`](https://github.com/emdash-cms/emdash/commit/46f8a08f611499936ab5b253d85a993bb8c8b1ec)

Updates how `/_image` handles requests on Node.js:
  
  - Images that are not EmDash media go to the image endpoint your adapter configured, so `@astrojs/node` reads bundled images from the build output.
  - Images from other sites are fetched by EmDash itself, without the visitor's request headers, and only from hosts allowed by `image.domains` or `image.remotePatterns`. Every redirect must lead to an allowed host too, and never to an EmDash media route. A fetch that takes longer than 10 seconds answers `504`.
  - With an adapter that does not read images from disk, a bundled image is fetched from your configured `siteUrl` (or `EMDASH_SITE_URL`). Without one, `/_image` answers `404` for it, so set `siteUrl` if you use such an adapter.
  - An SVG opened directly at its `/_image` URL downloads instead of displaying; SVGs in `<img>` tags still render. A cached SVG is only confirmed as current by its `ETag`, not by date.
  - The endpoint processes a limited number of images at once, with separate limits for images fetched from other sites and images read locally. Other requests wait, and when too many are waiting it answers `503` with `Retry-After`.
  - A width or height above 4000 pixels returns the original image for media read from storage, and is scaled down to fit 4000 pixels for other images. For images that are not EmDash media, a width or height that is not a positive number answers `400`.
  - AVIF renditions are served as `image/avif`.
  - With `images: false` or a custom image endpoint, a configured site URL no longer adds the media route to `image.remotePatterns`, so EmDash media renders as a plain `<img>` there.

### Change 212

Applies to: `emdash@1.7.0` (patch)  
Source: [#5060](https://github.com/emdash-cms/emdash/pull/5060)

Fixes extending a saved link over adjacent text producing separate links on the rendered page. Saving now joins adjacent link spans with equivalent options while preserving stored link keys where possible. Existing split links are repaired the next time the content is edited and saved; links separated by unlinked text or with different options remain distinct.

### Change 213

Applies to: `emdash@1.7.0` (patch)  
Source: [`c5877be`](https://github.com/emdash-cms/emdash/commit/c5877be40fb3351bff47e5ce5be41c439ab4f559)

Changes which redirects plugin routes declared with `response: "raw"` can return. A redirect can no longer make the browser repeat a request other than `GET` or `HEAD`: EmDash now answers `500` when a raw route returns `307` or `308` with a `Location` header for such a request, or `301` or `302` for a request other than `POST`.
  
  If a raw route redirects after a form submission or other write, return `303 See Other` instead. The browser follows it with `GET`. Redirects in response to `GET` and `HEAD` requests are unchanged.
  
  The Portable Text block editor no longer follows redirects when it loads select options from a plugin's `optionsRoute`. The route must answer with the options directly. The editor also requests options only when `optionsRoute` is a valid plugin route name, such as `forms/list`, that stays inside the plugin's own routes, and when the plugin ID contains only lowercase letters, digits, `_` and `-`. Otherwise it sends no request and shows the field's static `options`.

### Change 214

Applies to: `emdash@1.7.0` (patch)  
Source: [#5123](https://github.com/emdash-cms/emdash/pull/5123)

Fixes redirect loop detection never finishing when a pattern redirect's destination is matched again by a pattern redirect, such as `/[...path]` → `/moved/[...path]` or `/[...path]` → `/[...path]/[...path]`. Listing redirects, saving a redirect, or analyzing a site package with such a rule ran until the server ran out of memory. Such a chain now counts as a loop: the Redirects page flags the rule, a site import writes it disabled, and a new redirect that leads into the chain is refused. A chain through more than 20 pattern redirects, or one that grows a path past 8,192 characters, is treated the same way.
  
  Saving a redirect whose source has percent-encoded brackets, such as `/posts/%5Bslug%5D`, is no longer refused as a loop when its destination leads through other redirects to a path that the source would match as a pattern.

### Change 215

Applies to: `emdash@1.7.0` (patch)  
Source: [#5117](https://github.com/emdash-cms/emdash/pull/5117)

Fixes two problems with how registry plugin requests handle unusual responses:
  
  - Registry plugin verification, install, update, update checks, and the registry image proxy no longer follow HTTP redirects from the aggregator. A redirect is now reported as an aggregator error. If your `registry` option points at a URL that redirects, change it to the final URL.
  - On Node.js, a registry plugin's icon, banner, screenshot, or bundle host that answers with an HTTP status outside 200–599 no longer stops the server process. The download now fails like any other unavailable artifact.

### Change 216

Applies to: `emdash@1.7.0` (patch)  
Source: [`52d7880`](https://github.com/emdash-cms/emdash/commit/52d78807957158096d8853828096a551f51e1110)

Fixes images on sites that use Astro route caching with a route rule covering `/_image` or the media file route. A `304 Not Modified` answer to one browser's revalidation could be stored by the route cache and served to every visitor until the rule's `maxAge` expired, which broke the image for them. The route cache no longer stores `304` responses on any route, or any response other than `200` from the image endpoint route (`/_image` or your `image.endpoint.route`), such as a `404` for a missing file or an error. This applies whichever image endpoint serves the route, including a custom one.

### Change 217

Applies to: `emdash@1.7.0` (patch)  
Source: [#5093](https://github.com/emdash-cms/emdash/pull/5093)

Fixes sign-in keeping the session ID the browser already had. Signing in with a passkey, magic link, OAuth, Atmosphere, an invite, signup, first-admin setup or external authentication now starts the session under a new ID and removes the previous one from the session store.

### Change 218

Applies to: `emdash@1.7.0` (patch)  
Source: [#5104](https://github.com/emdash-cms/emdash/pull/5104)

Fixes first-admin creation so only one person becomes admin when several first sign-ins happen at the same moment.
  
  - **GitHub, Google, Microsoft, and AT Protocol sign-in during setup:** the first sign-in becomes admin. A sign-in that finishes at the same time is now refused with `signup_not_allowed` instead of creating a second admin. With AT Protocol, only the account that becomes admin receives the email entered in the setup wizard, so another account can no longer be linked to the admin by that email.
  - **Cloudflare Access:** when several people sign in to a new site at once, one becomes admin and the others get the role from their Access groups.
  
  While setup is still open, a sign-in from a new identity is refused once any user exists, matching the passkey setup step.
  
  `@emdash-cms/auth` adds an optional `createUser(user)` function to `canSelfSignup` results. When present, `findOrCreateOAuthUser()` calls it instead of `adapter.createUser()`. If it returns `null`, the sign-in is refused with `signup_not_allowed`.
  
  `@emdash-cms/auth-atproto` now requires `emdash` 1.7.0 or later.

### Change 219

Applies to: `emdash@1.7.0` (patch)  
Source: [#5107](https://github.com/emdash-cms/emdash/pull/5107)

Fixes slug lookups that name no locale picking an arbitrary or lowest-code entry when entries in several locales share the slug.
  
  - `getEmDashEntry` without a locale returns the default locale's published entry. An entry whose ID matches comes before one whose slug equals that ID, and a draft no longer hides a published entry with the same slug.
  - Reads by slug through the REST API, CLI, `EmDashClient` and MCP return the default locale's entry, falling back to the lowest locale code only when the default locale has none.
  - Changes addressed by a slug that exists in more than one locale now fail with `AMBIGUOUS_LOCALE` (400) unless the request names a locale. This covers update, delete, permanent delete, restore, publish, unpublish, schedule, unschedule, discard-draft, duplicate, edit locks, term assignment and plugin editor actions, through REST, the CLI, `EmDashClient` and MCP. Scripts that act on shared slugs without a locale must pass one or use the entry's ID. Changes addressed by ID are unaffected.
  - Restore and permanent delete by slug prefer a trashed entry over a live entry with the same slug.
  
  To name a locale, `emdash content delete`, `publish`, `unpublish`, `schedule` and `restore` now accept `--locale`. The matching `EmDashClient` methods accept a `locale` option, the restore and permanent-delete endpoints accept `?locale=`, and the MCP tools `content_delete`, `content_restore`, `content_permanent_delete`, `content_publish`, `content_unpublish`, `content_schedule`, `content_unschedule` and `content_discard_draft` accept a `locale` argument.

### Change 220

Applies to: `emdash@1.7.0` (patch)  
Source: [`a14daef`](https://github.com/emdash-cms/emdash/commit/a14daef8b034633132ba2d3c7c848ca3a9e9f6ac)

Updates the setup and sign-in APIs on sites that sign in through an external auth provider such as Cloudflare Access. Outside `astro dev`, `POST /_emdash/api/setup/admin`, `/_emdash/api/setup/admin/verify`, and the OAuth and auth-provider sign-in routes under `/_emdash/api/auth/` now answer 400 `NOT_SUPPORTED` on those sites, because users are created by signing in through the external provider. The setup wizard never showed the passkey step in this mode, so only scripts that called these routes directly are affected. If the provider is configured with `autoProvision: false`, turn it on for the first sign-in so that the first admin can be created.

### Change 221

Applies to: `emdash@1.7.0` (patch)  
Source: [#5089](https://github.com/emdash-cms/emdash/pull/5089)

Fixes read-only API responses showing users without `content:read_drafts`, such as subscribers, details of unpublished content:
  
  - `GET /_emdash/api/menus/:name`, `GET /_emdash/api/menus`, and the `menu_get` and `menu_list` MCP tools now leave out menu items that link to draft, scheduled or trashed entries, along with the items nested under them, and count only the remaining items in `itemCount`. Subscribers now get the same items the site renders for visitors.
  - `GET /_emdash/api/content/:collection/:id/terms/:taxonomy` now returns an empty `unresolved` list to these users, because those assignments can come from an unpublished translation. `terms` is unchanged.
  - The content list and single-entry reads, over REST and through the `content_list` and `content_get` MCP tools, no longer return `draftRevisionId`, `version` or `_rev` to these users. Saving or discarding a draft changes these values while the published entry stays the same. These users cannot edit content, so they have no use for `_rev`.
  
  Contributors and above still get the full responses.

### Change 222

Applies to: `emdash@1.7.0` (patch)  
Source: [#5001](https://github.com/emdash-cms/emdash/pull/5001)

Fixes the visual editor placing the caret at the start of an image-first body instead of where you first click in the text.

### Change 223

Applies to: `emdash@1.7.0` (patch)  
Source: [#5161](https://github.com/emdash-cms/emdash/pull/5161)

Fixes LiveSearch result links ignoring the collection's `urlPattern`, which sent root-level pages to URLs such as `/pages/my-page` instead of `/my-page`. Search and autocomplete results now include a resolved `url` with date tokens and locale prefixes. Explicit `routeMap` entries still override the default links. `WebMcpSearch` also uses the resolved URLs, and default search result URLs honor Astro's `trailingSlash` setting.

### Change 224

Applies to: `emdash@1.7.0` (patch)  
Source: [#4889](https://github.com/emdash-cms/emdash/pull/4889)

Fixes stale route caches on Node after scheduled publishing or plugin content actions from hooks and cron tasks. Background purges become available once a non-prerendered request with route caching enabled accesses the EmDash runtime in that process. With `memoryCache()`, publishing invalidates the collection and entry tags so cached listings and articles refresh on the next request rather than waiting for expiry; other server processes retain their own caches until they expire.
  
  With a compatible media cache provider, Node hook/cron media deletes and hourly cleanup also purge removed images once a route-cache-enabled request has accessed the EmDash runtime in that process. This does not enable automatic media caching with `memoryCache()`.

### Change 225

Applies to: `emdash@1.7.0` (patch)  
Source: [#4850](https://github.com/emdash-cms/emdash/pull/4850)

Fixes creating a translation when the collection has a non-translatable reference field. The create failed, and on PostgreSQL the API reported the collection as missing.

### Change 226

Applies to: `emdash@1.7.0` (patch)  
Source: [#5103](https://github.com/emdash-cms/emdash/pull/5103)

Fixes creating a translation and restoring a revision so the permission check uses the same entry the action changes. Both now look up the entry by ID only:
  
  - Creating a translation with `translationOf` (REST and the MCP `content_create` tool) checks edit permission on the entry with that ID. Previously, when that ID was also another entry's slug, the permission was checked against the other entry.
  - Restoring a revision (`POST /_emdash/api/revisions/{id}/restore` and the MCP `revision_restore` tool) checks ownership of the revision's own entry, with the same correction.

### Change 227

Applies to: `emdash@1.7.0` (patch)  
Source: [#4888](https://github.com/emdash-cms/emdash/pull/4888)

Fixes `emdash seed --validate` accepting unsupported repeater sub-field types. Invalid or missing types and non-object sub-field entries now produce an error identifying the sub-field instead of reporting the seed as valid. These errors also prevent the seed from being applied.

### Change 228

Applies to: `emdash@1.7.0` (patch)  
Source: [#4828](https://github.com/emdash-cms/emdash/pull/4828)

Fixes `emdash-env.d.ts` declaring the same type name twice when a name generated for a blocks field or one of its block types matched a collection's interface name, another generated block name, or a type imported from `emdash`. For example, a `content` blocks field on `pages` next to a `page_content_blocks` collection declared `PageContentBlock` twice, and one of the two silently took the other's type. The clashing declaration now gets a number suffix, such as `PageContentBlock2`, and `.emdash/types.ts` uses the same names. Collection interface names, and generated block names that don't clash, stay the same.

### Change 229

Applies to: `emdash@1.7.0` (patch)  
Source: [#5097](https://github.com/emdash-cms/emdash/pull/5097)

Fixes the WordPress import wizard accepting a "Connect with WordPress" approval that it did not start. The wizard now sends a one-time value through WordPress, and `GET /_emdash/api/import/wordpress-plugin/callback` sends the admin back to the wizard without connecting unless that value returns within ten minutes. The callback also requires the `import:execute` permission, like the other import routes. When WordPress does not approve the connection, or the approval expires, the wizard now shows a message and its starting screen so the admin can reconnect.

### Change 230

Applies to: `emdash@1.7.0` (patch)  
Source: [#5097](https://github.com/emdash-cms/emdash/pull/5097)

Fixes the exported `wxrSource` import source treating password-protected WordPress posts as published. Such posts now have the status `private`, so they import as drafts, as they do in the admin and CLI WordPress importers, and they are left out when `includeDrafts` is false.

### Change 231

Applies to: `emdash@1.7.0` (patch)  
Source: [#4927](https://github.com/emdash-cms/emdash/pull/4927)

Fixes MCP schema tools to accept URL and repeater fields, widget configuration and field sort order on creation, and collection admin settings, visibility and sidebar order on update. Adds `schema_reorder_fields` to reorder a collection's fields in one call.
  
  `schema_create_field` now creates reference fields the same way as the REST API: set `validation.targetCollection` to create a relation, or `validation.relation` to bind an existing one. The older `options.collection` target remains accepted and now also creates a relation. A reference field with neither a target collection nor an existing relation is now rejected with `VALIDATION_ERROR` instead of being created without a relation.

### Change 232

Applies to: `emdash@1.6.0` (minor)  
Source: [#4626](https://github.com/emdash-cms/emdash/pull/4626)

Adds draft access for trusted content editor panels. A native plugin's panel receives `editorDraft` beside `entry`. `editorDraft.get()` reads the values open in the editor, including unsaved changes: the field values, the slug, and the SEO title and meta description, with their definitions and a revision. `editorDraft.patch(operations, { expectedRevision })` sets or clears them in the form without saving the entry. The editor refuses the patch when any of those values changed after the revision was read. A translation or excerpt panel can therefore read the current draft and put its results back for the user to review, without overwriting edits made while it worked. The SEO panel saves patched SEO values the way it saves typed ones, so they take effect at once. `editorDraft` is `undefined` on older versions. The React admin extensions guide covers the rules and has an example.
  
  Draft patches from sandboxed editor panels and actions (`admin.editor-draft:patch`) change too:
  
  - A patched rich text field shows the patched document. Before, it kept showing the old document, and the next keystroke there wrote the old document back over the patch.
  - In collections with revisions, the first save that includes a patch keeps the draft revision it replaces, autosaves included, so the values from before the patch can be restored. With collaborative editing on, the room's saves don't keep it.
  - A sandboxed patch with rich text that the editor can't load is refused with the "Plugin changes were not applied" message, and the form is left unchanged.
  - The "Plugin changes were not applied" message shows as a toast. Before, it was a banner that stayed above the fields after the user moved on.
  
  Field descriptors in the admin manifest include the field's schema `type`, which tells apart types that share an editor `kind`, such as `slug` and `string`.

### Change 233

Applies to: `emdash@1.6.0` (patch)  
Source: [#4970](https://github.com/emdash-cms/emdash/pull/4970)

Fixes object-cache page-render failures on Cloudflare Workers after a request is cancelled. Deferred work now uses Workers' lifetime extender even with injected or vendored Astro adapters, such as Alchemy, and shared cache operations that reject after their owning request ends use their existing non-fatal fallbacks instead of failing the render. Node deployments keep the existing fire-and-forget behavior.

### Change 234

Applies to: `emdash@1.6.0` (patch)  
Source: [#4760](https://github.com/emdash-cms/emdash/pull/4760)

Reduces D1 rows read by search and autocomplete on cold Workers isolates by skipping full row-count verification of existing search indexes. Missing indexes and indexes left empty by an interrupted rebuild are still repaired automatically. Partially populated indexes are no longer detected automatically; to repair one, send a `POST /_emdash/api/search/rebuild` request as an Admin (`search:manage` permission), with `X-EmDash-Request: 1` and a JSON body such as `{"collection":"articles"}`. Bearer tokens also require the `admin` scope. See [search index recovery](https://docs.emdashcms.com/reference/rest-api/#search-index-recovery) for the complete request and verification steps.

### Change 235

Applies to: `emdash@1.6.0` (patch)  
Source: [#4999](https://github.com/emdash-cms/emdash/pull/4999)

Stops the first request to a fresh isolate or process from writing to the database to release stale plugin cron locks. Scheduled maintenance (the Cloudflare Cron Trigger or the Node scheduler) still releases them on every run, so cold anonymous page views on D1 no longer go to the primary for this write.

### Change 236

Applies to: `emdash@1.6.0` (patch)  
Source: [#4994](https://github.com/emdash-cms/emdash/pull/4994)

Fixes cached detail-page 404s staying stale after the missing entry is published. `getEmDashEntry` now returns the collection tag in `cacheHint` when no entry is found, so publishing the entry purges the cached 404. An entry found in the requested locale keeps only its own id and reference tags. An entry served from a fallback locale, or stored under a legacy locale code such as `en-US`, also carries the collection tag. On a site whose page passes no other cache hint, this can make a 404 cacheable for up to 60 seconds even without a route rule. To keep misses uncached, see [Error responses](https://docs.emdashcms.com/deployment/route-caching/#error-responses).
  
  #### Upgrading
  
  Pass the `getEmDashEntry` hint to `Astro.cache.set()` before rewriting to `/404`, as the templates now do, so the cached 404 is purged when the entry is published.

### Change 237

Applies to: `emdash@1.6.0` (patch)  
Source: [#4935](https://github.com/emdash-cms/emdash/pull/4935)

Fixes external authentication, such as Cloudflare Access, saving a role level that EmDash doesn't define (anything other than 10, 20, 30, 40 or 50) to the user record. Such a record made every later sign-in by that user fail. EmDash now refuses a sign-in with an undefined role level and leaves the user record unchanged.
  
  A user record that already holds an undefined role level is not repaired automatically: that user still can't sign in after upgrading. Correct the provider's role mapping, then set the user's `role` column in the `users` table to one of the defined levels.

### Change 238

Applies to: `emdash@1.6.0` (patch)  
Source: [#4864](https://github.com/emdash-cms/emdash/pull/4864)

Fixes allowed-domain self-signup failing with "Setup already complete" when creating a passkey on a site that has finished setup.

### Change 239

Applies to: `emdash@1.6.0` (patch)  
Source: [#4967](https://github.com/emdash-cms/emdash/pull/4967)

Fixes published Portable Text code blocks so keyboard users can focus and scroll them horizontally, with a visible focus indicator and an accessible name based on the filename or language.

### Change 240

Applies to: `emdash@1.6.0` (patch)  
Source: [#4935](https://github.com/emdash-cms/emdash/pull/4935)

Fixes the Node image endpoint returning a 500 for EmDash media that Astro's image service can't optimize. The endpoint now passes Astro's logger to the image service, so the service logs its warning and serves the original image.

### Change 241

Applies to: `emdash@1.6.0` (patch)  
Source: [#4947](https://github.com/emdash-cms/emdash/pull/4947)

Fixes searches in the admin Media Library and media picker failing on Cloudflare D1 for long search terms, including multibyte text, and fixes the same limit in folder search. Media search also matches storage keys and media IDs, and accepts pasted media file URLs. Short terms may return more results because they can match keys and IDs as well as filenames.

### Change 242

Applies to: `emdash@1.6.0` (patch)  
Source: [#4935](https://github.com/emdash-cms/emdash/pull/4935)

Corrects the types of the `Astro.locals.emdash` handlers to match what they return and accept.
  
  - A handler result now narrows on `success`, so `result.data` is typed after an `if (result.success)` check. `result.data?.…` and `result.error?.…` still work without narrowing.
  - `handleContentGet` and `handleRevisionGet` type the standard properties of `item`, such as `status`, `data`, and `createdAt`. Other properties still read as `unknown`. Code that deletes a required property, such as `delete item.draftRevisionId`, or assigns an `unknown` value to `item.data` no longer type-checks. Use destructuring to drop a property (`const { draftRevisionId, ...rest } = item`), or cast `item` to `Record<string, unknown>` first.
  - `handleMediaList`, `handleMediaGet`, `handleMediaCreate`, `handleMediaUpdate`, and `handleCommentModerate` describe their result data.
  - `handleMediaUpload` requires `base64` and `contentType` and no longer lists a `url` option, which it never supported.

### Change 243

Applies to: `emdash@1.6.0` (patch)  
Source: [#4194](https://github.com/emdash-cms/emdash/pull/4194)

Fixes `search()` ranking so full-title phrase matches and titles matching every query term appear before body-only matches, even in small collections or on short result pages. Within title-term matches, shorter titles rank before higher scores.
  
  `search()` scores are now normalized to 0–1 within each collection instead of returning raw BM25 magnitudes, including searches restricted to one collection. Title-match tiers take precedence over scores. Preserve the returned result order and review any custom score thresholds when upgrading. `searchCollection()` keeps its raw scores and score-based ordering.

### Change 244

Applies to: `emdash@1.6.0` (patch)  
Source: [#4238](https://github.com/emdash-cms/emdash/pull/4238)

Fixes literal heading and list markers, such as `# Title` and `1. item`, turning into Markdown blocks when rich text is read and written back through the CLI, MCP content tools, `EmDashClient` or `portableTextToMarkdown` from `emdash/client`. Markdown output now escapes these markers at the start of paragraph lines, including lines after a hard break, and escapes setext underlines such as `---` and `===` and table delimiter rows such as `| --- | --- |`.

### Change 245

Applies to: `emdash@1.6.0` (patch)  
Source: [#5010](https://github.com/emdash-cms/emdash/pull/5010)

Improves search and autocomplete latency across multiple collections on D1 when query coalescing is enabled. Reduces first-search index health checks to a small number of database round trips while preserving automatic repair of missing or empty indexes.

### Change 246

Applies to: `emdash@1.6.0` (patch)  
Source: [#4840](https://github.com/emdash-cms/emdash/pull/4840)

Fixes duplicate layout queries when anonymous public pages call `Astro.rewrite()`, such as rewriting an unknown slug to `/404`. The rewritten page reuses the original request's cached reads and prefetched layout data. Previews, edit mode, and requests carrying session cookies or authorization headers continue to use fresh request contexts.

### Change 247

Applies to: `emdash@1.6.0` (patch)  
Source: [#4910](https://github.com/emdash-cms/emdash/pull/4910)

Fixes `<Comments>` dates to use the site's Timezone setting instead of the server's timezone, including dates on threaded replies. Missing or invalid timezone settings use UTC, including on Node.js servers configured with a different local timezone. Set the site's Timezone to keep dates in your preferred timezone.

### Change 248

Applies to: `emdash@1.6.0` (patch)  
Source: [#4871](https://github.com/emdash-cms/emdash/pull/4871)

Fixes visual editing creating an unwanted draft when clicking into an unchanged Portable Text field that ends in a list, image, heading, blockquote, HTML block, or plugin block, then leaving the field or page.

### Change 249

Applies to: `emdash@1.6.0` (patch)  
Source: [#4960](https://github.com/emdash-cms/emdash/pull/4960)

Fixes concurrent content saves failing with hung-request errors on Cloudflare Workers when updating media usage. Later saves can also recover if an earlier request was cancelled while holding a media-usage lock, rather than leaving writes to the collection stuck until the isolate restarts. A save may wait up to a minute before reclaiming an abandoned lock.

### Change 250

Applies to: `emdash@1.6.0` (patch)  
Source: [#4857](https://github.com/emdash-cms/emdash/pull/4857)

Fixes layout prefetching on anonymous multilingual Astro pages to load menus and taxonomy terms in the page's locale, avoiding duplicate reads when layouts request that locale explicitly. Sites with a single configured locale, or no i18n configuration, keep their existing prefetch behavior.
  
  On non-default-locale pages, implicit `getMenu()` and `getTaxonomyTerms()` calls still return default-locale data, but now load it separately from the page-locale prefetch. This increases reads for implicit-locale layouts and EmDash's built-in menu widgets on translated pages, including pages whose other navigation already passes an explicit locale. Menu widgets retain their default-locale output; this patch does not change which content they render. Layouts intended to render translated navigation should pass `{ locale: Astro.currentLocale }` to these helpers to reuse the prefetched data.

### Change 251

Applies to: `emdash@1.6.0` (patch)  
Source: [#4890](https://github.com/emdash-cms/emdash/pull/4890)

Fixes built-in search endpoints on PostgreSQL, including Hyperdrive, so they report `503 SEARCH_UNAVAILABLE` instead of returning generic errors or misleading empty results. PostgreSQL search is still unavailable; use a SQLite-family database with FTS5 for built-in full-text search. The editor's link picker explains that content search is unavailable and suggests pasting a URL, without retrying the unsupported search or blaming the network connection.

### Change 252

Applies to: `emdash@1.6.0` (patch)  
Source: [#4837](https://github.com/emdash-cms/emdash/pull/4837)

Fixes two Astro warnings on static sites: the `Astro.request.headers` warning on prerendered pages and the `cache.set()` warning on 404s when no route cache provider is configured.

### Change 253

Applies to: `emdash@1.6.0` (patch)  
Source: [#4805](https://github.com/emdash-cms/emdash/pull/4805)

Fixes the Users page showing “Last Login: Never” after magic-link, OAuth (including AT Protocol), or external-provider sign-in. Successful sign-ins now record a login time independently of passkeys, while existing passkey login history remains visible. Previously unrecorded logins appear after the next sign-in; refreshing an existing session does not record a new login.
  
  EmDash migrates the database automatically. Existing standalone Kysely auth-adapter databases continue to report passkey history without requiring a schema change.

### Change 254

Applies to: `emdash@1.6.0` (patch)  
Source: [#4812](https://github.com/emdash-cms/emdash/pull/4812)

Prevents SQLite from creating a blank database when the main file is missing but its `-wal` or `-shm` file remains, protecting committed content still in the write-ahead log. EmDash refuses the open and logs an error without changing these files. Stop the server and restore the original main file before restarting. This cannot recover data already overwritten by an earlier startup.
  
  To intentionally discard all local SQLite data and start fresh, stop all processes using the database and delete `data.db`, `data.db-wal`, and `data.db-shm` (substitute your configured database path). Reset scripts that delete only `data.db` must also remove its sidecars.

### Change 255

Applies to: `emdash@1.6.0` (patch)  
Source: [#4992](https://github.com/emdash-cms/emdash/pull/4992)

Allows content-miss 404s on public page routes with active cache options to be served from the cache for up to 60 seconds, instead of rendering on every request. With a route-cache provider configured, a tags-only hint from the 404 page or its layout can activate this behavior even without a route rule. Shorter lifetimes and explicit cache opt-outs are preserved, and stale-while-revalidate is disabled for these responses.
  
  Keep the collection or taxonomy tag on the route rule so publishing the missing entry or saving the missing term purges its cached 404. Previously these responses were never cached. Sites whose rules lack the matching tag can now serve a stale 404 until its short lifetime expires; a failed purge has the same effect. Shipped template layouts supply settings and menu hints, not the missing content's collection or taxonomy tag, so their misses can remain cached after publication until this lifetime expires. To restore uncached misses, call `Astro.cache.set(false)` in the 404 page's frontmatter (or the miss branch for a directly returned 404), and skip any later layout calls that re-enable caching.
  
  Cached 404 hits no longer reach the origin, so the admin's 404 hit counts exclude those requests. URLs that match no Astro route, internal paths, and paths ending in a file extension are unchanged.

### Change 256

Applies to: `emdash@1.6.0` (patch)  
Source: [#4926](https://github.com/emdash-cms/emdash/pull/4926)

Fixes repeated `getEmDashEntry()` calls with the same arguments issuing duplicate database reads within a request, so layouts and blocks can share a singleton entry read. As with `getEmDashCollection()`, identical calls in one request now share the same result object, so copy entry data before modifying it.

### Change 257

Applies to: `emdash@1.6.0` (patch)  
Source: [#4868](https://github.com/emdash-cms/emdash/pull/4868)

Fixes media replacements in the admin not triggering `media:afterUpload`, so upload plugins can process replaced files and send audit-log and webhook notifications.

### Change 258

Applies to: `emdash@1.6.0` (patch)  
Source: [#4965](https://github.com/emdash-cms/emdash/pull/4965)

Fixes `EmDashClient` errors losing plain-text response bodies from runtimes and proxies. Non-JSON error messages now include the first 500 characters of the trimmed body, falling back to the HTTP status text or status code when the body is empty or unreadable.

### Change 259

Applies to: `emdash@1.6.0` (patch)  
Source: [#4964](https://github.com/emdash-cms/emdash/pull/4964)

Fixes exact redirect rules for paths with file extensions, such as `/old/report.pdf`, being saved but never applied. A file request also matches an exact rule saved with a trailing slash. Only exact rules apply to file requests; named and catch-all patterns do not redirect them. File requests are not recorded in the 404 log.

### Change 260

Applies to: `emdash@1.6.0` (patch)  
Source: [#4972](https://github.com/emdash-cms/emdash/pull/4972)

Fixes PostgreSQL detection during `astro dev` with Cloudflare Hyperdrive, so plugin storage queries and index creation no longer fail with `function json_extract(text, unknown) does not exist` when Vite loads separate copies of Kysely.

### Change 261

Applies to: `emdash@1.6.0` (patch)  
Source: [#4929](https://github.com/emdash-cms/emdash/pull/4929)

Fixes image sub-fields in repeaters ignoring `validation.allowedMimeTypes` in the media picker and during upload, including repeaters inside block types. Configure the image sub-field through a seed, the schema API, or code to opt into formats such as SVG without changing the global upload allowlist. Editing a repeater in Content Types preserves its configured sub-field allowlists.

### Change 262

Applies to: `emdash@1.6.0` (patch)  
Source: [#4976](https://github.com/emdash-cms/emdash/pull/4976)

Fixes sitemap `lastmod` dates staying unchanged after live SEO metadata edits, including SEO title changes. Sitemap entries and the sitemap index now use the later content or SEO modification date. Saving unchanged SEO settings does not advance the date.

### Change 263

Applies to: `emdash@1.5.0` (minor)  
Source: [#4628](https://github.com/emdash-cms/emdash/pull/4628)

Adds **Settings > Sidebars**, where each admin user hides and reorders entries in the admin navigation and sections in the content editor's settings sidebar. Every role can open it from the user menu. The layout is saved to the user's account, so it follows them to every browser, and it changes nobody else's sidebars.
  
  - Navigation entries move within their group or folder. Dashboard always stays first and visible. `admin.hiddenNavItems` still hides entries for everyone, and those entries don't appear on the page.
  - The editor sidebar order applies to every collection and to new entries. Publish can move but can't be hidden.
  - Reset restores a list's default and offers Undo.
  
  The editor settings sidebar no longer shows a drag handle on each section. A **Customize sidebar** link after the last section opens the new page, and a pencil at the bottom of the navigation does too. Section orders that the drag handles saved in a browser are not carried over, so every user starts from the default order.
  
  `GET /_emdash/api/auth/me` returns the stored layout as `adminLayout`, or `null`. `POST /_emdash/api/auth/me` accepts `{ "action": "setAdminLayout", "adminLayout": { ... } }` to replace it, or `"adminLayout": null` to remove it. A layout is limited to 200 IDs per list and 16 KB.
  
  Browser tests that used the editor sections' "Drag to reorder …" buttons need to change, because those buttons no longer exist. Byline reorder handles are unchanged.

### Change 264

Applies to: `emdash@1.5.0` (minor)  
Source: [#4641](https://github.com/emdash-cms/emdash/pull/4641)

Adds type checking for `emdash()` options in `astro.config.mjs`. A value of the wrong type, such as `mcp: "yes"`, `maxUploadSize: "10MB"` or `toolbar: "always"`, now stops `astro dev`, `astro build` and `astro sync` with one error that lists each invalid option by its path, for example `→ at mcp`. Before, these values loaded without an error and failed later or were silently ignored. Adapter, plugin and provider descriptors are checked only for their outer shape, and `registry`, `migrations`, `middleware`, `admin.locales` and `admin.hiddenNavItems` keep their existing errors.
  
  An unrecognized top-level option still loads, but EmDash now logs a warning. When the name is close to a known option, the warning suggests it, so `sitUrl` points to `siteUrl`.
  
  #### What should I do?
  
  If the config fails to load after upgrading, fix each option named in the error, for example change `mcp: "true"` to `mcp: true`. The check can't be turned off. Configurations that match the documented option types are not affected.

### Change 265

Applies to: `emdash@1.5.0` (minor)  
Source: [#4730](https://github.com/emdash-cms/emdash/pull/4730)

Adds support for `publishedAt`, `createdAt`, and `updatedAt` as a collection's `dateField`, so editors can see and sort by publication dates without duplicating system timestamps in a custom field. Choose **Date column source** in the existing content type's settings, or set `dateField` through the collection update API or a seed file.
  
  Collections without a configured `dateField` still show and sort by last-updated. Entries with a missing or invalid configured date display their last-updated date, while sorting uses the configured source.

### Change 266

Applies to: `emdash@1.5.0` (minor)  
Source: [#3307](https://github.com/emdash-cms/emdash/pull/3307)

Adds a `formats` prop to the `Image` component from `emdash/ui`, so sites can serve modern image formats with a fallback.
  
  List the formats in order of preference. With more than one entry, the component renders a `<picture>` element: the earlier entries become `<source>` elements and the last entry becomes the fallback `<img>`. Without `fallbackFormat`, a single entry renders one `<img>` in that format.
  
  ```astro
  <Image image={post.data.featured_image} width={1200} height={675} formats={["avif", "webp"]} />
  ```
  
  The optional `fallbackFormat` prop sets the format of the `<img>` and keeps every `formats` entry as a `<source>`. The `quality` prop applies to every format the component renders. `formats` only applies to images optimized by the site's image service; images from external media providers keep the provider's own URLs. Without `formats`, the output is unchanged.

### Change 267

Applies to: `emdash@1.5.0` (minor)  
Source: [#4213](https://github.com/emdash-cms/emdash/pull/4213)

Reduces CPU usage during image upload confirmation by generating placeholders from small browser thumbnails instead of decoding full-resolution originals. For browser-decodable images, the admin now sends thumbnails fitting a 64-pixel box with both signed and direct uploads, and the visual-editing toolbar sends one with every direct upload. This also enables blurhash and dominant-color placeholders for browser-decodable formats such as WebP and AVIF, which previously had none. New uploads and imports no longer generate placeholders for transparent images, including PNGs, so placeholder backgrounds do not show through transparent areas. Existing media keeps its stored placeholders. Image dimensions, upload validation, content hashing, and responsive image variants remain unchanged.
  
  Adds the `imagePlaceholders` configuration option, defaulting to `true` on every runtime, including Cloudflare Workers. This is one site-wide switch for every upload and import: setting it to `false` skips all blurhash and dominant-color generation, including from client thumbnails. WordPress imports, MCP uploads, plugin uploads, and custom clients without thumbnails still decode originals when placeholders are enabled, so sites with constrained CPU budgets may choose to turn this switch off.
  
  Custom clients can send an optional `{ thumbnail: { contentType, data } }` in `POST /_emdash/api/media/{id}/confirm`. Confirm thumbnails accept JPEG or PNG, at most 32,768 base64 characters and 4,096 decoded pixels. Unusable thumbnails omit the placeholder rather than falling back to decoding the original. Thumbnails also work when originals exceed the 8 MiB download cap; supply the original `width` and `height` to record dimensions in that case.

### Change 268

Applies to: `emdash@1.5.0` (minor)  
Source: [#4728](https://github.com/emdash-cms/emdash/pull/4728)

Adds `$media.file` to seed files so local images can be imported without serving them over HTTP or disabling URL SSRF protection. Use `{ "$media": { "file": "assets/photo.jpg" } }` with an image next to the seed at `assets/photo.jpg`.
  
  The CLI and Astro setup resolve files relative to the selected seed file's directory. Programmatic callers must supply `mediaBasePath` and a storage adapter. Supply exactly one non-null `url` or `file`; null values are treated as absent, and references that supply both sources are skipped. File paths must stay within that directory, including symlink targets. Local files require a Node.js filesystem at seed-apply time and are not bundled for deployment; Astro setup requires the seed directory at its build-time path. `skipMediaDownload` skips local files rather than creating external URLs for them.

### Change 269

Applies to: `emdash@1.5.0` (minor)  
Source: [#4729](https://github.com/emdash-cms/emdash/pull/4729)

Adds the `no-scheduling` collection support flag to disable creating or changing schedules in the content editor, calendar, and scheduling API. Scheduling remains enabled by default, and existing schedules continue to run and can be removed.
  
  To disable scheduling, add `no-scheduling` to the collection's `supports` in a seed file, or update an existing collection through `PUT /_emdash/api/schema/collections/{slug}` or the `schema_update_collection` MCP tool. For example, a collection with drafts and revisions can use:
  
  ```json
  { "supports": ["drafts", "revisions", "no-scheduling"] }
  ```
  
  Preserve the collection's other support values when updating its list. There is no Content Type editor checkbox for this flag, but saving in that editor preserves it.
  
  If you previously omitted `scheduling` expecting scheduling to be disabled, add `no-scheduling` instead. The legacy `scheduling` value is deprecated and has no effect; it remains accepted for compatibility and can be removed from seed files. If both values are present, `no-scheduling` takes precedence. Sites that want to keep scheduling enabled do not need to change anything.
  
  WordPress imports into a collection with `no-scheduling` keep future-dated posts as drafts and report a scheduling error for each such post.

### Change 270

Applies to: `emdash@1.5.0` (minor)  
Source: [#4668](https://github.com/emdash-cms/emdash/pull/4668)

Adds recovery revisions, which keep a copy of an editor's unsaved fields in an entry's revision history without changing the entry. Save one with `POST /_emdash/api/content/{collection}/{id}/revisions` and a body of `{ "data": { ... }, "slug": "..." }`, where `slug` may be `null`.
  
  - The route needs a signed-in session, not an API token, and edit access to the entry. It works for entries in Trash, accepts up to 1.9 MB of fields, and responds with the new revision's `id`.
  - The revision is stored as sent, without field validation or `content:beforeSave`, and changes neither the draft nor the published version. Restoring it saves its fields and slug as an edit by the restoring user, so validation and `content:beforeSave` run then.
  - Site export leaves recovery revisions out.

### Change 271

Applies to: `emdash@1.5.0` (minor)  
Source: [#4637](https://github.com/emdash-cms/emdash/pull/4637)

Fixes autosave deleting versions saved with **Save**, and names everyone who edited each version in revision history.
  
  - An autosave replaces the previous version only when that version is also an autosave. A version saved with **Save**, or one EmDash creates itself, such as the draft copy an unpublish leaves, stays in **Revisions**.
  - Each version names everyone who edited it since the version before it, such as "Ana, Ben, and 1 other person", and marks its changes in a neutral color when several people edited it. The publish confirmation names everyone who edited the entry since the published version.
  - `GET /_emdash/api/content/{collection}/{id}/revisions` and the MCP `revision_list` tool return `editedBy` on each version: the people who edited it, latest first, as `{ id, name }`, with `null` for an account that no longer exists. `null` means the version names only its `author`.
  - `GET /_emdash/api/content/{collection}/{id}/revisions/editors?since={revisionId}` returns everyone who edited the entry in the versions newer than `since`, newest first and once each, in the same shape. Without `since`, it returns everyone who edited the entry. It requires `content:read_drafts`.
  - `content:beforeSave` and `content:afterSave` events include `editedBy`, the IDs of the users whose edits the save holds, latest first. A save with an `actor` lists only that user. A hook that checks the actor's role before accepting content should check everyone in `editedBy`.
  
  A migration adds two nullable columns, `kind` and `edited_by`, to the `revisions` table. Existing versions are not backfilled: they name only their author, and autosave never replaces them. Site transfer leaves both columns out, so transferred versions also name only their author. Once a site has run the migration, earlier EmDash versions can't export it or import into it with site transfer.

### Change 272

Applies to: `emdash@1.5.0` (minor)  
Source: [#3716](https://github.com/emdash-cms/emdash/pull/3716)

Adds a staging mode that keeps a site out of search engines until it goes live. Sites created through setup, whether in the setup wizard or by a script that calls the setup API, start in staging:
  
  - Pages that render `<EmDashHead>` get a `noindex, nofollow` robots tag, which overrides SEO panel and plugin robots values. Templates without `<EmDashHead>` don't get the tag.
  - `/robots.txt` keeps its usual content so crawlers can read the tag, and isn't cached while the site is in staging.
  - The admin header shows a **Staging** badge.
  
  To go live, an administrator selects **Go live** in **Settings > General > Site Status**, sends `{ "staging": false }` to the settings API, or uses the MCP `settings_update` tool. **Switch back to staging** hides the site again. Staging is visibility only: visitors can still open every page.
  
  Existing sites are not affected: a site without the setting is live. Site transfer and `emdash export-seed` don't copy the staging status.

### Change 273

Applies to: `emdash@1.5.0` (minor)  
Source: [#2156](https://github.com/emdash-cms/emdash/pull/2156)

Adds a built-in SMTP email provider. It delivers through any standard SMTP server, such as Brevo, Office 365, Fastmail, Amazon SES or a self-hosted Postfix, on Node and on Cloudflare Workers with the `nodejs_compat` flag.
  
  #### Configure
  
  Choose **SMTP** under Settings → Email, or set environment variables:
  
  - Required: `EMAIL_SMTP_HOST`, `EMAIL_SMTP_USER` and `EMAIL_SMTP_PASS`.
  - Optional: `EMAIL_SMTP_PORT` (587 when empty), `EMAIL_SMTP_SECURE`, `EMAIL_SMTP_FROM`, `EMAIL_SMTP_FROM_NAME`, `EMAIL_SMTP_FROM_EMAIL` and `EMAIL_SMTP_REPLY_TO`.
  
  Without a sender address, the username is used as the sender, so the admin requires a sender email when the username is not an email address (for example an Amazon SES or SendGrid key). Settings saved in the admin take precedence over environment variables and apply without a restart. Saving them requires `EMDASH_ENCRYPTION_KEY`, which encrypts the password in the database. Changing the host or username requires entering the password again.
  
  Port 465 uses implicit TLS and port 587 uses STARTTLS. The provider verifies the server certificate, never signs in before TLS is established, and signs in with `AUTH PLAIN` or `AUTH LOGIN`, whichever the server offers. Port 25 is refused. Invalid environment variables are ignored with a warning in the server log.
  
  #### Provider selection
  
  Settings → Email now has a provider dropdown that lists SMTP and any installed email plugins. When its environment variables are set, SMTP delivers email unless an email plugin is active or another provider is selected. Without them, SMTP is used only after you select it. A site with a single email plugin still selects that plugin automatically. In `astro dev`, the console provider is used only when no other email provider is active, and that choice is no longer saved to the database.
  
  **Send test email** now shows the SMTP server's error, for example a rejected login, instead of a generic failure.
  
  #### API
  
  `GET /_emdash/api/settings/email` also reports the SMTP settings, without the password. The new `PUT /_emdash/api/settings/email` saves SMTP settings together with the selected provider, or selects a plugin provider. `PUT` with `{ "provider": "smtp" }` and no settings selects SMTP from its saved settings or environment variables. Sending a test email with `POST /_emdash/api/settings/email` returns SMTP delivery errors with status 502.

### Change 274

Applies to: `emdash@1.5.0` (patch)  
Source: [#3066](https://github.com/emdash-cms/emdash/pull/3066)

Accepts BMP images in the Media Library. Uploads through the admin, the media API, and the MCP `media_upload` tool no longer fail with `File type not allowed`. BMP files show as thumbnails in the upload dialog, are included in the "Images" preset of the allowed file types editor, and are displayed in the browser instead of downloaded. Fields with their own `allowedMimeTypes` can list them as `.bmp`.

### Change 275

Applies to: `emdash@1.5.0` (patch)  
Source: [#3707](https://github.com/emdash-cms/emdash/pull/3707)

Fixes the admin manifest so the logo selected in Site Settings appears in the admin branding when no logo is configured directly in `admin.logo`.

### Change 276

Applies to: `emdash@1.5.0` (patch)  
Source: [#4631](https://github.com/emdash-cms/emdash/pull/4631)

Reduces database queries on pages that render the same byline more than once in a single request, such as several `getEmDashCollection()` lists or a `getEmDashEntry()` page with a related-posts list, when byline custom fields are defined. Each byline's custom field values are now loaded once per request instead of once per list, including when several lists render at the same time.

### Change 277

Applies to: `emdash@1.5.0` (patch)  
Source: [#4237](https://github.com/emdash-cms/emdash/pull/4237)

Fixes the command `emdash login` suggests after "Device Flow is not available for this instance.", such as on a site that uses Cloudflare Access for sign-in. The suggested `emdash --token` command failed with "Unknown command"; the hint now shows `emdash schema list --url <url> --token <token>`, and when login got past Cloudflare Access with `--header` flags, `EMDASH_HEADERS` or cloudflared, it also says how to pass that access with each command.

### Change 278

Applies to: `emdash@1.5.0` (patch)  
Source: [#4340](https://github.com/emdash-cms/emdash/pull/4340)

Fixes `EmDashClient` so migration scripts can keep an entry's original dates: `create()` accepts `publishedAt` and `createdAt`, and `update()` and `publish()` accept `publishedAt`. The content API already accepted these fields for users with `content:publish_any`, but the client's types rejected them and `update()` and `publish()` did not send them.

### Change 279

Applies to: `emdash@1.5.0` (patch)  
Source: [#4339](https://github.com/emdash-cms/emdash/pull/4339)

Fixes the `MediaItem` type returned by `EmDashClient` so it describes the media items the API sends. `storageKey`, `status`, `contentHash`, `blurhash`, `dominantColor` and `authorId` are now typed, and `mediaList()` and `mediaUpload()` return items with their file `url`.
  
  Code that reads these items may need small type changes; runtime values are unchanged:
  
  - `key` and `updatedAt` are removed. The API never returned them, so they were always `undefined`. Read `item.storageKey`, or use `item.url` to link to the file.
  - `size`, `width`, `height`, `alt` and `caption` are typed `T | null` instead of optional `T`, because the API sends `null` when they are unset. Use `item.alt ?? undefined` where a `string | undefined` is expected.

### Change 280

Applies to: `emdash@1.5.0` (patch)  
Source: [#4603](https://github.com/emdash-cms/emdash/pull/4603)

Fixes the Columns and Cover blocks dropping everything inside them except text. Images, buttons, galleries, embeds, tables and other blocks inside a column or a cover now render on the site, with the same components EmDash's `PortableText` uses elsewhere.

### Change 281

Applies to: `emdash@1.5.0` (patch)  
Source: [#4575](https://github.com/emdash-cms/emdash/pull/4575)

Fixes dark mode styling across `Comments` and `CommentForm` components under `.dark`:
  
  - Updates `Comments` to use a dark border color (`[#374151](https://github.com/emdash-cms/emdash/issues/374151)`, overridable via `--ec-comment-border-color-dark`) for separators and reaction buttons.
  - Inverts `.ec-comment-form-submit` in dark mode (`#f3f4f6` background, `[#111827](https://github.com/emdash-cms/emdash/issues/111827)` text, overridable via `--ec-form-submit-bg-dark` and `--ec-form-submit-color-dark`) for high contrast against dark backgrounds.
  - Fixes `.ec-comment-user-info` retaining a light border color in dark mode by applying `border-color: var(--ec-form-user-border-dark, #4b5563)`.

### Change 282

Applies to: `emdash@1.5.0` (patch)  
Source: [#4098](https://github.com/emdash-cms/emdash/pull/4098)

Fixes generating a taxonomy term slug on Cloudflare D1 when the slug derived from the term's name is already taken and 49 characters or longer. The lookup failed with `LIKE or GLOB pattern too complex` instead of adding a numeric suffix.

### Change 283

Applies to: `emdash@1.5.0` (patch)  
Source: [#4651](https://github.com/emdash-cms/emdash/pull/4651)

Fixes sites using an `objectCache` backend serving the previous version of an entry after a content update under concurrent read load, where the stale entry could keep being served until the next write to the same collection or until the cache TTL expired.

### Change 284

Applies to: `emdash@1.5.0` (patch)  
Source: [#4445](https://github.com/emdash-cms/emdash/pull/4445)

Fixes slug changes on draft entries so they no longer create a redirect from the draft's old URL or remove the redirect that already answers at its new URL.

### Change 285

Applies to: `emdash@1.5.0` (patch)  
Source: [#4483](https://github.com/emdash-cms/emdash/pull/4483)

Updates the Zod dependency from 4.5.4 to 4.6.7 to address the reported high-severity `npm audit` warning for the older version. Upgrade EmDash and any separately installed plugin tooling to receive the updated dependency; refreshing a lockfile alone cannot replace the previous exact pin.
  
  Oversized repeater arrays now report the array-length error without validating their rows. Arrays within the configured limit still report individual row errors.

### Change 286

Applies to: `emdash@1.5.0` (patch)  
Source: [#4696](https://github.com/emdash-cms/emdash/pull/4696)

Fixes embed blocks whose HTML contains an iframe from a host other than YouTube or Vimeo, such as Google My Maps embeds imported from WordPress, or whose HTML is empty after sanitizing. They rendered as an empty frame or box; they now link to the embed URL, and any other HTML in the embed still renders.

### Change 287

Applies to: `emdash@1.5.0` (patch)  
Source: [#3600](https://github.com/emdash-cms/emdash/pull/3600)

Exports the email hook types (`EmailMessage`, `EmailDeliverEvent`, `EmailBeforeSendEvent`, `EmailAfterSendEvent` and their handler types) from `emdash`, so a plugin that provides `email:deliver` or hooks `email:beforeSend` / `email:afterSend` can type its handlers without copying the definitions.

### Change 288

Applies to: `emdash@1.5.0` (patch)  
Source: [#4619](https://github.com/emdash-cms/emdash/pull/4619)

Returns a generic `503 Service Unavailable` (with `Retry-After: 60` and `Cache-Control: private, no-store`) instead of `401 Authentication failed` when external authentication such as Cloudflare Access succeeds but the local user lookup, provisioning, or sync fails, for example because database migrations have not been applied. Rejected identities still return 401.

### Change 289

Applies to: `emdash@1.5.0` (patch)  
Source: [#4727](https://github.com/emdash-cms/emdash/pull/4727)

Removes a separate schema-version query when `getEmDashEntry()` and `getEmDashCollection()` render bylines, saving a round trip to D1 and other remote databases. Changes to custom byline fields remain visible across server instances on the next request.

### Change 290

Applies to: `emdash@1.5.0` (patch)  
Source: [#4508](https://github.com/emdash-cms/emdash/pull/4508)

Fixes invite creation returning “Admin privileges required” for signed-in admins when the API URL has a trailing slash. Invite acceptance remains available without signing in.

### Change 291

Applies to: `emdash@1.5.0` (patch)  
Source: [#4172](https://github.com/emdash-cms/emdash/pull/4172)

When using auto migration mode, cold starts on an already-migrated database no longer spend a separate database round trip on the migration check: on backends with a coalescing dialect (D1, Durable Object SQL), the applied-migration count is read in the same batch as the other startup reads.

### Change 292

Applies to: `emdash@1.5.0` (patch)  
Source: [#4733](https://github.com/emdash-cms/emdash/pull/4733)

Fixes admin browser tabs to show the current page and Site Title, falling back to configured admin branding and then EmDash when Site Title is empty. Content editor tabs include the collection type and entry title and update during client-side navigation.

### Change 293

Applies to: `emdash@1.5.0` (patch)  
Source: [#4460](https://github.com/emdash-cms/emdash/pull/4460)

Fixes stale comments on route-cached pages after approved submissions, moderation, or deletion, including bulk actions. Comment actions that leave approved comments unchanged do not purge cached pages.

### Change 294

Applies to: `emdash@1.5.0` (patch)  
Source: [#4734](https://github.com/emdash-cms/emdash/pull/4734)

Fixes content lists showing the original title and field values after saving changes to unpublished drafts in collections with revisions. Entries with a live revision continue to show their published values until the draft is published.

### Change 295

Applies to: `emdash@1.5.0` (patch)  
Source: [#4644](https://github.com/emdash-cms/emdash/pull/4644)

Fixes auth emails, test emails, domain-change notices, and passkey prompts ignoring the title saved in Settings > General. They now prefer that title, falling back to the title recorded during setup when no Settings title is set. Plugins also receive this title when the runtime initializes; an already-running runtime needs to reload before plugins see a changed title.

### Change 296

Applies to: `emdash@1.5.0` (patch)  
Source: [#4531](https://github.com/emdash-cms/emdash/pull/4531)

Fixes widget API mutations purging cached routes and returning before the object-cache epoch write has settled. Widget edits now wait for the epoch-write attempt before purging routes. This orders the epoch write only: isolates that revalidate through the site-wide change marker can still reuse an old widget epoch until the background marker update becomes visible. Workers KV propagation delays and isolate-local epoch reuse also remain; this does not guarantee immediate cross-isolate freshness.
  
  Code that writes widget tables directly can await `invalidateWidgetObjectCache({ waitForPersist: true })` before purging routes. The same option is available on `invalidateObjectCache(namespace, { waitForPersist: true })`. Existing calls without options remain non-blocking. Epoch writes for all namespaces now use the configured cache timeout, logging failures without failing the mutation; a timed-out backend write may still complete later. Change-marker updates and retries remain background work.

### Change 297

Applies to: `emdash@1.5.0` (patch)  
Source: [#4705](https://github.com/emdash-cms/emdash/pull/4705)

Fixes CLI authentication against local dev servers configured with an external auth provider, such as Cloudflare Access, so commands can use dev bypass without a stored token.

### Change 298

Applies to: `emdash@1.5.0` (patch)  
Source: [#4607](https://github.com/emdash-cms/emdash/pull/4607)

Fixes Markdown imports through the client API, CLI, and MCP to preserve nested inline formatting, links, and list depth. GFM pipe tables now import as native table blocks and export as Markdown tables, including cell formatting and alignment. Tables with merged cells or other layouts that GFM cannot represent remain preserved in opaque block comments. Headings containing hard line breaks are also exported as opaque blocks to preserve their text and formatting.
  
  Markdown imports now treat a single newline as a soft wrap within one paragraph; separate paragraphs with a blank line. Reads escape literal inline punctuation (for example, `snake_case` becomes `snake\_case`), use `*text*` for italics instead of `_text_`, and write hard line breaks as a trailing backslash (`\`).
  
  Unlinked images in ordinary paragraphs become native image blocks, splitting surrounding text into separate paragraphs. Images inside list items, blockquotes, or links remain inline Markdown text so their containing list, quote, or link is preserved.

### Change 299

Applies to: `emdash@1.5.0` (patch)  
Source: [#4484](https://github.com/emdash-cms/emdash/pull/4484)

Fixes the visual editor toolbar to detect and publish unpublished changes for every annotated entry on the page, rather than only the first entry on load or the last entry saved. If an entry fails to publish, other pending entries are still published and the page stays open so failed entries can be retried without republishing entries that already succeeded.

### Change 300

Applies to: `emdash@1.5.0` (patch)  
Source: [#4417](https://github.com/emdash-cms/emdash/pull/4417)

Fixes seed imports assigning taxonomy terms from another locale when slugs are shared across translations. Taxonomy references now resolve in the content entry's locale. When no term with that slug exists in the entry's locale, the import logs a warning and skips that assignment instead of attaching a term from another locale; add the term in that locale to keep the assignment.
  
  Reapplying a seed in update mode also preserves taxonomy assignments contributed by each content translation instead of letting later translations erase earlier ones.
  
  Existing assignments are not repaired automatically. To repair seeded entries already attached to a wrong-locale term, reapply the seed with `--on-conflict update`. This also overwrites other seeded records with the seed's values, so review the seed before reapplying it.

### Change 301

Applies to: `emdash@1.5.0` (patch)  
Source: [#4703](https://github.com/emdash-cms/emdash/pull/4703)

Fixes concurrent CLI sign-ins, token refreshes, and sign-outs overwriting credentials for other EmDash sites.

### Change 302

Applies to: `emdash@1.5.0` (patch)  
Source: [#4095](https://github.com/emdash-cms/emdash/pull/4095)

Fixes plugin storage-index synchronization so a fresh runtime cannot serve state-changing plugin routes before the declared indexes are materialized. These routes return `503 STORAGE_INDEXES_NOT_READY` if synchronization is incomplete. After correcting the underlying conflict, a subsequent write request or scheduled maintenance pass retries synchronization without a process restart. GET and HEAD plugin routes do not trigger index synchronization.
  
  When stored indexes match the plugin's declarations, a cold runtime checks them once without reissuing index statements. Updating or reinstalling a runtime-installed plugin rechecks its declarations before its next state-changing route runs. While a conflict remains, each subsequent write request retries the plugin's full index synchronization and returns 503. Correct the conflicting data before retrying to avoid repeated index work.

### Change 303

Applies to: `emdash@1.5.0` (patch)  
Source: [#4476](https://github.com/emdash-cms/emdash/pull/4476)

Fixes stale runtimes and background cron jobs surviving Node.js `astro dev` restarts, such as after editing `astro.config.mjs`, which could cause `Vite module runner has been closed` errors. The next request now initializes a fresh runtime.

### Change 304

Applies to: `emdash@1.5.0` (patch)  
Source: [#4542](https://github.com/emdash-cms/emdash/pull/4542)

Fixes content creation on Cloudflare D1 when a long generated slug is already taken, allowing repeated titles to receive numeric slug suffixes instead of failing with `CONTENT_CREATE_ERROR`.

### Change 305

Applies to: `emdash@1.5.0` (patch)  
Source: [#4353](https://github.com/emdash-cms/emdash/pull/4353)

Fixes intermittent Cloudflare Workers startup failures with `Cannot access 'VALID_HOOK_NAMES_SET' before initialization` when standard-format plugins are configured in the Astro integration.

### Change 306

Applies to: `emdash@1.5.0` (patch)  
Source: [#4598](https://github.com/emdash-cms/emdash/pull/4598)

Fixes the Portable Text link mark dropping a `title` stored on the link, so `<PortableText>` now renders it as the link's `title` attribute (shown by browsers on hover). Links without a title render as before.

### Change 307

Applies to: `emdash@1.5.0` (patch)  
Source: [#4563](https://github.com/emdash-cms/emdash/pull/4563)

Fixes `<LiveSearch>` keyboard navigation after a result has focus: Down and Up keep moving through the results (wrapping at either end), and Escape closes the results and returns focus to the search input. Previously both keys stopped working once the first result was focused.

### Change 308

Applies to: `emdash@1.5.0` (patch)  
Source: [#4694](https://github.com/emdash-cms/emdash/pull/4694)

Fixes the MCP `settings_update` tool reporting success for `seo.robotsTxt` and `seo.disallowAiTraining` on sites with their own `src/pages/robots.txt`. That file replaces EmDash's `/robots.txt`, so these settings never took effect. The tool now rejects changes to them with `ROBOTS_TXT_OVERRIDDEN` and stores nothing. Sending the stored values back unchanged, or clearing them with `""` or `false`, still works.

### Change 309

Applies to: `emdash@1.5.0` (patch)  
Source: [#4668](https://github.com/emdash-cms/emdash/pull/4668)

Fixes MCP `content_update` reporting a plain conflict after it had already saved field changes. When it saves the fields and the publish or unpublish requested with `status` then conflicts, the `CONFLICT` error now says the fields were saved and returns their new `_rev` in `details._rev`, so an agent can retry the status change without sending the fields again.

### Change 310

Applies to: `emdash@1.5.0` (patch)  
Source: [#4326](https://github.com/emdash-cms/emdash/pull/4326)

Fixes **Used in** missing rich text images and videos that refer to a library file by its `/_emdash/api/media/file/` URL instead of its media ID. Markdown images written through MCP or the CLI are stored this way, so files placed by agents and scripts looked unused, even right after media usage tracking was turned on. These references are now indexed. On sites that already track media usage, collections with rich text or blocks fields are marked for reindexing after the upgrade, and **Used in** reports their index as stale. To reindex them, an administrator opens **Settings** > **Media usage tracking** and keeps the page open until the status reads **Ready**.
  
  Saving rich text through the REST API, MCP, or the CLI now also stores the media ID (`asset._ref`) for these blocks when the URL matches a file in the media library, as images placed in the editor already have.

### Change 311

Applies to: `emdash@1.5.0` (patch)  
Source: [#4454](https://github.com/emdash-cms/emdash/pull/4454)

Fixes deleting a menu item on SQLite, libSQL, and Cloudflare D1 so the items nested under it are deleted too, as they already were on PostgreSQL. Before, the nested items stayed behind: the site showed them as top-level menu items, but the menu editor no longer listed them, so they could not be edited or removed.
  
  When a menu item has nested items, the menu editor's delete confirmation now says they will be deleted too.
  
  Upgrading moves every menu item whose parent is missing from its menu to the top level, where the site already shows it, so the menu editor lists it again.
  
  #### What should I do?
  
  After upgrading, review your menus in the admin. Items left behind by an earlier delete now appear at the top level, where your site was already showing them. Delete any you no longer want.

### Change 312

Applies to: `emdash@1.5.0` (patch)  
Source: [#4491](https://github.com/emdash-cms/emdash/pull/4491)

Fixes uploads into image and file fields inside blocks ignoring the nested field's `allowedMimeTypes`. Allowed Word documents and other types outside the default upload list can now be uploaded directly from a block's media picker.
  
  API clients uploading into a block field can send `blockType` (the block type slug) and `blockVersion` (the block's version number) with the composite `fieldId` (`<outerFieldId>:<blockKey>:<fieldSlug>`) to `POST /_emdash/api/media` or `POST /_emdash/api/media/upload-url`. Use the database ID of the collection's blocks field for `outerFieldId`, and send `blockVersion` as a string in multipart requests or a number in upload-URL JSON requests. Without the block context, the default upload allowlist still applies.

### Change 313

Applies to: `emdash@1.5.0` (patch)  
Source: [#4289](https://github.com/emdash-cms/emdash/pull/4289)

Fixes OAuth sign-in on Node adapters ignoring provider credentials (`EMDASH_OAUTH_*` and provider `*_CLIENT_ID`, `*_CLIENT_SECRET` and `*_TENANT_ID` values) set at runtime, for example with container environment variables. Sign-in failed with `provider_not_configured` unless the credentials were also present when the site was built, and credentials present at build time were written into the server bundle.
  
  On Node, OAuth credentials must now be in the server's process environment at runtime; values baked in from `.env` at build time are no longer used. If you only set them in a `.env` file, load it when starting the server (for example `node --env-file=.env ./dist/server/entry.mjs`) or set them in your host's environment; otherwise sign-in fails with `provider_not_configured`. `astro dev` still falls back to `.env`. If your server build output was shared or stored, rotate any client secret that was present at build time.

### Change 314

Applies to: `emdash@1.5.0` (patch)  
Source: [#4079](https://github.com/emdash-cms/emdash/pull/4079)

Fixes the object cache reading one epoch key per namespace on every render once `revalidate` has passed. On Workers KV with `kvCache()`, a page that reads several collections, menus, bylines, and taxonomies now usually reads one change-marker key to revalidate all of them, instead of one KV read per namespace. Isolates still pick up a change within KV propagation plus `revalidate`. After deploying, the saving starts with the first content, menu, or settings change, because older releases do not write the marker. Comment changes don't rewrite the marker, and the comments epoch is always read directly. With `revalidate: 0`, every query still reads its epochs directly.

### Change 315

Applies to: `emdash@1.5.0` (patch)  
Source: [#3019](https://github.com/emdash-cms/emdash/pull/3019)

Fixes the JSON-LD that core emits on public pages, which published nodes nothing could reference. `BlogPosting`, its `publisher`, and `WebSite` had no `@id`, so an Organization graph describing the site — from a plugin or written into a template — stood beside the article's publisher as a second, competing organisation instead of merging with it. Article pages carried two organisations, and the fuller one was not the article's publisher.
  
  Each of the three nodes now carries an `@id`: `<canonical>#article`, `<origin>/#organization`, and `<origin>/#website`. The publisher keeps its `@type` and `name`, so a site publishing no Organization graph of its own is unaffected.
  
  Sites already emitting an Organization graph should confirm its `@id` is `<origin>/#organization` — with the slash before the fragment. `https://example.com#organization` is a different IRI, and a mismatch produces two organisations rather than one.

### Change 316

Applies to: `emdash@1.5.0` (patch)  
Source: [#3266](https://github.com/emdash-cms/emdash/pull/3266)

Speeds up `getEmDashCollection()` listings on SQLite and D1 that filter by two or more taxonomies and no content fields. The listing now starts from the taxonomy with the fewest entries instead of the one written first in `where`, so a broad taxonomy listed first no longer slows it down.

### Change 317

Applies to: `emdash@1.5.0` (patch)  
Source: [#4511](https://github.com/emdash-cms/emdash/pull/4511)

Fixes preview links in Playground sessions: the admin's Preview button now shows the saved draft instead of the published page.

### Change 318

Applies to: `emdash@1.5.0` (patch)  
Source: [#2817](https://github.com/emdash-cms/emdash/pull/2817)

Fixes config-registered plugins showing their identifier instead of their display name and omitting their description in the admin Plugins list.

### Change 319

Applies to: `emdash@1.5.0` (patch)  
Source: [#4593](https://github.com/emdash-cms/emdash/pull/4593)

Fixes `astro dev` reloading the admin on the first visit after a cold start. Plugin admin pages that import `emdash/plugin-utils` no longer load against stale pre-bundled modules from before the reload.

### Change 320

Applies to: `emdash@1.5.0` (patch)  
Source: [#4284](https://github.com/emdash-cms/emdash/pull/4284)

Fixes `getSiteSettings()` and `getSiteSetting()` ignoring the storage `publicUrl`. On sites that serve media from an R2 custom domain or S3 CDN, the site logo, favicon, and default social image now use that URL instead of `/_emdash/api/media/file/`. Admin and REST API responses keep the internal route.
  
  Also fixes `<Media>` throwing "Local media provider requires database connection" when rendering media from the media library. It now renders local media with the storage `publicUrl` when one is configured.

### Change 321

Applies to: `emdash@1.5.0` (patch)  
Source: [#4591](https://github.com/emdash-cms/emdash/pull/4591)

Fixes Archives and Recent Posts widget links and `hreflang` alternate URLs on sites configured with an Astro `base`. They now include the base path instead of pointing to the site root.

### Change 322

Applies to: `emdash@1.5.0` (patch)  
Source: [#4708](https://github.com/emdash-cms/emdash/pull/4708)

Fixes site transfer imports failing with `TRANSFER_TARGET_NOT_EMPTY` after an interruption while removing starter collections created during setup. Resuming the import now continues that cleanup instead of treating the collection as existing content.
  
  **Settings → Transfer** now identifies collections whose deletion failed and explains how to retry them before importing. Deletions that are still in progress do not block a new import; the importer advances their cleanup.
  
  #### What should I do?
  
  If your import was interrupted, reopen **Settings → Transfer** to continue it, or run `emdash site import resume <operation-id>`. If the import or a collection deletion failed, follow the guide's [retry and recovery steps](https://docs.emdashcms.com/guides/site-transfer/#resolve-failed-collection-cleanup) before starting another import.

### Change 323

Applies to: `emdash@1.5.0` (patch)  
Source: [#4742](https://github.com/emdash-cms/emdash/pull/4742)

Fixes WXR imports publishing password-protected WordPress posts for anyone to read on the imported site. The admin import and `emdash import wordpress` now bring in a post with a WordPress password as a draft, whatever its WordPress status, and list each one on the **Import Complete** screen and in the CLI output.
  
  Imports through the EmDash Exporter plugin are unchanged: the exporter does not send post passwords, so a published, password-protected post still arrives published.
  
  #### What should I do?
  
  If you imported a WXR file before this release, or import through the EmDash Exporter, find the entries that WordPress marks as "Password protected" on its **Posts**, **Pages** and custom post type screens, and unpublish them in EmDash if they should stay private.

### Change 324

Applies to: `emdash@1.5.0` (patch)  
Source: [#3016](https://github.com/emdash-cms/emdash/pull/3016)

Fixes `emdash schema delete --force` so it can delete a collection that still has content. The flag only skipped the confirmation prompt and was never sent to the API, which then refused with "Use force: true to delete". `EmDashClient.deleteCollection` accepts `{ force: true }` for the same purpose.

### Change 325

Applies to: `emdash@1.5.0` (patch)  
Source: [#3916](https://github.com/emdash-cms/emdash/pull/3916)

Fixes `getEmDashCollection()` with `where: { id: [...] }` on SQLite walking the whole collection once `ANALYZE` has run on a database with trashed entries. The requested ids are now looked up by primary key; other list queries are unchanged.

### Change 326

Applies to: `emdash@1.5.0` (patch)  
Source: [#4403](https://github.com/emdash-cms/emdash/pull/4403)

Fixes re-enabling a plugin reporting success when its `plugin:activate` hook fails. Failed activation now returns an enable error and leaves the plugin inactive, with its routes, hooks, sandbox host access, and cron tasks disabled.

### Change 327

Applies to: `emdash@1.5.0` (patch)  
Source: [#4557](https://github.com/emdash-cms/emdash/pull/4557)

Fixes Registry plugin installs and updates failing with `AGGREGATOR_RECORD_MISMATCH` when a newer package profile is awaiting listing review. Releases still have to match the publisher's signed records, and verification and consent continue to use the publisher's current signed release policy. While a newer profile is awaiting review, installed and updated plugins take their name and description from the approved registry listing.

### Change 328

Applies to: `emdash@1.5.0` (patch)  
Source: [#4539](https://github.com/emdash-cms/emdash/pull/4539)

Fixes a rare case where a redirect that took too long to create could still be added after a newer redirect change had started, once the redirect write lock had been recreated. Such a redirect is now rejected.

### Change 329

Applies to: `emdash@1.5.0` (patch)  
Source: [#4366](https://github.com/emdash-cms/emdash/pull/4366)

Fixes redirect creation and editing failing with "Another redirect change is in progress" when the redirect write lock row is missing. Redirect writes now recreate the missing row automatically while preserving active locks.

### Change 330

Applies to: `emdash@1.5.0` (patch)  
Source: [#4615](https://github.com/emdash-cms/emdash/pull/4615)

Fixes redirects whose source path contains non-ASCII characters, such as `/stitek/domácí-zvířata`. These rules never matched before and visitors got a 404. Exact and pattern redirects now match whether the source was entered as raw Unicode or percent-encoded in either letter case, with no changes needed to existing rules. Non-ASCII characters in a redirect destination are percent-encoded in the `Location` header instead of failing the request. Loop detection, both when saving a redirect and on the Redirects page, treats raw and percent-encoded spellings of a path as the same path.

### Change 331

Applies to: `emdash@1.5.0` (patch)  
Source: [#4061](https://github.com/emdash-cms/emdash/pull/4061)

Fixes API tokens being unable to manage redirects without the `admin` scope. Reading redirects now takes `content:read` and creating, updating or deleting one takes `settings:manage`. Reading the 404 log, which holds visitor IP addresses, takes `settings:read`, and clearing or pruning it takes `settings:manage`. The token owner's role is still checked.

### Change 332

Applies to: `emdash@1.5.0` (patch)  
Source: [#4782](https://github.com/emdash-cms/emdash/pull/4782)

Fixes a scheduled entry that publishing refuses staying overdue forever. When the scheduler's publish fails with a validation error or a slug conflict, the entry is now unscheduled and the dashboard lists it with the error message, as it already does when a plugin rejects a scheduled publish. Before, the error went only to the server log, the scheduler retried it on every run, and the calendar said scheduled publishing might not be running.
  
  `ScheduledPolicyRejection.pluginId` is now optional, and the record gains an optional `code`: a record written for a refused publish has no `pluginId` and carries the publish error's `code` instead. Code that reads `emdash:scheduled-policy-rejection:*` records, or narrows with `isScheduledPolicyRejection`, should handle a missing `pluginId`.

### Change 333

Applies to: `emdash@1.5.0` (patch)  
Source: [#4560](https://github.com/emdash-cms/emdash/pull/4560)

Shortens each cron tick on sites with several collections, most noticeably on Cloudflare D1, where every query is a network round trip: the scheduled-publishing sweep now skips collections with nothing due instead of querying each of them twice.

### Change 334

Applies to: `emdash@1.5.0` (patch)  
Source: [#4715](https://github.com/emdash-cms/emdash/pull/4715)

Fixes plugin storage `uniqueIndexes` rejecting duplicate field values in unrelated plugins and collections. Uniqueness now applies only to the collection that declares it, while indexed lookups remain available. A database migration repairs existing tracked unique indexes, including those left by plugins removed from configuration; no manual index cleanup is needed. Unique index names also keep case-distinct collections and fields separate on SQLite/D1 and avoid PostgreSQL truncation collisions. Existing regular lookup indexes retain their short names; tracked names longer than 63 characters may be rebuilt on the next storage-index sync, triggered by a write or scheduled task.
  
  Sites with plugin storage unique indexes need a maintenance window for migration `095_plugin_storage_unique_scope`. Do not apply it in a pre-deploy migration job while older builds still serve traffic or scheduled work: they can recreate the non-partial constraints. Stop and drain old Node.js processes before migrating. On Workers, route traffic to maintenance and drain old invocations, deploy the upgraded build in `check` mode, then migrate and reopen traffic. Follow the platform-specific steps in the [upgrade guide](https://docs.emdashcms.com/deployment/updating/#fixed-plugin-storage-uniqueness).
  
  If a previous index-name collision or manual index removal allowed duplicates in a declared unique field, the migration stops without deleting data or dropping legacy constraints. Resolve the duplicate values in the collection named by the error, then retry the migration.

### Change 335

Applies to: `emdash@1.5.0` (patch)  
Source: [#4534](https://github.com/emdash-cms/emdash/pull/4534)

Fixes the default SEO title ignoring a collection's `titleField`. When an entry's SEO title is empty, `getSeoMeta()` now takes the page title from the collection's title field for entries from `getEmDashEntry()` and `resolveEmDashPath()`, and falls back to the `title` field when the collection sets no `titleField` or the entry leaves that field empty. The **SEO Title** placeholder in the editor shows the same value. Before, both read only the `title` field, so a collection that keeps its titles in a `headline` field got an empty page title.
  
  #### What should I do?
  
  If a collection's `titleField` names a field other than `title` and the collection also has a `title` field, its pages now take their title from the `titleField` value. To keep using the `title` field, pass it as the default title:
  
  ```ts
  const seo = getSeoMeta(post, { defaultTitle: post.data.title });
  ```

### Change 336

Applies to: `emdash@1.5.0` (patch)  
Source: [#4553](https://github.com/emdash-cms/emdash/pull/4553)

Fixes the `Embed` component rendering unrelated links as YouTube or Vimeo players when they contain a video URL in their path or query string, or use a lookalike hostname. Video detection now recognizes only `youtube.com`, `www.youtube.com`, `m.youtube.com`, `youtu.be`, `vimeo.com`, and `www.vimeo.com`; other hosts remain links unless the block supplies HTML or an explicit audio/video provider.

### Change 337

Applies to: `emdash@1.5.0` (patch)  
Source: [#4697](https://github.com/emdash-cms/emdash/pull/4697)

Fixes slug-change redirects for collections whose URL pattern ends in `/`, such as `/whats-on/{slug}/`. The automatic redirect now points to the URL with its trailing slash. When an entry's slug changes, existing redirects to or from its old and new URLs are matched with or without the trailing slash, so old URLs no longer take an extra hop and a redirect at the new URL no longer sends visitors away. Disabled redirects and 410 or 451 rules at the old URL are left unchanged, and the old URL keeps that rule instead of getting a new redirect. When an entry is published at a URL that an automatic slug-change redirect still points away from, that redirect is now removed in either form.

### Change 338

Applies to: `emdash@1.5.0` (patch)  
Source: [#4596](https://github.com/emdash-cms/emdash/pull/4596)

Reduces the code a site evaluates on the first request of each new server instance. Importing anything from `emdash`, such as `getEmDashCollection`, no longer forces the API schemas, the WordPress importer, the seed applier and other admin-only code to load before a page renders. They load when an admin, API or import request first uses them. Sites need no changes.

### Change 339

Applies to: `emdash@1.5.0` (patch)  
Source: [#4610](https://github.com/emdash-cms/emdash/pull/4610)

Fixes backup downloads and preview snapshots failing on Cloudflare D1 for sites with a lot of content or revision history. From November 4, 2026, D1 rejects query results larger than 50 MB. Backups and snapshots now stay under that limit and contain the same data as before.

### Change 340

Applies to: `emdash@1.5.0` (patch)  
Source: [#4478](https://github.com/emdash-cms/emdash/pull/4478)

Fixes the public Image component and Portable Text image and gallery blocks emitting duplicate `srcset` URLs when Astro’s image service returns the source URL unchanged. This includes the public Image component’s `formats`/`<picture>` output for light and dark variants. These images now render without generated `srcset` or `sizes`; resizing still requires a working image service.

### Change 341

Applies to: `emdash@1.5.0` (patch)  
Source: [#4510](https://github.com/emdash-cms/emdash/pull/4510)

Replaces the Change domain error "does not serve this site yet" with "Could not verify that … serves this site" when the server cannot verify a domain, including Cloudflare Workers Custom Domains. The dialog now explains that a Worker may be unable to reach its own domain and asks you to confirm the new address shows your site in a browser before using it without the check.

### Change 342

Applies to: `emdash@1.5.0` (patch)  
Source: [#4389](https://github.com/emdash-cms/emdash/pull/4389)

Fixes Revisions missing the content an entry started with, so editors can compare against it or restore it after editing. In collections with revisions, the first save of an entry that has no revision yet now keeps its starting content as its oldest revision, whether that save comes from the admin, the API, MCP or a plugin. This covers new and duplicated entries, translations, imported posts, and existing entries that haven't been saved since they were created.

### Change 343

Applies to: `emdash@1.5.0` (patch)  
Source: [#4589](https://github.com/emdash-cms/emdash/pull/4589)

Fixes category, tag, and search widget URLs on sites configured with an Astro `base`. Built-in sitemap routes now initialize correctly under the base instead of returning 500, and sitemap URLs and robots.txt sitemap references include the base path.

### Change 344

Applies to: `emdash@1.5.0` (patch)  
Source: [#4401](https://github.com/emdash-cms/emdash/pull/4401)

Fixes responsive table widths in the admin editor with Tiptap 3.32.0. Gives both editors' textboxes accessible names for screen readers.
  
  Pins the editor's Tiptap dependencies to exactly 3.32.0 so installations use the version covered by the editor tests. Code-block highlighting keeps its existing lowlight extension version. Sites or plugins that share Tiptap dependencies with EmDash should align them to 3.32.0 to avoid installing multiple copies.
  
  Links applied at an empty caret now end when you type a space, following Tiptap's updated behavior. In the visual editor, typing a space at the end of an existing link also ends the link. Text typed after that space is not part of the link.

### Change 345

Applies to: `emdash@1.5.0` (patch)  
Source: [#4726](https://github.com/emdash-cms/emdash/pull/4726)

Fixes unnecessary session-store reads on public pages for visitors without a session cookie, reducing anonymous render latency on sites using remote session storage such as Cloudflare KV. Respects custom Astro session cookie names when identifying authenticated requests in the main middleware and on public routes.

### Change 346

Applies to: `emdash@1.5.0` (patch)  
Source: [#4088](https://github.com/emdash-cms/emdash/pull/4088)

Avoids an extra query when a listed entry has no terms in a taxonomy. `getTermsForEntries()` and `getEntryTerms()` now answer from the terms already loaded with the content query, so a blog list with an untagged post no longer queries its tags again.

### Change 347

Applies to: `emdash@1.5.0` (patch)  
Source: [#4581](https://github.com/emdash-cms/emdash/pull/4581)

Fixes taxonomy `where` filters with long term-slug lists failing with D1's bound-parameter limit and returning an empty collection result with an error, including queries that combine taxonomy and field filters.

### Change 348

Applies to: `emdash@1.5.0` (patch)  
Source: [#4711](https://github.com/emdash-cms/emdash/pull/4711)

Fixes CLI dev authentication creating `dev@emdash.local` before first-run setup and blocking the setup wizard with “Admin user already exists”. Dev authentication now requires completed setup; finish the wizard first or explicitly skip it under `astro dev` with `/_emdash/api/setup/dev-bypass?content=0`.
  
  If an earlier version has already left your development site blocked by this error, opening `/_emdash/api/setup/dev-bypass?content=0` under `astro dev` completes setup using the existing dev account without adding sample content, bylines, or taxonomy terms. It still applies the seed's schema and structure. This skips the wizard rather than replacing the dev account with a personal account.

### Change 349

Applies to: `emdash@1.5.0` (patch)  
Source: [#4699](https://github.com/emdash-cms/emdash/pull/4699)

Fixes WordPress import URL rewriting skipping Portable Text images and links on PostgreSQL. Also handles image and file fields returned as parsed JSON, while preserving existing behavior for text-backed media fields.

### Change 350

Applies to: `emdash@1.5.0` (patch)  
Source: [#4526](https://github.com/emdash-cms/emdash/pull/4526)

Fixes passkey login returning “Not authenticated” before the browser can request a passkey when middleware adds trailing slashes to API URLs. Public API routes, including login options and health checks, now accept either spelling while keeping private routes protected and preserving CSRF checks.

### Change 351

Applies to: `emdash@1.5.0` (patch)  
Source: [#4482](https://github.com/emdash-cms/emdash/pull/4482)

Fixes stylesheets imported by a plugin's `adminEntry` appearing on public pages in production builds. Plugin admin styles now load with the admin app without adding render-blocking stylesheet requests for public visitors.

### Change 352

Applies to: `emdash@1.5.0` (patch)  
Source: [#4358](https://github.com/emdash-cms/emdash/pull/4358)

Fixes config-declared sandboxed plugins, including those running with `sandbox: false`, skipping `plugin:install` and `plugin:activate` on first boot. These hooks now run for plugins without a recorded state, including on the first start after upgrading, so activation hooks can set up recurring tasks without an admin disable/re-enable cycle.
  
  If a sandbox stops before setup finishes, `plugin:install` can run again on the next boot. Make install hooks safe to repeat when settings or plugin data already exist.
  
  `createPluginRuntimeTestHost()` also runs install → activate when creating a host, before test fixtures are added. A failure in the plugin's own lifecycle hook disables it in the test host, so later actions will not invoke its hooks. Tests that explicitly call `actions.plugin.activate()` should account for the initial activation.
  
  #### What should I do?
  
  Make install hooks set only missing values. If a plugin hook failed, fix the hook and re-enable the plugin from the Plugins page to run `plugin:activate` again.

### Change 353

Applies to: `emdash@1.5.0` (patch)  
Source: [#4398](https://github.com/emdash-cms/emdash/pull/4398)

Fixes `/_emdash/api/search` silently returning no results on Node.js builds whose SQLite lacks FTS5. Search and suggestion requests return `503 SEARCH_UNAVAILABLE` with an explanation; enabling or rebuilding search reports the same cause. MCP search errors also use the `SEARCH_UNAVAILABLE` code. Programmatic search functions throw the exported `SearchUnavailableError`. Server-rendered search pages that do not catch it return an error until FTS5 is available. Catch this error to display an unavailable message. After switching to a build with FTS5 support, enable search for any collections whose setup failed.

### Change 354

Applies to: `emdash@1.5.0` (patch)  
Source: [#4415](https://github.com/emdash-cms/emdash/pull/4415)

Fixes content previews after a saved slug change to open and render the draft at its new slug, without changing the published URL until publication.

### Change 355

Applies to: `emdash@1.5.0` (patch)  
Source: [#4662](https://github.com/emdash-cms/emdash/pull/4662)

Fixes Portable Text type exports from `emdash/ui` so TypeScript consumers can resolve the types and reject invalid values such as a number assigned to `PortableTextBlock`.
  
  The `<PortableText>` component's props are now type-checked too, so invalid `value`, `components`, or `listNestingMode` arguments may report errors after upgrading. Undefined content remains supported and renders as empty content.

### Change 356

Applies to: `emdash@1.5.0` (patch)  
Source: [#4702](https://github.com/emdash-cms/emdash/pull/4702)

Fixes plugin route handlers receiving `null` client IP and geo metadata on Cloudflare when invoked through MCP tools, content editor panels, or editor actions.

### Change 357

Applies to: `emdash@1.5.0` (patch)  
Source: [#4660](https://github.com/emdash-cms/emdash/pull/4660)

Fixes `emdash/ui`, `emdash/ui/search`, `emdash/ui/comments`, and `emdash/ui/webmcp-search` imports so TypeScript uses package declarations instead of checking EmDash source under your project's compiler settings, including when using Astro's TypeScript content mapper. Astro continues to compile the components from source when building your site.
  
  Plain `tsc` now checks component props, including required props and `Blocks` renderer types. Calls that previously relied on loosely typed `.astro` imports may report invalid props after upgrading.

### Change 358

Applies to: `emdash@1.5.0` (patch)  
Source: [#4632](https://github.com/emdash-cms/emdash/pull/4632)

Updates `portableTextToProsemirror` so a video block's unset `provider`, `width` and `height` attributes are `null`, as in the admin editor, instead of `undefined`.

### Change 359

Applies to: `emdash@1.5.0` (patch)  
Source: [#4709](https://github.com/emdash-cms/emdash/pull/4709)

Fixes WordPress WXR and plugin imports discarding dates on posts imported as drafts. Publishing those posts now keeps the imported date and date-based permalink. This also applies to genuine WordPress drafts with a source date, including the local-date fallback, rather than dating them at first publication in EmDash. Posts scheduled for a future date still get their publication date from the final schedule. WordPress missed schedules remain drafts and keep their past source date when published.

### Change 360

Applies to: `emdash@1.5.0` (patch)  
Source: [#4604](https://github.com/emdash-cms/emdash/pull/4604)

Fixes the Categories, Tags, Recent Posts and Archives widgets showing visitors the default language on translated pages. They now list the terms, posts and months of the page's own locale, as signed-in editors already saw, and link under that locale, such as `/en/category/news`, `/en/archives/2025/01` and `/en/posts/museum-news`. A Recent Posts `urlTemplate` gets the locale prefix too, after Astro's `base` when the template starts with it, unless the template already has the prefix.
  
  Recent Posts links to translated posts change from `/posts/en/museum-news` to `/en/posts/museum-news`, the shape Astro's locale routing and the EmDash templates use.

### Change 361

Applies to: `emdash@1.5.0` (patch)  
Source: [#3765](https://github.com/emdash-cms/emdash/pull/3765)

Adds the `emdash import wordpress` command that the WordPress migration guide refers to. It converts a WordPress WXR export into JSON files on disk. This release also fixes `emdash --version` and `emdash --help` reporting `v0.0.0` instead of the installed version.
  
  Analyze the export first, review the generated `migration-config.json`, then convert the content:
  
  ```sh
  npx emdash import wordpress export.xml
  npx emdash import wordpress export.xml --execute
  ```
  
  Converted entries, a redirect map, downloaded attachments, and a progress file are written to `./wordpress-import` unless you pass `--output-dir`. After an interruption, run the command again with `--resume` to skip entries and attachments that were already converted. The analysis step does not overwrite an existing `migration-config.json` unless you pass `--force`. Attachments keep their path below `wp-content/uploads` inside the media directory, and scheduled WordPress posts are converted with the status `scheduled` and a `scheduledAt` date. `--skip-media` leaves attachments out, and `--dry-run` reports the files a step would write. The command does not write to an EmDash database; the admin importer remains the way to import WordPress content into a site.

### Change 362

Applies to: `emdash@1.5.0` (patch)  
Source: [#4601](https://github.com/emdash-cms/emdash/pull/4601)

Fixes WordPress WXR file imports creating a new guest byline for the same author every 30 posts. An author who is not mapped to a user now gets one byline for the whole file import, so their posts are no longer split between `author`, `author-2`, `author-3` and so on. Imports through the WordPress plugin connector (EmDash Exporter) are not yet covered by this fix.

### Change 363

Applies to: `emdash@1.5.0` (patch)  
Source: [#4592](https://github.com/emdash-cms/emdash/pull/4592)

Fixes WordPress menu links to custom post type entries disappearing from the site after an import through the EmDash Exporter plugin. Imported menu items now link to the collection the content was imported into.
  
  #### What should I do?
  
  Menus imported before this release are not repaired. Links to post types with a hyphen in their name, such as `team-member`, and to post types the import renames, such as `event`, `faq` and `testimonial`, can be missing from the site, together with their submenu items. If you imported through the exporter API (`/_emdash/api/import/wordpress-plugin/execute`) with your own `postTypeMappings`, links to any post type you mapped to a different collection can be missing too, `post` and `page` included.
  
  In the menu editor, an affected link's badge names a collection your content isn't in, such as `team-member` instead of `team_member`. Add each affected link again with **Add Content**. Deleting a link also deletes its submenu items, so first make the new link the **Parent** of the old link's submenu items. Then delete the old link.

### Change 364

Applies to: `emdash@1.5.0` (patch)  
Source: [#4666](https://github.com/emdash-cms/emdash/pull/4666)

Fixes WordPress export file (WXR) imports leaving out menus. The admin said the WXR path imports menus, but the import created none, and the review screen didn't list them. The review screen now lists a file's menus by their names in WordPress, with the switch that exporter imports already have, and the import creates them with their nesting and with links to the imported pages and posts. An item without its own label shows the linked entry's title, as in WordPress. On a site translated with Polylang or WPML, each menu takes the language of the pages it links to. An item that links to a post type archive links to the archive of the collection that the post type was imported into. Items that link to a category or tag archive, to content the import left out, or to one of several pages that share a slug in the same collection and language are skipped and counted in the import result. So is a Polylang language switcher, which only Polylang can turn into language links. A menu that already exists under the same name and language is left as it is.

### Change 365

Applies to: `emdash@1.4.0` (minor)  
Source: [#3856](https://github.com/emdash-cms/emdash/pull/3856)

Adds `admin.hiddenNavItems` to hide built-in admin areas a site doesn't use. Set it to any of `calendar`, `media`, `comments`, `menus`, `redirects`, `widgets`, `sections`, `bylines`, and `import`, for example `admin: { hiddenNavItems: ["comments", "redirects"] }`. Hidden areas disappear from the sidebar and the command palette. On the dashboard, listing `media` hides the Upload Media button, and listing `calendar` keeps the Scheduled count but removes its link to the calendar. The pages and API routes stay reachable for users with the required role. An unknown name fails the build.

### Change 366

Applies to: `emdash@1.4.0` (patch)  
Source: [#4364](https://github.com/emdash-cms/emdash/pull/4364)

Fixes translating a menu on Cloudflare D1, which failed for larger menus and left an empty translated menu behind. On D1, translating or deleting a menu and reordering or replacing its items now either save completely or leave the menus unchanged.
  
  #### What should I do?
  
  If translating a menu failed before, delete the empty translated menu it left behind, then translate the menu again.

### Change 367

Applies to: `emdash@1.4.0` (patch)  
Source: [#4167](https://github.com/emdash-cms/emdash/pull/4167)

Fixes extra database round trips on `getEmDashEntry` and `getEmDashCollection` for sites that register byline custom fields or have entries with an author but no explicit byline credit. These reads now resolve bylines from the content query itself and load custom-field values in one batched step, instead of re-reading every entry's credits. On Cloudflare D1, a page that reads a few entries saves two to six sequential queries.

### Change 368

Applies to: `emdash@1.4.0` (patch)  
Source: [#4287](https://github.com/emdash-cms/emdash/pull/4287)

Fixes expired OAuth tokens and unused login codes from `emdash login` and MCP clients staying in the database forever. Scheduled cleanup now deletes them after they expire.

### Change 369

Applies to: `emdash@1.4.0` (patch)  
Source: [#4286](https://github.com/emdash-cms/emdash/pull/4286)

Fixes lost edits on D1, Durable Objects and PostgreSQL when two saves of the same entry, both based on the same version, arrive at once, for example from two MCP clients or from scripts using `emdash content update --rev`: both reported success, and the first was silently overwritten. The second save now returns `409 CONFLICT`, the same response a save based on an outdated version already gets.

### Change 370

Applies to: `emdash@1.4.0` (patch)  
Source: [#4459](https://github.com/emdash-cms/emdash/pull/4459)

Fixes `POST /_emdash/api/oauth/token` returning uppercase `INVALID_GRANT` for refresh-token and device-code failures. These responses now use the RFC-standard `invalid_grant` code so OAuth clients can recognize rejected grants and restart authorization.

### Change 371

Applies to: `emdash@1.4.0` (patch)  
Source: [#4243](https://github.com/emdash-cms/emdash/pull/4243)

Fixes Cloudflare-cached pages remaining outdated after content is deleted or unpublished. Pages using EmDash cache hints no longer send an automatic `Last-Modified` header, so Cloudflare stops answering `304 Not Modified` based on an entry timestamp that does not cover related lists or settings changes. This applies to entry, collection, publication-date, and reference-list hints. Sites using an object cache reload those content snapshots once after upgrading so cached validators from earlier versions are not reused.
  
  Taxonomy definitions and collection-to-taxonomy mappings also revalidate in the background after 30 seconds, so long-lived server processes pick up changes saved elsewhere without adding a blocking query to each render. A failed refresh retains the last good snapshot.
  
  #### What should I do?
  
  `cacheHint.lastModified` is no longer populated automatically. For an entry's displayed modification date, use `entry.data.updatedAt` instead; it is not a validator for the whole page.
  
  Pages relying on automatic validators also lose Astro's implicit `Cache-Control: no-cache` header. Set your own browser `Cache-Control` if you need a fresh check on every visit. If you want conditional requests, supply a custom `lastModified` hint to `Astro.cache.set()`. Its timestamp must advance whenever any part of the response changes, including settings, related entries, deletions, and unpublishes.

### Change 372

Applies to: `emdash@1.4.0` (patch)  
Source: [#4157](https://github.com/emdash-cms/emdash/pull/4157)

Fixes external auth providers, such as Cloudflare Access, writing the session store on every authenticated `/_emdash` request. EmDash now writes the session only when the signed-in user differs from the stored one, so sites on Cloudflare no longer spend one Workers KV write per request, which could exhaust the Workers Free plan's daily write limit and hit KV's one-write-per-second limit on a key for parallel requests.

### Change 373

Applies to: `emdash@1.4.0` (patch)  
Source: [#3192](https://github.com/emdash-cms/emdash/pull/3192)

Names media downloads after the file that was uploaded. The public media file route previously sent `Content-Disposition: attachment` with no `filename`, so browsers fell back to the last path segment of the URL and saved every PDF, DOCX or CSV under its storage key. The route now looks the original filename up by storage key and emits both the quoted ASCII `filename` and the RFC 5987 `filename*` form, so non-ASCII names survive.
  
  Media with no matching database row is served exactly as before, and a failed lookup never fails the download.

### Change 374

Applies to: `emdash@1.4.0` (patch)  
Source: [#3129](https://github.com/emdash-cms/emdash/pull/3129)

Fixes saving an entry turning an empty image or file field (`""`) into `{ "provider": "external", "id": "", "src": "" }`. A blank image or file field, or a blank image inside a repeater, is now saved as `null`, the canonical empty value. Entries with no image stop changing on every save after that.
  
  A required image or file field now returns a validation error for `""` instead of saving an empty image. This only affects API, MCP or import clients, because the admin never sends `""`.

### Change 375

Applies to: `emdash@1.4.0` (patch)  
Source: [#4296](https://github.com/emdash-cms/emdash/pull/4296)

Fixes media usage tracking in collections that have a reference field named `title` or `name`, where saving an entry recorded none of the images and files it uses. Saving now records them.
  
  #### What should I do?
  
  Entries in those collections that were saved before this release can still be missing from **Used in** after you upgrade. Open **Settings → Media usage tracking** and wait until it shows **Ready**. If it shows **Needs attention** instead, repair each affected collection once:
  
  ```sh
  npx emdash media repair-usage --collection <collection>
  ```

### Change 376

Applies to: `emdash@1.4.0` (patch)  
Source: [#4285](https://github.com/emdash-cms/emdash/pull/4285)

Fixes menus showing dead links to entries that are in the trash or not published. `getMenu()` leaves those items out. Any item `getMenu()` leaves out now takes its child items with it, instead of moving them to the top level of the menu. In edit mode, menus still link to unpublished entries. With the object cache enabled, a cached menu now refreshes when an entry or taxonomy term it links to changes.

### Change 377

Applies to: `emdash@1.4.0` (patch)  
Source: [#4365](https://github.com/emdash-cms/emdash/pull/4365)

Fixes creating a child menu item through the menu items API on PostgreSQL. A request with a `parentId` and no `sortOrder` failed; the item is now placed after its existing siblings.

### Change 378

Applies to: `emdash@1.4.0` (patch)  
Source: [#4208](https://github.com/emdash-cms/emdash/pull/4208)

Fixes content list search, in the admin and through the content list API's `q` parameter, failing when the collection has a reference field named `title` or `name`. The search now leaves out a reference field bound to a relation and matches the entry's other fields.

### Change 379

Applies to: `emdash@1.4.0` (patch)  
Source: [#4205](https://github.com/emdash-cms/emdash/pull/4205)

Fixes entry creation, entry saves and content-list search failing with `no such column` in a collection that has a reference field marked `searchable`. Adding such a field to a search-enabled collection failed, and after a seed turned search on, creating or saving any entry in that collection failed. Site search and content-list search now ignore the `searchable` flag on a reference field bound to a relation.
  
  #### What should I do?
  
  If creating or saving entries in a collection still fails after upgrading and the server log shows `no such column`, open the collection under **Content Types**, untick **Search** and save, then tick it again and save. This rebuilds the collection's search index.

### Change 380

Applies to: `emdash@1.4.0` (patch)  
Source: [#4386](https://github.com/emdash-cms/emdash/pull/4386)

Fixes entry slugs being generated from a field named `title` instead of the collection's configured title field. In a collection whose `titleField` is `name` and which also has a `title` field (a person's job title, say), typing in the editor now fills the slug from the name, and entries created through the API without a slug get one from the name too, so two people with the same job title no longer collide with `SLUG_CONFLICT`. Collections without a `titleField` keep the previous `title`, then `name`, order.

### Change 381

Applies to: `emdash@1.4.0` (patch)  
Source: [#4380](https://github.com/emdash-cms/emdash/pull/4380)

Fixes `emdash site import` failing with `COLLECTION_EXISTS` when manually deleted target collections still have media-usage cleanup pending. For these manually deleted collections, import now runs as many cleanup steps as the request budget allows, then imports the collection in the same request if enough budget remains. It waits for active deletion leases or retry delays before reusing a slug. Cancellation during this per-collection cleanup stops before importing the collection. Failed cleanup of a manually deleted collection includes recovery instructions, and collection schema error messages are preserved in status `errorDetail`.

### Change 382

Applies to: `emdash@1.4.0` (patch)  
Source: [#4276](https://github.com/emdash-cms/emdash/pull/4276)

Fixes site builds using `zustand/traditional` or other dependencies that default-import `use-sync-external-store` shims, which previously failed with a missing default export error.

### Change 383

Applies to: `emdash@1.4.0` (patch)  
Source: [#4396](https://github.com/emdash-cms/emdash/pull/4396)

Fixes keyboard navigation and entrance animations in the admin and visual editor's floating toolbars with Tiptap 3.20.3 and later. Escape closes image alt-text editing, Shift+Tab returns to the caption, and arrow keys move between toolbar controls again.

### Change 384

Applies to: `emdash@1.4.0` (patch)  
Source: [#3279](https://github.com/emdash-cms/emdash/pull/3279)

Fixes the visual editing toolbar's "Open in admin" so each entry gets its own admin window. The window name was a single constant shared by the whole site, so opening the admin for one entry navigated away from another already open in that tab. A repeat click on the same entry still reuses that entry's window.

### Change 385

Applies to: `emdash@1.4.0` (patch)  
Source: [#3596](https://github.com/emdash-cms/emdash/pull/3596)

Caches widget areas in the object cache. With an object cache configured, `<WidgetArea>`, `getWidgetArea()`, `getWidgetAreaWithCacheHint()` and `getWidgetAreas()` no longer query the database on each page load. Widget changes made in the admin, by seeding or by a site transfer invalidate the cached areas; code that writes the widget tables directly should call the new `invalidateWidgetObjectCache()` export.

### Change 386

Applies to: `emdash@1.4.0` (patch)  
Source: [#3890](https://github.com/emdash-cms/emdash/pull/3890)

Fixes importing WordPress custom post types with a hyphen in their name (such as `team-member`) through the EmDash Exporter plugin. The import created the `team_member` collection but then failed every entry with `Collection "team-member" does not exist`, and custom taxonomies for that post type were not linked to the collection. The review step now shows the collection the import will use and recognizes it on a repeated import, so field type conflicts with it are reported. The `wxrSource` import source now suggests the same valid collection names, such as `team_member` for `team-member` and `wp_content` for a post type named `content`.

### Change 387

Applies to: `emdash@1.3.1` (patch)  
Source: [#4069](https://github.com/emdash-cms/emdash/pull/4069)

Fixes sites on Cloudflare Workers in the default `auto` migration mode serving pages without their content, with a 200 status, after an upgrade whose migrations a request could not finish.
  
  Such a site now answers with a 503 response until its migrations are applied, so uptime checks notice it. A deployed Worker also no longer starts a migration that processes every entry and revision of a large site, such as the datetime normalization from 0.39.0; it answers with 503 until `emdash migrate` applies it.
  
  #### What should I do?
  
  If your site runs on Workers in `auto` mode and upgrades from 0.38 or earlier, run `emdash migrate` before you deploy, as described in [Apply large content migrations from the CLI](https://docs.emdashcms.com/deployment/core-migrations/#apply-large-content-migrations-from-the-cli).
  
  If a site answers with 503 after an upgrade, read the Worker log. When it names a pending migration, apply it with `emdash migrate`. When it reports a held migration lock, follow [Release a stuck migration lock](https://docs.emdashcms.com/deployment/core-migrations/#release-a-stuck-migration-lock).

### Change 388

Applies to: `emdash@1.3.1` (patch)  
Source: [#4226](https://github.com/emdash-cms/emdash/pull/4226)

Fixes purged pages being cached again with stale site settings, including SEO verification tags, titles, and logos, on sites with or without an object cache. Route-cache fills with an object cache read settings directly from the database. Without an object cache, responses using an outdated settings snapshot are kept out of the route cache, and the next render reloads the settings. Warm settings snapshots also revalidate in the background after 30 seconds, retaining the last good value if a reload fails.

### Change 389

Applies to: `emdash@1.3.1` (patch)  
Source: [#4180](https://github.com/emdash-cms/emdash/pull/4180)

Fixes `emdash login` and `emdash logout` ignoring `EMDASH_URL`. Without `--url`, they now use the site in `EMDASH_URL`, like the other commands, instead of always going to `http://localhost:4321`.

### Change 390

Applies to: `emdash@1.3.1` (patch)  
Source: [#4239](https://github.com/emdash-cms/emdash/pull/4239)

Fixes CLI commands failing behind Cloudflare Access once the EmDash access token saved by `emdash login` has expired. Refreshing the token now sends the custom headers from `--header`, `EMDASH_HEADERS` and `emdash login`, as every other request does. `EmDashClient` from `emdash/client` now also runs the `interceptors` you pass on its automatic token refresh request.

### Change 391

Applies to: `emdash@1.3.1` (patch)  
Source: [#4070](https://github.com/emdash-cms/emdash/pull/4070)

Fixes `createField` on D1 leaving a field in the schema without a backing column when the collection reaches the column limit. Failed fields can now be created after freeing a column, without a `FIELD_EXISTS` error.

### Change 392

Applies to: `emdash@1.3.1` (patch)  
Source: [#4161](https://github.com/emdash-cms/emdash/pull/4161)

Fix an issue where the redirect middleware would rerun a route and hide the original error when the route (or later middleware) threw. The catch block is now narrowed to the redirect lookup, so `next()` is called exactly once and route errors propagate to Astro. Failures during the middleware's own post-response work (404 logging and cache handling) are still caught and logged rather than propagated.

### Change 393

Applies to: `emdash@1.3.1` (patch)  
Source: [#4181](https://github.com/emdash-cms/emdash/pull/4181)

Fixes the admin dashboard showing the number of users to roles that cannot list users. The Users card, and `userCount` in the `GET /_emdash/api/dashboard` response, are now limited to Administrators.

### Change 394

Applies to: `emdash@1.3.1` (patch)  
Source: [#4170](https://github.com/emdash-cms/emdash/pull/4170)

Fixes `<Image>` from `emdash/ui` so images with a blurhash placeholder keep their focal point. The generated style previously omitted the separating semicolon between the placeholder background and `object-position`, which caused browsers to discard both declarations.

### Change 395

Applies to: `emdash@1.3.1` (patch)  
Source: [#4013](https://github.com/emdash-cms/emdash/pull/4013)

Fixes the admin login page so the help text under a provider's `LoginForm` is no longer hard-coded to "Enter your handle to sign in." for every provider.
  
  Providers can now export an optional `loginHelp` string or component from their admin entry. When `loginHelp` is absent, the page falls back to a neutral "Continue with {label}." message.
  
  The built-in AT Protocol provider keeps its handle-specific prompt and translates it using the admin's active locale. It requires `@lingui/react` as a peer dependency; if your package manager does not install peers automatically, install a compatible Lingui 5 version alongside the provider.

### Change 396

Applies to: `emdash@1.3.1` (patch)  
Source: [#4043](https://github.com/emdash-cms/emdash/pull/4043)

Fixes media previews and file downloads timing out on Node.js sites using S3-compatible storage, including Cloudflare R2, after repeated cache revalidation or HEAD requests.

### Change 397

Applies to: `emdash@1.3.1` (patch)  
Source: [#4024](https://github.com/emdash-cms/emdash/pull/4024)

Fixes `getEmDashCollection()` returning empty results when `where` or `orderBy` uses a custom field while migration `086_relations_structural` is pending. Reference fields become available on the next request after migrating, without waiting for the object cache to expire. Missing columns unrelated to caller fields are reported as collection-loading errors rather than filter warnings.

### Change 398

Applies to: `emdash@1.3.1` (patch)  
Source: [#4255](https://github.com/emdash-cms/emdash/pull/4255)

Fixes menu item create, update, and reorder requests accepting missing, cross-menu, or cyclic parents that can hide items from rendered menus. Invalid parent changes now return a validation error without changing the menu; reorder validation uses the final state of the batch.
  
  Unchanged parent links from older writes do not block label edits or reorders, so menus with legacy invalid data remain editable.

### Change 399

Applies to: `emdash@1.3.1` (patch)  
Source: [#4224](https://github.com/emdash-cms/emdash/pull/4224)

Fixes locale-aware queries when Astro locales use custom paths and codes, such as `{ path: "en", codes: ["en-US"] }`. Passing `Astro.currentLocale` to content, menu, taxonomy, and byline queries now matches rows stored under either the configured path or its codes. New writes use the path, while existing code-stamped rows keep their IDs, locale values, and associations. Reapplying seeds using either spelling reuses existing rows instead of creating duplicates.
  
  When both path- and code-stamped rows exist for the same slug or name, lookups and seed matching prefer the path, then codes in configuration order. Public content queries consider only published rows, so a draft path row does not hide a published code row. Existing rows are not merged or deleted: listings retain both, and row-ID lookups remain available. This read-side compatibility avoids a destructive data migration or manual renaming during upgrade.

### Change 400

Applies to: `emdash@1.3.1` (patch)  
Source: [#4229](https://github.com/emdash-cms/emdash/pull/4229)

Fixes repeated plugin storage index registration so unchanged declarations no longer rewrite the `_plugin_indexes` registry rows on every sync. This reduces background write traffic on D1 and other SQLite-backed deployments when index declarations have not changed.

### Change 401

Applies to: `emdash@1.3.1` (patch)  
Source: [#4220](https://github.com/emdash-cms/emdash/pull/4220)

Reduces database round trips for the `search()`, `searchCollection()`, and `getSuggestions()` helpers, including searches with no matches, to improve response times on Cloudflare D1. Empty or whitespace-only queries no longer query the database. Autocomplete also skips collections whose search indexes are missing.

### Change 402

Applies to: `emdash@1.3.1` (patch)  
Source: [#4201](https://github.com/emdash-cms/emdash/pull/4201)

Fixes captions being omitted from image field values and their generated TypeScript types. Image selection, content saves, and seed export/import preserve captions, including explicitly empty captions. Seed exports keep library defaults separately from per-use captions. Image and focal-point edits retain per-use captions unless the caption is explicitly edited. Templates should read the top-level `caption`; the legacy `meta.caption` alias stays consistent when present.
  
  For existing image fields whose captions were previously omitted, reselect the image or explicitly edit its caption, then save and publish the content entry. Upgrading alone does not fill captions into previously stored content values.

### Change 403

Applies to: `emdash@1.3.1` (patch)  
Source: [#4256](https://github.com/emdash-cms/emdash/pull/4256)

Fixes D1 parameter-limit errors when updating the status of up to 100 comments at once or saving content with more than 100 byline credits.

### Change 404

Applies to: `emdash@1.3.1` (patch)  
Source: [#4225](https://github.com/emdash-cms/emdash/pull/4225)

Fixes duplicate menu items and widgets when concurrent first requests apply the same seed through D1 bindings. Menu and widget replacements are atomic on D1 bindings, transactional SQLite, and PostgreSQL, so a failed replacement retains the previous items. This does not make replacements atomic on the Durable Object SQL backend.

### Change 405

Applies to: `emdash@1.3.1` (patch)  
Source: [#4221](https://github.com/emdash-cms/emdash/pull/4221)

Fixes the `Image` component from `emdash/ui` rejecting the `quality` prop during `astro check`. Quality now reaches both Astro image rendering paths and providers that support it, without leaking onto unoptimized `<img>` elements.
  
  Fixes EmDash's internal-media transforms on Cloudflare serving the full-size original for Astro quality presets or fractional and out-of-range numbers. Presets `low`, `mid`, `high`, and `max` map to 25, 50, 80, and 100; finite numbers are rounded and clamped to 1–100.

### Change 406

Applies to: `emdash@1.3.1` (patch)  
Source: [#4074](https://github.com/emdash-cms/emdash/pull/4074)

Fixes stale automatic slug-change redirects hiding new entries published at the old URL. Publishing an entry now removes the automatic redirect from its URL, so visitors can reach the new page.

### Change 407

Applies to: `emdash@1.3.1` (patch)  
Source: [#4179](https://github.com/emdash-cms/emdash/pull/4179)

Fixes Subscribers, and other users without `content:read_drafts`, seeing unpublished content through the content API and MCP tools. Asking for the terms or translations of a draft or scheduled entry now returns not found, and MCP `content_get` returns only the published version of an entry with unpublished changes.

### Change 408

Applies to: `emdash@1.3.1` (patch)  
Source: [#4203](https://github.com/emdash-cms/emdash/pull/4203)

Fixes pages that show categories, tags or term counts hanging with a 524 error for every visitor on a Cloudflare Workers isolate after one visitor disconnected while the isolate was loading taxonomy definitions or its list of collections.

### Change 409

Applies to: `emdash@1.3.1` (patch)  
Source: [#4106](https://github.com/emdash-cms/emdash/pull/4106)

Stop forcing `blank: true` on every new text link.
  
  TipTap's Link extension defaults `HTMLAttributes.target` to `"_blank"`. Because both the admin rich-text editor and the inline visual editor configured Link with only styling classes, the default survived deep-merge, so every link created with `setLink()` was serialized as `blank: true` and rendered with `target="_blank" rel="noopener noreferrer"`. Both editors now set `target: null` in their Link `HTMLAttributes`, so newly saved text links no longer open in a new tab unless an author explicitly chooses that option (available only for image links today).
  
  Existing content that already has `blank: true` is unchanged and will continue to open in a new tab.

### Change 410

Applies to: `emdash@1.3.1` (patch)  
Source: [#4207](https://github.com/emdash-cms/emdash/pull/4207)

Fixes edits disappearing after unpublishing an entry in a collection without revisions: the editor showed the previously published content after every save, and the next save wrote it back over the edits. Saves now keep the edits, including on entries unpublished before this release.

### Change 411

Applies to: `emdash@1.3.0` (minor)  
Source: [#4117](https://github.com/emdash-cms/emdash/pull/4117)

Updates the visual-editing rich text editor's selection toolbar and slash menu to match the admin editor's.
  
  Selecting text now shows the admin's toolbar: a Turn into menu, link, bold, italic, underline, strikethrough, inline code, and a More menu with subscript, superscript, alignment, and Clear formatting. With the caret in a link, a bar shows where it goes, with buttons to edit or remove it, and clicking a link no longer opens it in a new tab. A typed bare domain such as `example.com` links to `https://example.com`, and a link the editor can't use is refused with a message.
  
  The slash menu now groups its commands, shows each one's Markdown shortcut and description, ranks matches as you type (`/bl` finds Bullet List), and finds Heading 4 to 6 by name. Headings 4 to 6 now show at their own size while editing instead of as Heading 1. Both menus follow the system's light or dark theme and stay readable in dark mode.

### Change 412

Applies to: `emdash@1.3.0` (minor)  
Source: [#4137](https://github.com/emdash-cms/emdash/pull/4137)

Adds an image picker and an image toolbar to the visual-editing rich text editor.
  
  Typing `/image` now opens a picker below the line instead of a full-screen dialog. It shows the media library nine images a page, newest first, with a tab for each media provider the site has set up. One click, or the arrow keys and Enter, inserts an image.
  
  The picker no longer uploads images. To use a new image, upload it to the media library in the admin first, then choose it with `/image`. When the library is empty, the picker links to the media library, which opens in a new tab.
  
  Images now show as they publish, with their alignment and a caption field right underneath. Selecting one shows a toolbar to replace it, edit its alt text, or delete it. Replacing an image keeps its caption and takes the new image's alt text.
  
  Typing `/image` now opens a picker only in the editor it was typed in, not in every editor on the page, and an inserted image no longer gets its file name as its alt text. An image inserted from a line inside a quote or list now goes after the quote or list; saving used to drop an image inside one.

### Change 413

Applies to: `emdash@1.3.0` (minor)  
Source: [#4068](https://github.com/emdash-cms/emdash/pull/4068)

Adds `emdash migrate --take-over-lock <id>`, which applies pending migrations under a stuck D1 migration lock without freeing it first. Releasing the lock with `--release-lock` and then running `emdash migrate` let a Worker in `auto` mode take the free lock in between, and the apply failed with a lock error.
  
  ```sh
  pnpm emdash migrate --take-over-lock 1788264000000
  ```
  
  Like `--release-lock`, it asks you to confirm the target, or needs `--expected-target-fingerprint` in a non-interactive shell.

### Change 414

Applies to: `emdash@1.3.0` (minor)  
Source: [#4136](https://github.com/emdash-cms/emdash/pull/4136)

Adds readable revision history to the content editor. Selecting a version in the **Revisions** panel shows it in place, read-only, with added text highlighted and removed text struck through in the color of the person who saved it. The selected version lists its changes in plain words, such as "Changed the title", and selecting one scrolls to it. **Restore** moves to a bar at the bottom of the editor, and a version that matches an earlier one is marked "Restored from" with that version's date. **Save** and **Publish** pause while a version is open. The panel no longer shows raw JSON.
  
  The revisions list API (`GET /_emdash/api/content/{collection}/{id}/revisions`) and the MCP `revision_list` tool include each revision's `author` as `{ id, name }`, or `null` when no author was recorded or the account no longer exists, so editors without access to user management can see who saved each version.
  
  `ContentEditor`'s `onRevisionRestored` callback can now return a promise. The restore stays pending until it settles, and the restore dialog shows the error if it rejects. When a host passes this callback, the restored version stays on screen until `item` carries the restored draft, and the writer can't go back to editing before then. The editor still refreshes the entry's `content` and `revisions` queries, so a host that reads `item` from the entry's `content` query needs no change. Other hosts must reload `item` from the callback.

### Change 415

Applies to: `emdash@1.3.0` (minor)  
Source: [#3623](https://github.com/emdash-cms/emdash/pull/3623)

Adds a **Disallow AI training** option to **Settings > SEO**. When it is on, `/robots.txt` disallows the AI training crawlers and opt-out tokens `Amazonbot`, `Applebot-Extended`, `Bytespider`, `CCBot`, `ClaudeBot`, `Google-Extended`, `GPTBot`, and `meta-externalagent`, and adds a `Content-Signal: search=yes, ai-train=no` line. Search engine access stays as your other rules define it. The rules are added to both the default and a custom `robots.txt`. The option is also available as `seo.disallowAiTraining` in the settings API and the MCP `settings_update` tool. It is off by default, so existing `robots.txt` output is unchanged.

### Change 416

Applies to: `emdash@1.3.0` (patch)  
Source: [#4034](https://github.com/emdash-cms/emdash/pull/4034)

Fixes `emdash whoami` failing on sites behind Cloudflare Access: it now sends the headers from `--header` and `EMDASH_HEADERS` and reads `EMDASH_URL`, like the other commands. Without a token on localhost, it now signs in through the dev bypass and reports the dev user, and exits 1 when no site answers or the site isn't running under `astro dev`, so scripts can use it as a reachability check.

### Change 417

Applies to: `emdash@1.3.0` (patch)  
Source: [#3955](https://github.com/emdash-cms/emdash/pull/3955)

Fixes `<CommentForm>` making right-to-left pages (`<html dir="rtl">`) about 10,000 pixels wider, with a horizontal scrollbar. This happened on every such page in Firefox, and in Chrome and Safari when the form or an element around it is positioned, for example with `position: relative`. On right-to-left pages, `<Comments>` now also indents threaded replies from the right, and the separator before a signed-in commenter's email in `<CommentForm>` no longer touches the email.

### Change 418

Applies to: `emdash@1.3.0` (patch)  
Source: [#3907](https://github.com/emdash-cms/emdash/pull/3907)

Reduces `getComments()` to a single database query when the approved comment list fits on one page.
  
  Pages rendering comments previously ran a `COUNT` query followed by the list query, even when the result was not truncated. `getComments()` now fetches the list first and derives the total from the returned rows whenever cursor pagination indicates there are no more pages, falling back to `COUNT` only for posts that exceed the page limit. Cache misses on sites without an object cache benefit most.

### Change 419

Applies to: `emdash@1.3.0` (patch)  
Source: [#4133](https://github.com/emdash-cms/emdash/pull/4133)

Fixes Contributors being unable to save changes to their own drafts. A Contributor could create an entry, but the next save, the entry lock, and setting categories or tags returned 403. Contributors can now edit their own entries while they are drafts, in the admin, the REST API, and the MCP `content_update` tool. They still cannot edit entries once they are published or scheduled, or publish them.
  
  The new `content:edit_own_drafts` permission grants this and is held by Contributor and every higher role. No other role's permissions change.

### Change 420

Applies to: `emdash@1.3.0` (patch)  
Source: [#3937](https://github.com/emdash-cms/emdash/pull/3937)

Fixes slower page loads for logged-out visitors on D1 with `session: "auto"` or `"primary-first"` and no `coalesce`. A session runs a request's queries one at a time, so EmDash's preload of site settings, menus, widget areas, and taxonomy terms for HTML pages delayed the page's own first query and added queries the page might never use. In that setup EmDash no longer preloads them; those queries run only when the page uses them. Sites with `coalesce: true` keep the preload, batched into one round trip.
  
  New Cloudflare sites from the templates now use `d1({ binding: "DB", session: "auto", coalesce: true })`, so reads issued together share one D1 round trip, with or without read replication. To get the same on an existing site, set `session: "auto"` (or `"primary-first"`) and `coalesce: true` in its `d1()` call; `coalesce` has no effect without a session. `coalesce` is experimental: a read and a write started together may run write-first, so await a read before a write that must not affect it.

### Change 421

Applies to: `emdash@1.3.0` (patch)  
Source: [#4171](https://github.com/emdash-cms/emdash/pull/4171)

Fixes the admin dashboard for users without `content:read_drafts`, such as Subscribers. Recent activity and collection counts now include only published entries, matching what these users can open elsewhere in the admin, and scheduled-publication policy notices are no longer shown to them. Contributors and above see the dashboard as before.

### Change 422

Applies to: `emdash@1.3.0` (patch)  
Source: [#4128](https://github.com/emdash-cms/emdash/pull/4128)

On sites that use a route cache such as Workers Cache, creating or duplicating an entry no longer purges cached pages. The new entry is a draft that no public page shows, so pages that list the collection stay cached until a later change to published content. This applies to `POST /_emdash/api/content/{collection}`, `POST /_emdash/api/content/{collection}/{id}/duplicate`, and the `content_create` and `content_duplicate` MCP tools. `content_create` with `status: "published"` still purges the collection and the new entry.

### Change 423

Applies to: `emdash@1.3.0` (patch)  
Source: [#4000](https://github.com/emdash-cms/emdash/pull/4000)

Fixes first-user passkey registration so the newly created Admin is authenticated immediately after registration verification. Clicking "Open the dashboard" now opens the dashboard instead of redirecting to the login page.

### Change 424

Applies to: `emdash@1.3.0` (patch)  
Source: [#4073](https://github.com/emdash-cms/emdash/pull/4073)

Fixes force-deleting a collection so it also removes the entries' records in shared tables: revisions, SEO data, comments, content bylines, taxonomy assignments, entry locks, and the revision prune queue. Previously these rows were left behind because only the content table, FTS table, and collection row were dropped.

### Change 425

Applies to: `emdash@1.3.0` (patch)  
Source: [#4045](https://github.com/emdash-cms/emdash/pull/4045)

Fixes site settings updates during a running export so the export's `write_epoch` bump happens inside the same transaction. If the export fence cannot record the write, the settings update now rolls back instead of committing invisibly to the export.

### Change 426

Applies to: `emdash@1.3.0` (patch)  
Source: [#3824](https://github.com/emdash-cms/emdash/pull/3824)

Fixes MCP `content_create` and `content_update` rejecting writes that omit a blocks field with "must be an array". A create that omits a blocks field treats it as empty, and an update keeps the stored blocks. Supplied non-array values are still rejected.

### Change 427

Applies to: `emdash@1.3.0` (patch)  
Source: [#3885](https://github.com/emdash-cms/emdash/pull/3885)

Fix plugin storage cursor behavior when the anchor row of an ordered page is deleted. `PluginStorageRepository.query()` now encodes scalar ordered field values into the cursor and compares subsequent pages against those values, so ascending walks no longer end early and descending walks no longer restart from the top. Cursors for non-scalar values (objects or arrays) or very long strings fall back to the anchor-row lookup used before this fix, keeping those pages working while still surfacing a clear invalid-cursor error when that anchor row has been deleted. Legacy cursors that do not contain the field values still work under the same fallback.

### Change 428

Applies to: `emdash@1.3.0` (patch)  
Source: [#3825](https://github.com/emdash-cms/emdash/pull/3825)

Fixes content writes to single-type blocks fields rejecting blocks that omit `_type`, including nested Markdown conversion over MCP and the TypeScript client. EmDash infers the only allowed type on ordinary writes; multiple allowed types, seed files, and stored blocks of a different type still require an explicit `_type`. Explicit invalid types remain errors.

### Change 429

Applies to: `emdash@1.3.0` (patch)  
Source: [#3942](https://github.com/emdash-cms/emdash/pull/3942)

Fixes the visual-editing rich text editor adding a revision to the entry's history every time it saves on blur. Its saves now replace the pending draft revision, like the admin editor's autosave.

### Change 430

Applies to: `emdash@1.3.0` (patch)  
Source: [#3982](https://github.com/emdash-cms/emdash/pull/3982)

Fixes new and changed redirects being ignored for pages already in the Workers Cache. Saving a redirect for an exact path now clears the cached page at that path.

### Change 431

Applies to: `emdash@1.3.0` (patch)  
Source: [#4102](https://github.com/emdash-cms/emdash/pull/4102)

Fixes the MCP `content_create` tool so it accepts optional `seo` and `publishedAt` fields and persists them in the same call. Agents no longer need to create a post and then call `content_update` just to set SEO metadata or backdate an item. `publishedAt` is gated behind the `content:publish_any` permission, matching the REST API and `content_update`.

### Change 432

Applies to: `emdash@1.3.0` (patch)  
Source: [#3791](https://github.com/emdash-cms/emdash/pull/3791)

Fixes two problems with number fields in the content editor. Clearing a number field now saves it as empty instead of `0`, which previously failed a field's minimum (such as `min: 1`) or silently stored zero. Decimal values such as `4.50` no longer block the Save button with the browser's "nearest valid values" message, while `integer` fields keep stepping in whole numbers.

### Change 433

Applies to: `emdash@1.3.0` (patch)  
Source: [#3202](https://github.com/emdash-cms/emdash/pull/3202)

Fixes full-text search so queries containing lowercase words like "and", "or", "not" or "near" are no longer parsed as FTS5 operators. This restores results for searches with possessive apostrophes and keeps prefix matching for those queries.

### Change 434

Applies to: `emdash@1.3.0` (patch)  
Source: [#4092](https://github.com/emdash-cms/emdash/pull/4092)

Fixes WordPress imports through the EmDash Exporter plugin losing Advanced Custom Fields values: a field stored on only one post was never created, and a repeater row that only one post had was lost. For ACF field groups assigned to a post type, the import now creates a field for every ACF field and stores selects, checkboxes, repeaters, groups, relationships and other structured values as JSON. Relationship, post object, user and taxonomy values that arrive as WordPress posts, users or terms keep only their IDs, so a related post's content and password or a user's password hash are not copied into EmDash. A collection from an earlier import keeps the fields it has, so its repeaters still arrive as one field per row and sub-field.
  
  #### What should I do?
  
  Running the import again skips entries that already exist, so if you imported ACF relationship, post object or user fields through the exporter with an earlier version, check those JSON fields for whole WordPress posts and users yourself.

### Change 435

Applies to: `emdash@1.3.0` (patch)  
Source: [#988](https://github.com/emdash-cms/emdash/pull/988)

Fixes MCP tool names for plugins with scoped IDs such as `@acme/calendar`: their tools are listed as `acme__calendar__<tool>`, which MCP clients accept. Update saved calls that use the old scoped names. Plugins with plain IDs keep their names, and the admin plugin list displays the generated names before consent.
  
  A plugin tool whose JSON Schema cannot be read no longer stops other tools from loading. Unreadable input schemas accept object inputs for route validation; unreadable output schemas are omitted. Duplicate generated names keep the first tool and log a warning instead of disabling the MCP endpoint.

### Change 436

Applies to: `emdash@1.3.0` (patch)  
Source: [#3584](https://github.com/emdash-cms/emdash/pull/3584)

Removes up to two database round trips from the first request after a cold start on sites with the plugin marketplace or registry enabled.
  
  With the sandbox disabled (`sandbox: false`), a failure to load the in-process plugin adapter now stops startup with an error instead of silently starting without any marketplace plugins, matching how sandboxed plugins listed in the integration config already behave.

### Change 437

Applies to: `emdash@1.3.0` (patch)  
Source: [#4005](https://github.com/emdash-cms/emdash/pull/4005)

Fixes server-rendered pages that inspect public plugin route metadata before dispatching, so logged-out visitors can load plugin data. Public metadata is available through `getPublicPluginRouteMeta` for both visitors and signed-in users. Private route metadata stays on the signed-in `getPluginRouteMeta` helper.

### Change 438

Applies to: `emdash@1.3.0` (patch)  
Source: [#2768](https://github.com/emdash-cms/emdash/pull/2768)

Fixes scheduled maintenance stopping after the initialization request in Cloudflare `astro dev`. EmDash now drives its own maintenance through a dev-only workerd route from the long-lived dev server, keeping plugin cron jobs, scheduled publishing, cleanup, and declared plugin storage index creation running between requests without invoking application-wide scheduled jobs. Also works with HTTPS dev servers, including self-signed certificates.

### Change 439

Applies to: `emdash@1.3.0` (patch)  
Source: [#3997](https://github.com/emdash-cms/emdash/pull/3997)

Fixes Astro's route cache, such as Workers Cache, storing a page at a redirect's source after the redirect was saved. A Worker isolate that had not yet reloaded its redirect rules could render the old page and the route cache kept it, even after the cached page was purged. Before the route cache stores a response, the redirect middleware now checks that its rules are current and answers with the redirect when they have changed. This costs one database read for each response the route cache stores; other responses are unchanged.

### Change 440

Applies to: `emdash@1.3.0` (patch)  
Source: [#4097](https://github.com/emdash-cms/emdash/pull/4097)

Fixes oversized plugin screenshots failing to load in the admin registry gallery with HTTP 413.
  
  The registry artifact proxy now requests the `feed_fullsize` image preset for screenshots instead of `feed_thumbnail`. This aligns the admin preview with the public plugin site and avoids the lossless upscaling that pushed modest source images over the 1 MiB proxy cap.

### Change 441

Applies to: `emdash@1.3.0` (patch)  
Source: [#4072](https://github.com/emdash-cms/emdash/pull/4072)

Fixes the datetime normalization migration taking hours on large Cloudflare D1 sites and starting over after every interruption. It now writes changed rows in batches, and running `emdash migrate` again after a failed write continues from the last written batch.

### Change 442

Applies to: `emdash@1.3.0` (patch)  
Source: [#4044](https://github.com/emdash-cms/emdash/pull/4044)

Fix saving a draft when retired fields remain only in the published content row. A full read-then-write update no longer fails validation for keys the entry already stores in its live data but that are absent from the current draft revision. Genuinely never-stored unknown keys are still rejected.

### Change 443

Applies to: `emdash@1.3.0` (patch)  
Source: [#3987](https://github.com/emdash-cms/emdash/pull/3987)

Fixes saves in the admin and through MCP reporting an error when the configured cache provider fails to purge, although the change was already saved. These saves now report success, and the failed purge is logged.

### Change 444

Applies to: `emdash@1.3.0` (patch)  
Source: [#3921](https://github.com/emdash-cms/emdash/pull/3921)

Fixes `emdash seed` to avoid leaking duplicate media rows and adds `--skip-media` for storage-less seeds.
  
  - `$media` references now deduplicate against existing ready media rows by content hash, so re-running `emdash seed ... --on-conflict=update` reuses the same rows instead of creating new ones each time.
  - New `--skip-media` flag resolves `$media` references to external URLs without downloading files or creating local `./uploads`, which is useful when seeding a site whose media lives in remote object storage.

### Change 445

Applies to: `emdash@1.3.0` (patch)  
Source: [#4014](https://github.com/emdash-cms/emdash/pull/4014)

Fixes visual editing selecting all of a text field's text when it is clicked, which made the first keystroke replace the whole value. A click now places the caret where it lands, including on a field inside a link, and text selected by dragging stays selected.

### Change 446

Applies to: `emdash@1.3.0` (patch)  
Source: [#3942](https://github.com/emdash-cms/emdash/pull/3942)

Fixes visual editing for empty Portable Text fields, such as the body of a new post. Edit mode now renders the inline editor for them, so the field can be written on the page instead of having no editor at all. The empty editor stays blank until it is clicked, then shows a "Type / for commands..." hint. In edit mode, an empty Portable Text field reads as an empty array instead of `null`.

### Change 447

Applies to: `emdash@1.3.0` (patch)  
Source: [#4058](https://github.com/emdash-cms/emdash/pull/4058)

Warns during `astro build` and `astro dev` when the installed `@emdash-cms/cloudflare` version differs from `emdash`. The adapter depends on the exact `emdash` version it was released with, so upgrading only one of the two packages installs a second copy of `emdash` that the adapter runs against. The warning names both versions and the command to install matching ones.

### Change 448

Applies to: `emdash@1.3.0` (patch)  
Source: [#3265](https://github.com/emdash-cms/emdash/pull/3265)

Fixes `getEmDashCollection`'s `where` filter so an object with none of `gt`, `gte`, `lt` or `lte` (such as `{ in: [...] }`) now logs a warning instead of silently returning unfiltered rows. Long array values no longer fail on Cloudflare D1 with "too many SQL variables": the longest arrays are each bound as one JSON parameter, keeping ordering and paging in the database on SQLite, D1 and PostgreSQL. Values bound that way compare as text.

### Change 449

Applies to: `emdash@1.3.0` (patch)  
Source: [#4056](https://github.com/emdash-cms/emdash/pull/4056)

Fixes WordPress WXR imports overcounting skipped items. The "skipped (already exists)" count in the admin, and the `skipped` value returned by `POST /_emdash/api/import/wordpress/execute`, now only include entries whose slug already exists in the target collection and locale. Menu items, reusable blocks (imported as sections), revisions and post types you disabled are no longer counted. The "X of Y" progress shown during the import no longer runs past the number of selected items.

### Change 450

Applies to: `emdash@1.3.0` (patch)  
Source: [#4113](https://github.com/emdash-cms/emdash/pull/4113)

Send an identifying `User-Agent: EmDash-Importer/1.0` header on all WordPress plugin importer requests. Without this header, hosts that block requests with an empty User-Agent (such as ScalaHosting's bot filter) returned 403 during analyze and media import. The plugin API fetcher now adds the header to every request, and direct media downloads from `fetchMedia` send the same value. This matches the existing media import route behavior.

### Change 451

Applies to: `emdash@1.3.0` (patch)  
Source: [#4150](https://github.com/emdash-cms/emdash/pull/4150)

Explains why the WordPress exporter import can't connect when Cloudflare's bot protection answers with a challenge page. The URL check and the analyze and import steps now say that bot protection blocked the request and how to let it through, instead of reporting that WordPress couldn't be detected or that the analysis failed. In this case the analyze and execute endpoints return the `WP_SITE_CHALLENGE` error code with status 502, and probe results include `challenged: true`.

### Change 452

Applies to: `emdash@1.3.0` (patch)  
Source: [#4150](https://github.com/emdash-cms/emdash/pull/4150)

Stops a WordPress exporter import with the bot-protection message when Cloudflare challenges a request for taxonomies, menus, site settings, or the media list. Previously the import skipped that part without telling you and finished without it. The analyze and execute endpoints now return `WP_SITE_CHALLENGE` with status 502 in these cases too.

### Change 453

Applies to: `emdash@1.3.0` (patch)  
Source: [#3892](https://github.com/emdash-cms/emdash/pull/3892)

Fixes the WordPress export file (WXR) import in the admin keeping links to the old WordPress domain in imported content. Links to the source site are now rewritten to root-relative paths. The WordPress permalink structure is kept (for example `/2024/05/my-post/`), so add redirects if your routes differ. Links to uploaded files stay absolute, including in raw HTML blocks, which the WordPress plugin import previously turned into broken relative `/wp-content/` links. Links inside reusable blocks imported as sections are not changed.
  
  The import analysis now also shows the real site title and address instead of a generic "WordPress Site" heading. For programmatic use, `parseWxrString` now returns the export's site metadata (it was always empty before), and content fetched through `wxrSource` gets the same link rewriting.

### Change 454

Applies to: `emdash@1.3.0` (patch)  
Source: [#4090](https://github.com/emdash-cms/emdash/pull/4090)

Fixes WordPress XML imports creating `acf_field` and `acf_field_group` collections full of serialized field settings on sites that use Advanced Custom Fields. The admin import now skips ACF's own post types, as it already does for WordPress internals such as revisions and menu items. Collections created by earlier imports stay in place; delete them in the admin if you don't need them.

### Change 455

Applies to: `emdash@1.3.0` (patch)  
Source: [#4123](https://github.com/emdash-cms/emdash/pull/4123)

Fixes `media:afterUpload` hooks being silently dropped for REST API multipart uploads and MCP `media_create` uploads on Cloudflare Workers. Both upload paths now defer hook execution through `after()`, matching the admin confirm flow so hooks that perform async work complete as expected.

### Change 456

Applies to: `emdash@1.2.0` (minor)  
Source: [#3056](https://github.com/emdash-cms/emdash/pull/3056)

Adds an `admin.locales` option that limits the admin interface to the languages a site uses, which makes the admin bundle smaller.
  
  ```js
  emdash({
  	admin: { locales: ["en", "de"] },
  });
  ```
  
  Only the listed languages are built into the admin and offered in its language switcher. Users whose preferred languages aren't listed see English. `en` is always included as the fallback, even when the list leaves it out, so `admin: { locales: ["en-GB"] }` still ships English alongside British English. A code the admin doesn't ship fails the build, and the error lists the available codes. Sites that don't set the option keep every language.

### Change 457

Applies to: `emdash@1.2.0` (minor)  
Source: [#3877](https://github.com/emdash-cms/emdash/pull/3877)

Updates the admin user editor to show the name as read-only, with a hint to change it at the identity provider, when an external auth provider such as Cloudflare Access syncs names (the default). Previously the field looked editable, but the change was replaced on that user's next request. Set `syncName: false` in the provider config to make names editable again.

### Change 458

Applies to: `emdash@1.2.0` (minor)  
Source: [#3744](https://github.com/emdash-cms/emdash/pull/3744)

Adds a **Change domain** dialog to **Settings > General** for moving a site to a new domain. Before it changes the **Site URL**, EmDash checks that the new domain serves the site. Links in emails and plugins, sitemaps, `robots.txt`, hreflang links, social image URLs, and canonical links set in the SEO panel then use the new domain. If the check can't reach the site, for example on `localhost` or behind a login, the dialog offers to store the address without the check.
  
  The **Site URL** field becomes read-only, and saving **Settings > General** no longer writes it. When `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL` is set, the page names that address, which links in emails and plugins keep using.
  
  Passkeys only work at the address where they were created. After a move, keep signing in at the old address, or sign in at the new one with an email link and add a passkey there.

### Change 459

Applies to: `emdash@1.2.0` (minor)  
Source: [#3697](https://github.com/emdash-cms/emdash/pull/3697)

Adds a `labels` prop to the `Comments` and `CommentForm` components from `emdash/ui/comments`, so sites can translate the comment heading, member badge, Like button, form fields, submit button, and status messages. Keys you leave out keep their English defaults.
  
  `Comments` now formats comment dates in the page locale (`Astro.currentLocale`) instead of always using `en-US`, and accepts a `locale` prop to override it. Sites without Astro i18n routing still show `en-US` dates; pass `locale="en-US"` to keep the previous format on a localized site.
  
  After a successful submission, `CommentForm` now says "Comment published" when the comment is approved immediately and "Comment submitted for review" when it waits for moderation, instead of always showing "Comment submitted!".

### Change 460

Applies to: `emdash@1.2.0` (minor)  
Source: [#3744](https://github.com/emdash-cms/emdash/pull/3744)

Adds an **Email users** action to **Settings > General** that tells every other active user where the site now lives. Each user gets an email with a button to the sign-in page at the configured `siteUrl`, or the **Site URL** when none is set, and a note that passkeys from the old address don't work there. The email does not sign anyone in. The action needs an email provider, passkey sign-in, and the `users:manage` permission, and shows how many emails were sent and how many the provider rejected.
  
  The emails come from the new `POST /_emdash/api/settings/domain/notify` endpoint. It accepts signed-in sessions only and can be used 3 times per hour per site.

### Change 461

Applies to: `emdash@1.2.0` (minor)  
Source: [#3827](https://github.com/emdash-cms/emdash/pull/3827)

Adds a video block to the rich text editor. Type `/video` to choose a Media Library video or upload one. Closing the picker leaves an empty video block in place, which you can fill later by clicking it or dropping a video file on it. Video files dropped or pasted anywhere in the text also upload to the Media Library and appear where you dropped them. The video plays in the editor at the width of the text, with a caption field under it and **Replace video** and **Delete video** in its corner. A video's **Used in** tab in the Media Library lists the entries that use it in a video block.
  
  On the site, `Video` from `emdash/ui` renders the `video` block as the browser's own player with its caption. Media Library videos play from your storage's public URL when one is configured, and need the block's `asset.url`: a block without one renders nothing on the site, and the editor shows it as unplayable. A block whose `asset.provider` names a media provider renders from that provider's embed. An empty video block is saved without `asset` and renders nothing.
  
  Uploads follow `maxUploadSize`, 50 MiB by default. The admin's content security policy now allows media from `blob:` and `https:` URLs (`media-src 'self' blob: https:`), as it already did for images. This lets the admin read a video's size before uploading it, and preview a video block whose `asset.url` is on another site. Before, videos uploaded from the admin in production were saved without a width and height.
  
  #### What should I do?
  
  - If a plugin already defines a `video` block, the editor keeps using the plugin's block: it doesn't offer the built-in Video block, and dropped video files aren't uploaded. On the site, the plugin's renderer still wins; a plugin without one gets `Video` for blocks that have only the built-in fields. In TypeScript, narrowing `PortableTextBlock` on `_type === "video"` now gives `PortableTextVideoBlock | PortableTextUnknownBlock`, so reading the plugin's own fields needs a check.
  - If you edit Portable Text with `portableTextToProsemirror` and `prosemirrorToPortableText` from `emdash` in your own TipTap editor, add a `videoBlock` node with the attributes `src`, `mediaId`, `provider`, `caption`, `width` and `height` to its schema. `portableTextToProsemirror` turns every built-in video block into that node, and a schema without it can't load the document.
  - The media usage API and `emdash/client` can now return the reference type `"portable_text_video"` for a video used in a video block. Code that checks every reference type, or validates the list, needs to accept it.
  - With Astro's content security policy turned on and media on another host, allow that host in `media-src`.

### Change 462

Applies to: `emdash@1.2.0` (minor)  
Source: [#3773](https://github.com/emdash-cms/emdash/pull/3773)

Adds numbered pages to every collection list in the admin. The All and Trash tabs load one page of entries at a time, so a collection opens with 20 entries instead of fetching 100, and both tabs use the Media Library's pagination footer pinned to the bottom of the screen: the entry range, 20, 50, or 100 entries per page, and controls to jump to any page. The Trash badge counts every trashed entry instead of stopping at 50, and every trashed entry is reachable.
  
  Selections persist across pages. Changing the search, a filter, the locale, or the collection clears them.
  
  `GET /_emdash/api/content/{collection}` and `GET /_emdash/api/content/{collection}/trash` accept a 1-based `page` parameter instead of `cursor`. A numbered page returns `total` and no `nextCursor`, and sending both `page` and `cursor` returns a `400` validation error. Cursor pagination is unchanged.
  
  `ContentList` accepts optional `pagination` and `trashPagination` props for numbered pages; without them it behaves as before.

### Change 463

Applies to: `emdash@1.2.0` (minor)  
Source: [#3744](https://github.com/emdash-cms/emdash/pull/3744)

Adds a **Continue on** button to **Settings > General** after a site moves to a new domain. Passkeys only work at the address where they were created, so a user signed in at the old address can select the button to sign in at the new one without email. The single-use link expires after 5 minutes and opens **Settings > Security**, ready to add a passkey for the new address. The button appears when you are signed in at an address other than the **Site URL**, or the configured `siteUrl` when one is set. It is not shown when an external provider such as Cloudflare Access handles sign-in.
  
  The link comes from the new `POST /_emdash/api/auth/handover` endpoint, which accepts signed-in sessions only and allows 5 links per user every 5 minutes. `GET /_emdash/api/settings/domain` now also returns `siteOrigin`, the address the link points to.
  
  `@emdash-cms/auth` exports `createMagicLinkUrl()`, which creates a single-use sign-in link without sending an email.

### Change 464

Applies to: `emdash@1.2.0` (patch)  
Source: [#3781](https://github.com/emdash-cms/emdash/pull/3781)

Fixes locally stored images being served as unoptimized originals on sites that set their public origin with `EMDASH_SITE_URL` or `SITE_URL` instead of `siteUrl`, such as Node.js deployments behind an HTTPS reverse proxy. The variable must be set when `astro build` runs; a value set only in the runtime environment does not enable image optimization.

### Change 465

Applies to: `emdash@1.2.0` (patch)  
Source: [#3767](https://github.com/emdash-cms/emdash/pull/3767)

Fixes API token "Last used" dates and the cleanup of expired authentication and rate-limit records on Cloudflare Workers, where the Worker could stop before these writes finished. These writes now finish after the response is sent, and a failure is logged instead of ignored.

### Change 466

Applies to: `emdash@1.2.0` (patch)  
Source: [#3753](https://github.com/emdash-cms/emdash/pull/3753)

Fixes scheduled 404-log cleanup to run only when the table has grown past its cap. The check uses a bounded sample, so most cron ticks no longer scan the entire `_emdash_404_log` table when there is nothing to evict. This prevents the per-minute cleanup from consuming a large D1 row-read budget for tables that are below the limit.

### Change 467

Applies to: `emdash@1.2.0` (patch)  
Source: [#3762](https://github.com/emdash-cms/emdash/pull/3762)

Fixes WordPress imports turning tables in Classic editor posts into a single paragraph. Tables whose cells hold only text now import as tables, keeping their rows, header row, formatting and links. Tables with images, headings, lists or merged cells, with a caption or footer rows, or inside a `<div>` or `<figure>` keep their previous output.
  
  `gutenbergToPortableText()` also sets `hasHeaderRow: true` on tables whose first row holds only `<th>` cells.

### Change 468

Applies to: `emdash@1.2.0` (patch)  
Source: [#3802](https://github.com/emdash-cms/emdash/pull/3802)

Fixes `getEmDashCollection()` returning published content in edit mode and preview, while `getEmDashEntry()` returned the draft. Lists now show each entry's draft revision to editors in edit mode, and the draft of the previewed entry to a preview link, so inline edits made on a list page no longer appear to revert after saving and previews of list pages show the changes. Other entries in a preview, and all public requests, still get published content.

### Change 469

Applies to: `emdash@1.2.0` (patch)  
Source: [#3631](https://github.com/emdash-cms/emdash/pull/3631)

Fixes `comment:afterCreate` hooks being cut short on Cloudflare Workers. The hooks for a new comment ran as fire-and-forget work that the host did not keep alive, so they could be cancelled as soon as the response was sent. Sandboxed plugins, which call back into the host for settings and email, were stopped at their first call and never ran: a plugin that emails admins about new comments sent nothing. These hooks now run through the host's `waitUntil`, after the response, until they finish.

### Change 470

Applies to: `emdash@1.2.0` (patch)  
Source: [#3381](https://github.com/emdash-cms/emdash/pull/3381)

Fixes comment listings so a fractional `limit` no longer fails with a 500. The page size is rounded down to a whole number on the public comments endpoint, the moderation inbox, and plugin comment reads, and a non-numeric `limit` uses the default of 50.

### Change 471

Applies to: `emdash@1.2.0` (patch)  
Source: [#3785](https://github.com/emdash-cms/emdash/pull/3785)

Fixes `plugin:install` and `plugin:activate` never running for plugins registered in the `plugins` array of `astro.config.mjs`, so setup such as `ctx.cron.schedule()` in `plugin:activate` now takes effect.
  
  Each plugin's hooks run once, when the site first starts with that plugin. On existing sites, this happens on the first start after upgrading for every plugin in `plugins` that you have never enabled, disabled, or changed MCP access for in the admin. A `plugin:install` hook that is not safe to run on a site where the plugin is already in use will run then, so check your plugins before upgrading.
  
  If either hook throws, EmDash logs the error and disables the plugin instead of retrying on every start. Re-enable it from the Plugins page after fixing the problem; this runs `plugin:activate` again.

### Change 472

Applies to: `emdash@1.2.0` (patch)  
Source: [#3930](https://github.com/emdash-cms/emdash/pull/3930)

Fixes `PUT /_emdash/api/content/{collection}/{id}` so a save that carries `_rev` can no longer overwrite a change another writer saved while the request was being processed. The token was checked once against the first read of the entry, and a save that landed before the entry was read again for the write went unnoticed. The version used by the write is now checked against `_rev` as well, and a mismatch returns `409 CONFLICT`. Saves without `_rev` are unchanged.

### Change 473

Applies to: `emdash@1.2.0` (patch)  
Source: [#3911](https://github.com/emdash-cms/emdash/pull/3911)

Load `EMDASH_ENCRYPTION_KEY` from the project `.env` into `process.env` during `astro dev`. This lets freshly scaffolded Node.js sites save plugin settings declared with `type: "secret"` without first exporting the `.env` file into the shell. Existing environment variables are honored and never overwritten; other EmDash variables are not copied so that `.env` values intended for production do not override generated dev values.

### Change 474

Applies to: `emdash@1.2.0` (patch)  
Source: [#3744](https://github.com/emdash-cms/emdash/pull/3744)

Fixes email links pointing to the address a site was set up on after it moved to a new domain. Sign-in, invitation, self-signup, recovery, and comment notification emails now use the **Site URL** from **Settings > General** when `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL` is not configured, and fall back to the setup address when the field is empty. Only the origin of the **Site URL** is used, and it must use `https://` unless the host is a loopback address. A configured `siteUrl` still takes precedence. `emdash export-seed` no longer copies the **Site URL** into the seed.
  
  If you don't configure `siteUrl` and the **Site URL** field holds an address that doesn't serve this site's admin, for example an old domain, links in these emails point there after upgrading. Check the field before upgrading; clearing it restores the previous behavior. Seeds that set `settings.url`, including seeds exported by earlier versions, still fill in the **Site URL**, so remove `url` from a seed copied from another site before using it.

### Change 475

Applies to: `emdash@1.2.0` (patch)  
Source: [#3920](https://github.com/emdash-cms/emdash/pull/3920)

Fixes `emdash types` so the generated `.emdash/types.ts` imports `BylineSummary`, `ContentBylineCredit`, and `TaxonomyTerm` alongside `PortableTextBlock`.
  
  Previously the CLI downloaded TypeScript definitions whose collection interfaces referenced these three names but only imported `PortableTextBlock`, causing `tsc` to report `TS2304` errors for every collection.

### Change 476

Applies to: `emdash@1.2.0` (patch)  
Source: [#3591](https://github.com/emdash-cms/emdash/pull/3591)

Fixes the visual editor stripping superscript and subscript formatting from Portable Text fields on save, and adds superscript and subscript buttons to its formatting menu. A field that contains formatting the visual editor can't represent now shows a message instead of opening for editing, so editing on the page no longer silently removes that formatting.

### Change 477

Applies to: `emdash@1.2.0` (patch)  
Source: [#3736](https://github.com/emdash-cms/emdash/pull/3736)

Fixes the `core:recent-posts` widget so it shows each post's publication date and thumbnail. Dates use the page's locale and the site's configured timezone, falling back to UTC when the timezone setting isn't recognized. The widget doesn't apply the `dateFormat` setting; dates always use the locale's long format, such as "October 1, 2026" in English. Thumbnails render at up to 96 pixels wide instead of at full size.

### Change 478

Applies to: `emdash@1.2.0` (patch)  
Source: [#3731](https://github.com/emdash-cms/emdash/pull/3731)

Fixes `decodeSlug()` so malformed percent-escaped slugs return `undefined` instead of throwing, letting `[slug]` pages fall through to their 404 handling.

### Change 479

Applies to: `emdash@1.2.0` (patch)  
Source: [#3941](https://github.com/emdash-cms/emdash/pull/3941)

Fixes installing and updating registry plugins whose releases were attested with `actions/attest-build-provenance` v3, including releases from the workflow that `emdash-plugin release setup` generates. These installs previously failed with "release provenance could not be verified". Provenance in both GitHub formats is now accepted, and releases built on self-hosted runners are still rejected.

### Change 480

Applies to: `emdash@1.2.0` (patch)  
Source: [#3851](https://github.com/emdash-cms/emdash/pull/3851)

Adds Indonesian translations for the site domain-change flow, general settings screen, marketplace capability labels, and visual-editing toolbar strings.

### Change 481

Applies to: `emdash@1.2.0` (patch)  
Source: [#3746](https://github.com/emdash-cms/emdash/pull/3746)

Fixes in-page visual editing removing the link and alignment from Portable Text images. Saving any edit to a Portable Text field from the page no longer turns linked images into plain images or resets left, right, center, wide, and full alignment.

### Change 482

Applies to: `emdash@1.2.0` (patch)  
Source: [#3795](https://github.com/emdash-cms/emdash/pull/3795)

Fixes the content editor failing to open any entry with a date field when the site timezone setting is not a valid IANA timezone (for example `Lisboa` instead of `Europe/Lisbon`). The editor now falls back to UTC for such a value instead of crashing, and the settings API and MCP settings tool reject an unrecognized timezone with a validation error. A site that already stores one can still save its other settings, and can fix the timezone in Settings > General.

### Change 483

Applies to: `emdash@1.2.0` (patch)  
Source: [#3922](https://github.com/emdash-cms/emdash/pull/3922)

Fixes `entry.id` sometimes missing the locale prefix on multilingual sites. With several locales configured, entries in a locale whose URLs are prefixed get an `entry.id` such as `en/my-post`. With a Cloudflare database (D1, Durable Object SQL or Hyperdrive), in production and in `astro dev`, the prefix could be missing, depending on what else had already run in the same isolate, so the same entry returned `my-post` on some requests and `en/my-post` on others. Collection queries, `getEmDashEntry()` and referenced entries now always include the prefix.
  
  If your templates add the locale to links themselves, for example `/en/posts/${entry.id}`, or pass `entry.id` to `getEmDashEntry()`, use `entry.data.slug` instead, which never includes the locale.

### Change 484

Applies to: `emdash@1.2.0` (patch)  
Source: [#3914](https://github.com/emdash-cms/emdash/pull/3914)

Fixes admin media uploads skipping `media:beforeUpload` and `media:afterUpload` plugin hooks. Plugins can validate, rename, change the file type, or cancel uploads before they are accepted, and receive a notification after a new media item becomes ready. Filename and type changes are validated; the upload size stays tied to the original client bytes.

### Change 485

Applies to: `emdash@1.2.0` (patch)  
Source: [#3755](https://github.com/emdash-cms/emdash/pull/3755)

Fixes `emdash media upload --alt` and `--caption`, which reported a successful upload but saved neither value on the new media item. Direct uploads to `POST /_emdash/api/media` store the `alt` and `caption` form fields.

### Change 486

Applies to: `emdash@1.2.0` (patch)  
Source: [#3758](https://github.com/emdash-cms/emdash/pull/3758)

Fixes the admin's new-entry form ignoring field default values: a boolean field with `defaultValue: true` started switched off, and saving the entry untouched could store no value. New entries in the admin now start with each field's default value.
  
  Manifest field descriptors now include stored field defaults as `defaultValue`, except for relation-bound reference fields.

### Change 487

Applies to: `emdash@1.2.0` (patch)  
Source: [#3573](https://github.com/emdash-cms/emdash/pull/3573)

Speeds up the first anonymous page views on each new server instance, such as a fresh Cloudflare Worker isolate, when migrations run automatically: the database setup check now runs at the same time as runtime startup instead of before it.
  
  When all migrations are already applied, a temporary database error during the startup migration check (for example a lost D1 connection) no longer blocks runtime startup on that instance for 30 seconds; the next request tries again. An error while pending migrations are being applied, or a migration lock left behind by a stopped instance, still pauses retries.

### Change 488

Applies to: `emdash@1.2.0` (patch)  
Source: [#3806](https://github.com/emdash-cms/emdash/pull/3806)

Fixes collection sitemaps silently dropping entries beyond the first 50,000. Each `/sitemap-{collection}.xml` now holds up to 2,000 entries, ordered by entry ID instead of last update, and continues at `/sitemap-{collection}-2.xml`, `-3.xml`, and so on. `/sitemap.xml` lists every page with its own last-modified date, and translations that land on different pages still list each other as hreflang alternates.
  
  #### What should I do?
  
  Nothing, if search engines read `/sitemap.xml` and you have not replaced the sitemap routes. For collections with more than 2,000 listed entries:
  
  - If you submitted a collection sitemap such as `/sitemap-post.xml` directly to a search console, submit `/sitemap.xml` instead so search engines find every page.
  - If you replaced `src/pages/sitemap.xml.ts`, add `/sitemap-{collection}-{n}.xml` for each further page of 2,000 entries.
  - If you replaced `src/pages/sitemap-[collection].xml.ts`, handle the `-{n}` suffix in the `collection` parameter (for example `post-2`) and serve that page of entries.

### Change 489

Applies to: `emdash@1.2.0` (patch)  
Source: [#3546](https://github.com/emdash-cms/emdash/pull/3546)

Adds `group` to plugin admin pages, in native plugin descriptors and in `admin.pages` of `emdash-plugin.jsonc`, to place them in collapsible admin sidebar folders. A page whose group matches the group of a collection shown in the sidebar appears inside that folder, after its collections and taxonomies. Pages that share any other group, from one plugin or several, fold into one folder in the Plugins section. Pages without a group stay where they are.

### Change 490

Applies to: `emdash@1.2.0` (patch)  
Source: [#3602](https://github.com/emdash-cms/emdash/pull/3602)

Fixes trusted (in-process) plugin API routes dropping error `details`: a route that throws `PluginRouteError.badRequest(message, details)`, or whose `input` schema rejects the request, now returns those details in the JSON error body (`error.details`), so a form can show which fields failed. Unexpected errors still return only a generic message.

### Change 491

Applies to: `emdash@1.2.0` (patch)  
Source: [#3741](https://github.com/emdash-cms/emdash/pull/3741)

Fixes native plugin routes returning a generic `INTERNAL_ERROR` under `astro dev` when the handler throws `PluginRouteError`, so the client receives the error's code, status, and message.

### Change 492

Applies to: `emdash@1.2.0` (patch)  
Source: [#3744](https://github.com/emdash-cms/emdash/pull/3744)

Fixes plugins seeing an outdated site address in `ctx.site.url` and `ctx.url()`. They now use the same origin as links in emails: the configured `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL`, then the **Site URL** from **Settings > General**, then the address the site was set up on. Previously plugins only saw the setup address, even when `siteUrl` was configured or the site had moved to a new domain. A changed **Site URL** reaches plugins after the server restarts or, on Cloudflare Workers, as new isolates start.

### Change 493

Applies to: `emdash@1.2.0` (patch)  
Source: [#3931](https://github.com/emdash-cms/emdash/pull/3931)

Fixes `parseApiResponse` from `emdash/plugin-utils` rejecting with an error message that ends in a bare colon when a plugin route responds with an error page instead of an error message. The message is now the fallback message alone, without the HTTP status text, which browsers leave empty over HTTP/2 and HTTP/3.

### Change 494

Applies to: `emdash@1.2.0` (patch)  
Source: [#3574](https://github.com/emdash-cms/emdash/pull/3574)

Speeds up the first request on a fresh Cloudflare Worker isolate for sites on D1 or Durable Object SQLite: runtime startup now loads the stored plugin provider selections (such as the active comment moderator) with its other startup reads, saving one database round trip.

### Change 495

Applies to: `emdash@1.2.0` (patch)  
Source: [#3553](https://github.com/emdash-cms/emdash/pull/3553)

Stops the datetime normalization migration from printing an error-level `[datetime migration] 0 noncanonical values …` line on new sites and on upgrades with nothing to convert. When stored datetimes are rewritten, the migration still prints its report, now as an informational message.

### Change 496

Applies to: `emdash@1.2.0` (patch)  
Source: [#1899](https://github.com/emdash-cms/emdash/pull/1899)

Adds an optional `urlTemplate` prop to the `core:recent-posts` widget (e.g. `"/blog/:slug"` or `"/:slug"` for catch-all routes), using the same `:collection`, `:id`, `:slug`, and `:path` tokens as LiveSearch's `routeMap`, with a localized label in the admin widget form. Without a template the widget links exactly as before.

### Change 497

Applies to: `emdash@1.2.0` (patch)  
Source: [#3287](https://github.com/emdash-cms/emdash/pull/3287)

Fixes missing redirect hit counts and 404 log entries on Cloudflare Workers. The Worker could stop before these writes finished. It now stays alive until they complete, and a failed write is logged with a `[emdash:redirects]` prefix.

### Change 498

Applies to: `emdash@1.2.0` (patch)  
Source: [#3943](https://github.com/emdash-cms/emdash/pull/3943)

Fixes publishing and installing registry plugins attested by a GitHub Actions reusable workflow in the same repository and ref as its calling workflow. These releases previously failed with `PROVENANCE_UNVERIFIABLE` because the caller and signer were treated as the same workflow.

### Change 499

Applies to: `emdash@1.2.0` (patch)  
Source: [#3898](https://github.com/emdash-cms/emdash/pull/3898)

Fixes Astro route rules caching responses that belong to one visitor. With a cache provider such as `cacheCloudflare()`, a page rendered for a signed-in user (for example a comment form showing their name and email) could be stored and served to anonymous visitors, and a catch-all rule such as `/[...slug]` could store EmDash admin API responses or anonymous `401` responses and serve them to other users.
  
  Responses rendered for a signed-in user, and responses sent with `Cache-Control: private` or `no-store`, are no longer stored in the route cache. This includes EmDash API responses such as `/_emdash/api/search`, so route rules no longer cache them. A page requested by a signed-in user is filled into the cache by the next anonymous visitor instead.

### Change 500

Applies to: `emdash@1.2.0` (patch)  
Source: [#3559](https://github.com/emdash-cms/emdash/pull/3559)

Fixes Select All inside code blocks in the admin and inline visual editors so it selects only the code instead of the entire document.

### Change 501

Applies to: `emdash@1.2.0` (patch)  
Source: [#3861](https://github.com/emdash-cms/emdash/pull/3861)

Fixes every-minute cron ticks exceeding the Workers Free CPU limit on cold isolates by running system cleanup once per hour instead of on every tick. The scheduled-publish sweep, cron tasks, and heartbeat still run each minute; bookkeeping cleanups now run only on the top of the hour.

### Change 502

Applies to: `emdash@1.2.0` (patch)  
Source: [#3525](https://github.com/emdash-cms/emdash/pull/3525)

Fixes `emdash seed --no-content` applying the seed's content entries, bylines, and taxonomy terms anyway. The flag now skips them as documented, so combining it with `--on-conflict update` no longer overwrites existing entries.
  
  #### What should I do?
  
  If a script uses the undocumented `--noContent` spelling, switch it to `--no-content` or `--content=false`. `--noContent` was the only spelling that skipped content before this release. It is now ignored without an error, so the command applies the seed's content.

### Change 503

Applies to: `emdash@1.2.0` (patch)  
Source: [#3857](https://github.com/emdash-cms/emdash/pull/3857)

Warns when a seed file's `repeater` field has no `validation.subFields`, or declares its sub-fields under `fields` instead. Such a repeater previously seeded without any warning, and the admin then showed rows labelled "Item 1", "Item 2" with no inputs to edit. `emdash seed` prints the warning naming the field, and `validateSeed()` returns it in `warnings`; the seed still applies as before. The setup wizard does not display seed warnings.

### Change 504

Applies to: `emdash@1.2.0` (patch)  
Source: [#3672](https://github.com/emdash-cms/emdash/pull/3672)

Fixes seed validation accepting reserved collection and field slugs, such as a field named `version`. `emdash seed --validate` and the check that runs before a seed is applied now report the reserved slug, instead of the seed passing validation and then failing while it is applied.

### Change 505

Applies to: `emdash@1.2.0` (patch)  
Source: [#3578](https://github.com/emdash-cms/emdash/pull/3578)

Warns when `emdash seed` (including `--validate`) finds a widget that sets its options under `settings`. Seeding ignores that key; widget options belong in `props`.

### Change 506

Applies to: `emdash@1.2.0` (patch)  
Source: [#3754](https://github.com/emdash-cms/emdash/pull/3754)

Fixes the setup wizard staying on "Loading EmDash..." on sites whose Astro `security.csp` sets `scriptDirective.strictDynamic`. The setup page now gets the same Content-Security-Policy as the rest of the admin.

### Change 507

Applies to: `emdash@1.2.0` (patch)  
Source: [#3749](https://github.com/emdash-cms/emdash/pull/3749)

Fixes new sites created from a template keeping the template's site title and tagline instead of the ones entered in the setup wizard. Sites set up on 0.39.0 or later keep their stored values after upgrading; change them under Settings → General.

### Change 508

Applies to: `emdash@1.2.0` (patch)  
Source: [#3595](https://github.com/emdash-cms/emdash/pull/3595)

Fixes `/sitemap-{collection}.xml` returning 500 `<!-- EmDash not configured -->` for names that are not valid collection slugs, such as the `/sitemap-0.xml` that crawlers request. These now return 404.

### Change 509

Applies to: `emdash@1.2.0` (patch)  
Source: [#3750](https://github.com/emdash-cms/emdash/pull/3750)

Fixes blurry small images, such as avatars and icons, on high-density screens, and stops requesting high-density sizes larger than the original image.
  
  Media-provider images in `Image` from `emdash/ui`, Portable Text images, and galleries now get a `srcset` with the rendered width and, up to 1920 pixels, a high-density candidate: twice the rendered width, or the original width when that is smaller. Before, provider images narrower than 320 pixels had no `srcset` at all, and other provider images could list widths larger than the original. Provider images shown at their original size, as gallery images always are, now also offer that original width, even above 1920 pixels.
  
  `Image` applies the same high-density candidate to media URLs from another origin, such as a public R2 bucket.

### Change 510

Applies to: `emdash@1.2.0` (patch)  
Source: [#3889](https://github.com/emdash-cms/emdash/pull/3889)

Fixes assigning more than about 30 categories or tags to an entry on Cloudflare D1, and removing more than about 100 at once. These failed with `too many SQL variables`, whether from the admin, the content terms API, a plugin, or the WordPress import, which left such imported posts without any terms.

### Change 511

Applies to: `emdash@1.2.0` (patch)  
Source: [#3823](https://github.com/emdash-cms/emdash/pull/3823)

Fixes parameterized redirect patterns so URLs with a trailing slash match the same rule as URLs without one, consistent with exact and catch-all redirects.

### Change 512

Applies to: `emdash@1.2.0` (patch)  
Source: [#3771](https://github.com/emdash-cms/emdash/pull/3771)

Fixes the visual editing toolbar's Publish button switching to English after a save when the toolbar is shown in another language. The button now keeps its translated label, and the toolbar's status badges and image popover can be translated as well.

### Change 513

Applies to: `emdash@1.2.0` (patch)  
Source: [#3756](https://github.com/emdash-cms/emdash/pull/3756)

Fixes Publish in the visual editing toolbar publishing an older version when it is clicked while an inline Portable Text edit is still saving, which left that edit as unpublished changes. Publish now waits until every save on the page has finished.

### Change 514

Applies to: `emdash@1.2.0` (patch)  
Source: [#3894](https://github.com/emdash-cms/emdash/pull/3894)

Fixes the `WebMcpSearch` component's `search_site` tool so agents can tell a failed search from an empty one. An empty query, an HTTP error or a network failure now fails the tool call, where it previously reached the agent as a successful result. Results now arrive as a JSON array of `{ title, url, collection, excerpt }` objects, without a JSON-encoded string nested inside.

### Change 515

Applies to: `emdash@1.2.0` (patch)  
Source: [#3575](https://github.com/emdash-cms/emdash/pull/3575)

Updates `getWidgetAreas()` to return areas in creation order (previously unspecified), and removes a database round trip from logged-out page loads on Cloudflare D1.

### Change 516

Applies to: `emdash@1.2.0` (patch)  
Source: [#3896](https://github.com/emdash-cms/emdash/pull/3896)

Fixes WordPress imports leaving links to the old site's uploads in place outside image blocks. After the media import, these URLs now also point to the imported media: cover backgrounds, file blocks, self-hosted audio and video, links in text and tables (for example to a PDF), buttons, and images and links in raw HTML blocks. Content imported before this fix is not changed.

### Change 517

Applies to: `emdash@1.2.0` (patch)  
Source: [#3895](https://github.com/emdash-cms/emdash/pull/3895)

Fixes scheduled WordPress posts being imported as plain drafts. The WordPress export file (WXR) import and the WordPress plugin import in the admin now schedule them for their original publish date. Posts whose scheduled date has already passed are still imported as drafts. Posts imported before this fix are skipped on a re-import, so schedule them from the editor or delete and import them again.
  
  The WordPress plugin import also reads post dates as UTC now. On Node servers running in a time zone other than UTC, imported created and modified dates were shifted by the server's offset.

### Change 518

Applies to: `emdash@1.1.0` (minor)  
Source: [#3680](https://github.com/emdash-cms/emdash/pull/3680)

Adds a publishing calendar to the admin. It shows published entries on their publication date, and scheduled entries and scheduled updates on their scheduled date, across every visible collection and locale. Contributors and higher roles open it from **Calendar** in the sidebar, the command palette, or the dashboard's **Scheduled** count.
  
  **Month** shows a grid of days and **Agenda** lists entries by day; phones and other narrow screens open the agenda and show the month as a date picker. Both views place entries in the site's time zone, show browser-zone times when the viewer's zone differs, mark schedules that missed their time as **Overdue**, filter by collection, locale, and state, and keep the view, month, filters, and open entry in the URL. When a month's grid holds more than 1,000 entries, the calendar shows the first 1,000 and marks the days it didn't load.
  
  Selecting an entry opens a side panel with its details, a link to the editor, and a preview or live link. Users who can publish the entry can also reschedule it, remove its schedule, or publish an overdue entry immediately. Ctrl-click or Cmd-click opens the entry in the editor instead.

### Change 519

Applies to: `emdash@1.1.0` (minor)  
Source: [#3566](https://github.com/emdash-cms/emdash/pull/3566)

Adds `locale` and `translationOf` to the `content:beforeSave` and `content:afterSave` hook events, for trusted and sandboxed plugins, so a hook can tell a new entry from a new translation of an existing one.
  
  `locale` is the locale the entry is saved in: the resolved requested locale (or the default locale) on a create, and the stored entry's locale on an update. `translationOf` is the ID of the source entry when a create comes from the translation flow, and is absent otherwise. Both fields are optional; existing hooks are unaffected.

### Change 520

Applies to: `emdash@1.1.0` (minor)  
Source: [#3687](https://github.com/emdash-cms/emdash/pull/3687)

Adds CSS and JavaScript to HTML blocks, and changes how new HTML blocks render on the site.
  
  Previously, every HTML block rendered inline, and the site sanitized its HTML, removing scripts and styles. HTML blocks created in the admin editor, or with `/html` in visual editing, now render in a sandboxed iframe that runs their HTML, CSS and JavaScript. Anyone who can edit content (Contributor and up, and sandboxed plugins with `content:write`) can add JavaScript that runs for visitors once the entry is published. The iframe can't read the site's cookies, storage or pages, and the site's styles don't apply inside it. Relative links in it resolve from the site's root. After a visitor clicks inside the iframe, it can open other pages in the visitor's tab or a new one. There is no site-wide setting for this; to render a block the previous way, choose **Inline** in its menu.
  
  Existing HTML blocks, and blocks created through imports, REST or MCP, keep rendering inline unless they set `isolated: true`.
  
  In the editor, an HTML block has HTML, CSS and JS tabs with a code editor, and a Preview tab that shows the block as the site renders it. A saved block that runs JavaScript waits for **Run preview**. The admin editor no longer nests HTML blocks in quotes, lists or table cells, where saving dropped them. HTML blocks pasted from another website or browser tab render inline.
  
  #### New fields
  
  `htmlBlock` gains optional `css` and `js` strings and an `isolated` flag. They're written only when set, so existing content is unchanged when it's opened and saved.
  
  #### What should I do?
  
  - If your site replaces the `htmlBlock` renderer, pass blocks with `isolated: true` to `HtmlBlock` from `emdash/ui`, or render them in an iframe whose `sandbox` omits `allow-same-origin`. Otherwise isolated blocks render without their CSS and JavaScript.
  - If you render Portable Text outside EmDash's components, handle `isolated` blocks the same way.
  - With Astro's content security policy turned on, the browser blocks the styles and scripts inside isolated blocks, so they render without their CSS, JavaScript or automatic height.

### Change 521

Applies to: `emdash@1.1.0` (minor)  
Source: [#3688](https://github.com/emdash-cms/emdash/pull/3688)

Adds an iframe block for embedding pages from other sites. In the editor, type `/iframe` and paste an embed code or a link into the Code tab; YouTube and Vimeo links become their players, and the Preview tab shows the embedded page. When an entry opens, a saved block waits for **Load preview**. Iframe blocks pasted from another website or browser tab arrive empty. On the site, `Iframe` from `emdash/ui` renders the `iframe` block as a responsive, lazy-loading iframe.
  
  The iframe is sandboxed and sends a `strict-origin-when-cross-origin` referrer. Only https sources render, pages on the site's own host lose same-origin access, and only the permissions video and map players need (such as autoplay, fullscreen and picture-in-picture) reach the embedded page.
  
  The admin's content security policy now allows https frames (`frame-src 'self' https:`), so previews can load embedded pages, including frames inside HTML block previews.
  
  #### What should I do?
  
  - If a plugin already defines an `iframe` block, the editor keeps using the plugin's block and doesn't offer the built-in one. On the site, the plugin's renderer still wins; a plugin without one gets `Iframe` for blocks that have only the built-in fields. In TypeScript, narrowing `PortableTextBlock` on `_type === "iframe"` now gives `PortableTextIframeBlock | PortableTextUnknownBlock`, so reading the plugin's own fields needs a check such as `"theme" in block`.
  - With Astro's content security policy turned on, allow the embedded hosts in `frame-src`. Iframe blocks also lose their custom size under that policy.

### Change 522

Applies to: `emdash@1.1.0` (minor)  
Source: [#3254](https://github.com/emdash-cms/emdash/pull/3254)

Adds a `microsoft()` login provider, so editors can sign in to the admin with a Microsoft Entra ID work or school account next to passkeys and the other providers.
  
  ```js
  import { microsoft } from "emdash/auth/providers/microsoft";
  
  emdash({ authProviders: [microsoft()] });
  ```
  
  The provider reads `EMDASH_OAUTH_MICROSOFT_CLIENT_ID`, `EMDASH_OAUTH_MICROSOFT_CLIENT_SECRET`, and `EMDASH_OAUTH_MICROSOFT_TENANT_ID` (or the unprefixed names) and stays unconfigured until all three are set. The tenant is a directory (tenant) ID, or `common`, `organizations`, or `consumers`. With a directory ID, an account that signs in through that directory counts as verified when its address is in the domain of its sign-in name, or when the optional `xms_edov` claim confirms the address's domain, so it can link to an existing user, accept an invite, sign up through an allowed domain, and create the first admin account. Accounts that sign in through another directory or identity provider, such as guests, and sign-ins through `common`, `organizations`, or `consumers` do not count as verified. `microsoft({ emailVerified })` overrides this either way.

### Change 523

Applies to: `emdash@1.1.0` (minor)  
Source: [#3632](https://github.com/emdash-cms/emdash/pull/3632)

Adds a `WebMcpSearch` component (`emdash/ui/webmcp-search`) that lets AI agents in a visitor's browser search your published content. In browsers that support WebMCP, it registers a read-only `search_site` tool backed by the public search API and returns titles, absolute URLs, and plain-text excerpts. It accepts the same `collections`, `locale`, `limit`, and `routeMap` props as `LiveSearch` and does nothing in other browsers.

### Change 524

Applies to: `emdash@1.1.0` (patch)  
Source: [#3526](https://github.com/emdash-cms/emdash/pull/3526)

Fixes byline translations dropping the source byline's linked user, which left the user's entries in the translation's locale without an author credit. Translations created with the admin's Translate action now keep the source's user, so those entries show the translated byline.
  
  When `translationOf` is set and the call omits `userId`, the `byline_create` MCP tool now links the source's user instead of creating an unlinked translation. Pass `userId: null` to keep the previous behavior.
  
  A user can have only one byline per locale. Creating a byline with a `userId` that already has a different byline in the target locale fails with `CONFLICT` naming that byline, instead of a server error. Translating a byline whose user already has a different byline in the target locale also fails with `CONFLICT`, where it previously created an unlinked translation.
  
  #### What should I do?
  
  Translations created before this release stay unlinked, and the admin's byline list marks them as unlinked. To restore author credits in a locale, open the translation in the admin and link the user.
  
  If Translate reports that the user is already linked to another byline in that locale, unlink that byline in the admin first, or create the translation with `byline_create` and `userId: null`.

### Change 525

Applies to: `emdash@1.1.0` (patch)  
Source: [#3711](https://github.com/emdash-cms/emdash/pull/3711)

Fixes the setup wizard failing with `SITE_URL_REQUIRED` on Cloudflare Workers since 0.40.1 when `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL` is not set, which blocked new sites created with the Deploy to Cloudflare button. On Cloudflare's network, setup now records `https://` and the hostname it runs on as the origin for authentication emails, and passkeys created during setup only work on that hostname.
  
  - To use a custom domain, run setup on that domain or set `EMDASH_SITE_URL` first.
  - Node.js deployments still need a configured origin before production setup.
  - A Workers build served outside Cloudflare (`wrangler dev`, `astro preview`, or self-hosted workerd) on a reachable address should set `siteUrl` or `EMDASH_SITE_URL` before setup.

### Change 526

Applies to: `emdash@1.1.0` (patch)  
Source: [#3580](https://github.com/emdash-cms/emdash/pull/3580)

Adds `image/jxl` (JPEG XL) to the default media upload allowlist, so `.jxl` files can be uploaded without a field-specific MIME list. Upload routes now fall back to the filename extension when the browser reports an empty or generic MIME type, which is the common case for JPEG XL outside Safari.

### Change 527

Applies to: `emdash@1.1.0` (patch)  
Source: [#3652](https://github.com/emdash-cms/emdash/pull/3652)

Speeds up the image endpoint EmDash installs (`/_image` by default): its requests no longer wait for the database setup check and runtime startup that delayed the first images on a fresh server instance, such as a new Cloudflare Worker isolate. Signed-in requests still get `locals.user`, but on D1 with `session` enabled their responses no longer set the D1 bookmark cookie, so an edge-cache route rule for `/_image` now also caches admin media thumbnails.
  
  On these requests `locals.emdash` holds only `storage`, plus `db` for a signed-in user; the page and admin helpers it carried before are not set. Playground requests are unchanged. While `check` or `manual` migration mode answers other requests with the 503 "Database migrations are required" response, image endpoint requests are still served.

### Change 528

Applies to: `emdash@1.1.0` (patch)  
Source: [#3662](https://github.com/emdash-cms/emdash/pull/3662)

Fixes the MCP `content_list` tool suggesting `created_at` and `updated_at` for `orderBy`, which it rejects with a validation error. The tool description now lists only fields it accepts: `createdAt`, `updatedAt`, `publishedAt`, `scheduledAt`, `slug`, `status`, `locale`, and field slugs that are indexed or set as the collection's `titleField` or `dateField`.

### Change 529

Applies to: `emdash@1.1.0` (patch)  
Source: [#3579](https://github.com/emdash-cms/emdash/pull/3579)

Reduces database queries when rendering navigation menus with `getMenu()` and `getMenuWithCacheHint()`: a menu and its items now load in a single query, including when the menu falls back to another locale, saving at least one query per menu that isn't already served from the object cache. With an object cache configured, logged-out HTML page loads on Cloudflare D1 and Durable Object databases also skip one more query per request, and menus created or removed by seeding, WordPress import, or site transfer show up without waiting for the cache to expire.

### Change 530

Applies to: `emdash@1.1.0` (patch)  
Source: [#3662](https://github.com/emdash-cms/emdash/pull/3662)

Fixes content lists skipping entries when paging with `nextCursor` while sorted by a field that can be empty, such as the publish date, scheduled date, title, slug, or a collection's `dateField` or `titleField`. This affected the admin content list for collections with more than 100 entries, including its default sort when the collection sets a `dateField`. It also affected `GET /_emdash/api/content/{collection}`, the MCP `content_list` tool, and plugin `ctx.content.list` calls that set `orderBy`.
  
  The order of entries is unchanged, and cursors issued before the upgrade are still accepted.

### Change 531

Applies to: `emdash@1.1.0` (patch)  
Source: [#3662](https://github.com/emdash-cms/emdash/pull/3662)

Fixes `getEmDashCollection` skipping entries when paging with `nextCursor` while sorted by a field that can be empty, such as `published_at`, `title`, `slug`, or a custom date field, including lists filtered by taxonomy terms. Paging by a boolean field or by a system column such as `version` also returns every entry now. The order of entries is unchanged, and cursors issued before the upgrade are still accepted.

### Change 532

Applies to: `emdash@1.1.0` (patch)  
Source: [#3651](https://github.com/emdash-cms/emdash/pull/3651)

Fixes sites using `d1()` or `durableObjects()` with `session` enabled, or `hyperdrive()`, reading the preview secret and IP salt from the database on every editor page view, preview link, and comment request. `durableObjects()` without `session` did the same on write requests, such as comment submissions and reactions. Both values are now read once per isolate, as with other database adapters, so rotating one by deleting its `options` row takes effect after a redeploy.

### Change 533

Applies to: `emdash@1.1.0` (patch)  
Source: [#3694](https://github.com/emdash-cms/emdash/pull/3694)

Speeds up redirect matching on sites with many redirects. Public requests now load the enabled redirect rules in a single query and afterwards check one small row to see whether they changed, instead of reading the whole redirects table every 30 seconds in every Worker isolate. Redirect changes made in the admin, through the API, by automatic slug-change redirects, by seeding or by import take effect as before. A site that has just upgraded, or whose published redirect data is missing or damaged, keeps serving redirects from the redirects table while it rebuilds that data in the background.

### Change 534

Applies to: `emdash@1.1.0` (patch)  
Source: [#3692](https://github.com/emdash-cms/emdash/pull/3692)

Fixes enabling a disabled redirect that closes a redirect loop. Enabling it from the admin, the API, or a plugin now fails with a loop validation error, as creating or editing the same redirect already did, and the database rejects it for writers that bypass the API. Previously such an enable succeeded and the loop was only flagged with an admin warning, so automation that toggled a loop-closing redirect on will now receive a validation error instead. Loops that already exist on a site are unchanged and can still be disabled.

### Change 535

Applies to: `emdash@1.1.0` (patch)  
Source: [#3693](https://github.com/emdash-cms/emdash/pull/3693)

Fixes redirect pattern precedence when several enabled pattern rules match the same path. The earliest-created rule now always wins. Previously the winner depended on database row order, which could change after a rule was edited or hit, particularly on PostgreSQL.

### Change 536

Applies to: `emdash@1.1.0` (patch)  
Source: [#3665](https://github.com/emdash-cms/emdash/pull/3665)

Fixes the settings page of a plugin installed from the registry or marketplace showing the plugin's internal ID, such as `r_dsniqezhchh4zone`, as its title instead of its name. The admin endpoint `GET /_emdash/api/admin/plugins/:id` returns these plugins with the same details as the plugin list instead of a 404.

### Change 537

Applies to: `emdash@1.1.0` (patch)  
Source: [#3625](https://github.com/emdash-cms/emdash/pull/3625)

Fixes partial `seo` and `social` settings updates through the MCP `settings_update` tool, `POST /_emdash/api/settings`, `setSiteSettings()`, and seeds applied with `onConflict: "update"` replacing the whole stored object. Sending one field, for example `{ seo: { googleVerification: "…" } }`, used to remove the custom `robots.txt`, title separator, other verification code, and default social image that were not in the request. Fields you leave out now keep their stored values. To clear a text field inside `seo` or `social`, send it as an empty string, for example `{ social: { twitter: "" } }`.

### Change 538

Applies to: `emdash@1.1.0` (patch)  
Source: [#3617](https://github.com/emdash-cms/emdash/pull/3617)

Fixes publishing staged content after one of its fields is deleted. Existing drafts now publish against the current collection schema while their historical revision data remains available.

### Change 539

Applies to: `emdash@1.1.0` (patch)  
Source: [#3528](https://github.com/emdash-cms/emdash/pull/3528)

Fixes returning visitors seeing a stale page after a content publish until the next deploy. A cached page whose `Astro.cache.set()` hints carry no last-modified time no longer sends the build time as `Last-Modified`, so browsers download the page again instead of receiving a 304. The fix applies to pages that pass no hint and to pages that pass only tag hints, such as those from `getSiteSettingsWithCacheHint()` and `getMenuWithCacheHint()` or from a query that returned no entries. Pages whose hints carry a last-modified time, such as those from `getEmDashEntry()`, still revalidate against both the content and the build.

### Change 540

Applies to: `emdash@1.1.0` (patch)  
Source: [#3402](https://github.com/emdash-cms/emdash/pull/3402)

Fixes taxonomy-filtered `getEmDashCollection()` listings sorted by `published_at` or `created_at` (the default) on D1 and SQLite reading up to the whole collection when the term has fewer than 200 entries or the listing filters by several terms. These listings now read only the term's entries. A single term with 200 or more entries is still read in date order and stops once the page is full.

### Change 541

Applies to: `emdash@1.1.0` (patch)  
Source: [#3608](https://github.com/emdash-cms/emdash/pull/3608)

Fixes image, feed and JSON responses for signed-in editors, such as admin media library thumbnails, waiting on the visual editing toolbar. Only HTML pages show the toolbar, so EmDash no longer renders it for other responses.

### Change 542

Applies to: `emdash@1.1.0` (patch)  
Source: [#3650](https://github.com/emdash-cms/emdash/pull/3650)

Fixes pages that answer a missing entry with `Astro.rewrite("/404")`: the visual editing toolbar (and the client toolbar script) now appears once instead of twice, and the 404 response is kept out of the route cache, so the URL starts working as soon as the entry is published.

### Change 543

Applies to: `emdash@1.1.0` (patch)  
Source: [#3622](https://github.com/emdash-cms/emdash/pull/3622)

Fixes comment Turnstile verification ignoring `EMDASH_TURNSTILE_SECRET_KEY` and `TURNSTILE_SECRET_KEY` when they are set at runtime, for example with `wrangler secret put` or container environment variables. Comment submissions were accepted without a Turnstile check unless the key was also present when the site was built, and a key present at build time was written into the server bundle.
  
  On Node, the key must now be in the server's process environment at runtime. If you only set it in a `.env` file, load it when starting the server (for example `node --env-file=.env ./dist/server/entry.mjs`) or set it in your host's environment; otherwise comments are accepted without a Turnstile check. If your server build output was shared or stored, rotate a key that was present at build time.

### Change 544

Applies to: `emdash@1.0.1` (patch)  
Source: [#3531](https://github.com/emdash-cms/emdash/pull/3531)

Fixes recreating a deleted collection failing with `Collection "…" already exists` (`COLLECTION_EXISTS`) on sites with media usage tracking turned on, which new sites turn on automatically. Creating a collection through the admin, the API, MCP or a seed now finishes the deleted collection's media usage cleanup first, so sites already stuck in this state can recreate the collection after upgrading.
  
  Each create attempt does a bounded amount of that cleanup. If it can't finish, for example because the deleted collection referenced media from many entries, the error says the collection is being deleted, and the next attempt continues where the last one stopped. If the cleanup has failed, the error says so and includes the deleted collection's ID in `details.deletedCollectionId`. Both errors keep the `COLLECTION_EXISTS` code. Send that ID as `{ "collectionId": "…" }` to `POST /_emdash/api/admin/media-usage/collection-deletions/retry`, which requires the `schema:manage` permission and, for API tokens, the `admin` scope, then create the collection again.

### Change 545

Applies to: `emdash@1.0.1` (patch)  
Source: [#3537](https://github.com/emdash-cms/emdash/pull/3537)

Fixes the WordPress media URL rewrite matching a URL map key that carries a query string by its base URL. A key such as an attachment's `?attachment_id=7` shortlink also matched the home page, so the rewrite pointed links to the home page at that file. Such a key now matches that URL only, and inside a text field only where the URL ends with it.

### Change 546

Applies to: `emdash@1.0.1` (patch)  
Source: [#3519](https://github.com/emdash-cms/emdash/pull/3519)

Removes the deprecated `Comments` and `CommentForm` exports from `emdash/ui`. Sites that still import either component from `emdash/ui` fail to build after upgrading.
  
  Import them from `emdash/ui/comments` instead:
  
  ```diff
  - import { Comments, CommentForm } from "emdash/ui";
  + import { Comments, CommentForm } from "emdash/ui/comments";
  ```
  
  The components themselves are unchanged. Importing them from `emdash/ui/comments` also keeps comment styles off pages that don't render comments.

### Change 547

Applies to: `emdash@1.0.1` (patch)  
Source: [#3519](https://github.com/emdash-cms/emdash/pull/3519)

Removes the deprecated `emdash dev` and `emdash auth secret` CLI commands. Scripts that still call either command now exit with `Unknown command`.
  
  - Replace `emdash dev` with the site's own dev script, such as `pnpm dev`, or run `astro dev` directly. The site then uses its configured database adapter instead of a local `./data.db`, which `emdash dev` created and migrated even on D1 sites. The `url` key under `emdash` in `package.json` was only read by `emdash dev --types` and can be deleted. To generate types from a remote instance, run `emdash types --url <site-url>`, or set `EMDASH_URL`.
  - Remove `emdash auth secret` from scripts. New installations don't need `EMDASH_AUTH_SECRET`. Existing installations should keep the value they already have, since EmDash still reads it to keep commenter-IP hashes stable. To encrypt plugin secrets at rest, generate `EMDASH_ENCRYPTION_KEY` with `emdash secrets generate`.

### Change 548

Applies to: `emdash@1.0.1` (patch)  
Source: [#3519](https://github.com/emdash-cms/emdash/pull/3519)

Removes the deprecated `experimental.registry` integration option. Sites that still set it now fail at startup with an error pointing to the top-level `registry` option, including sites that already set `registry` alongside it. The value is not silently ignored, because that would drop the configured aggregator and release-age policy.
  
  Move the value unchanged. The top-level option accepts the same URL string or configuration object:
  
  ```diff
   emdash({
  -	experimental: {
  -		registry: {
  -			aggregatorUrl: "https://registry.example.com",
  -			policy: { minimumReleaseAge: "48h" },
  -		},
  -	},
  +	registry: {
  +		aggregatorUrl: "https://registry.example.com",
  +		policy: { minimumReleaseAge: "48h" },
  +	},
   });
  ```
  
  The `experimental` option is also removed from the `EmDashConfig` type, because it has no remaining settings. An empty `experimental: {}` block is still ignored at runtime, but TypeScript configs should delete it. Registry configuration errors in the admin now always name the top-level `registry.*` setting.

### Change 549

Applies to: `emdash@1.0.1` (patch)  
Source: [#3322](https://github.com/emdash-cms/emdash/pull/3322)

Fixes `routeCtx.ui` being undefined for the declared Block Kit pages and dashboard widgets of plugins registered in `plugins: []`. They now receive the administrator's locale, text direction, and surface, as sandboxed plugins do, so a plugin can localize its Block Kit text in both install modes.

### Change 550

Applies to: `emdash@0.42.0` (minor)  
Source: [#3335](https://github.com/emdash-cms/emdash/pull/3335)

Adds multi-release fixtures to `emdash/testing/registry`, allowing browser and integration tests to exercise registry updates between authoritative package versions. Existing single-release fixtures continue to work unchanged.

### Change 551

Applies to: `emdash@0.42.0` (minor)  
Source: [#3440](https://github.com/emdash-cms/emdash/pull/3440)

Adds two settings to the Navigation section of the content type editor:

  - **Icon**: the Phosphor icon name shown for the collection in the admin sidebar and in command palette navigation, such as `calendar-blank`. A sidebar folder shows the icon of the first collection in it that declares one. A name that does not resolve falls back to the collection's default icon.
  - **Hide from navigation**: removes the collection's sidebar entry, its command palette link, and its dashboard quick action. The collection stays reachable by URL, the API, and plugins. Collections that were already hidden now also drop out of the command palette.

  #### API and seed files

  The manifest now publishes each collection's `icon`. Collection icon names are now trimmed and limited to 64 characters in the schema API and the MCP collection tools, and limited to 64 characters in seed files, so longer values are rejected. Sending an empty `icon` clears the stored icon.

### Change 552

Applies to: `emdash@0.42.0` (minor)  
Source: [#3440](https://github.com/emdash-cms/emdash/pull/3440)

Adds an `admin.quickCreate` collection setting that removes the collection's "new entry" quick action from the admin dashboard. Set it to `false` in a seed file or through the schema API, or turn off "Quick action on the dashboard" in the content type editor's Navigation section. Collections without the setting keep their quick action. A schema API update replaces the whole `admin` object, so include any existing `admin.listColumns` in the same request.

### Change 553

Applies to: `emdash@0.42.0` (minor)  
Source: [#1939](https://github.com/emdash-cms/emdash/pull/1939)

Adds a core update notice to the admin dashboard. When a newer EmDash version is available, admins see a dismissible banner with a link to the release notes. The banner names the newest release that has been public on npm for at least 24 hours.

  The check is on by default: the server sends a GET request to `https://registry.npmjs.org/emdash` at most once a day, in the background, with no site data. To wait longer before a release is announced, for example to match pnpm's `minimumReleaseAge`, or to turn the check off:

  ```js
  emdash({ updateCheck: { minimumReleaseAge: "7d" } }); // a duration string or seconds
  emdash({ updateCheck: false });
  ```

  The banner reads `GET /_emdash/api/admin/core-update`, which requires the new `updates:read` permission (admins only).

### Change 554

Applies to: `emdash@0.42.0` (minor)  
Source: [#3059](https://github.com/emdash-cms/emdash/pull/3059)

Updates the MCP content tools and revision restore to honor an entry's edit lock, so an AI tool connected over MCP no longer overwrites an entry that someone else has open in the admin.

  `content_update`, `content_delete`, `content_publish`, `content_unpublish`, `content_schedule`, `content_unschedule`, `content_discard_draft` and `revision_restore` fail with `ENTRY_LOCKED` while another user holds the entry's lock, where the call used to succeed. The error message names the holder, and `_meta.details` carries their `userId`, `userName`, `acquiredAt` and `expiresAt`. Reading the item again does not clear the refusal. Each of these tools takes an optional `overrideLock: true` to write anyway.

  `POST /_emdash/api/revisions/{revisionId}/restore` now returns `409 ENTRY_LOCKED` in the same case. Pass `"overrideLock": true` in the request body to restore anyway.

  To keep the previous behavior for a whole collection, switch edit locking off for it under **Content Types** → your collection → **Edit locking**.

### Change 555

Applies to: `emdash@0.42.0` (minor)  
Source: [#3394](https://github.com/emdash-cms/emdash/pull/3394)

Adds the `byline:afterSave` and `byline:afterDelete` plugin hooks, so plugins can keep external copies of author data, such as a search index, current when byline profiles change.

  Both hooks require the `bylines:read` capability and receive the same public byline profile that `ctx.bylines.get()` returns. `byline:afterSave` runs after a byline or one of its translations is created or updated, with `isNew` set on creation. `byline:afterDelete` receives the byline as it was before deletion. They run after changes made through the admin API or MCP tools, not seeds or imports, and hook errors are logged without undoing the change.

  Credit changes on an entry are still reported through `content:afterSave`. Relinking a byline to another user can change the credits inferred for that user's entries without a per-entry event.

### Change 556

Applies to: `emdash@0.42.0` (minor)  
Source: [#3394](https://github.com/emdash-cms/emdash/pull/3394)

Adds the `bylines:read` plugin capability, which lets plugins read public byline profiles and the bylines credited on content entries through `ctx.bylines`.

  `ctx.bylines` provides `get()` and cursor-paginated `list()` for profiles, plus `getEntriesBylines()` for credits. `getEntriesBylines()` resolves up to 100 entries of one collection in a single call, so a search indexer or feed plugin can attach author names to a page of `ctx.content.list()` results:

  ```ts
  const page = await ctx.content.list("posts", { limit: 100 });
  const credits = await ctx.bylines.getEntriesBylines(
  	"posts",
  	page.items.map((entry) => entry.id),
  );
  ```

  Credits match what the site renders: the credits assigned in the editor, or the author's linked byline, marked `source: "inferred"`, when an entry has none. They resolve at the entry's own locale. Profiles omit the linked user account, guest flag, and byline custom field values.

  The capability is independent of `content:read` and `users:read`. It is available to native plugins and to sandboxed plugins on Cloudflare Worker Loader and Node.js workerd. Installation and update consent list it as a new permission.

### Change 557

Applies to: `emdash@0.42.0` (minor)  
Source: [#3501](https://github.com/emdash-cms/emdash/pull/3501)

Removes the legacy `emdash plugin` command group, including its marketplace login, logout, scaffold, validation, bundle, and publish commands.

  Use the dedicated `@emdash-cms/plugin-cli` package for sandboxed plugin authoring and registry publishing:

  ```sh
  pnpm add -D @emdash-cms/plugin-cli
  pnpm exec emdash-plugin --help
  ```

  Native plugins are npm packages and continue to use their package build scripts.

### Change 558

Applies to: `emdash@0.42.0` (minor)  
Source: [#3495](https://github.com/emdash-cms/emdash/pull/3495)

Adds `admin.footerLabel` for customizing or hiding the label beside the version in the admin sidebar. The label defaults to `"EmDash"` instead of reusing the configured site name. Set it to a string to use another label, or set it to `false` to show the version alone.

### Change 559

Applies to: `emdash@0.42.0` (patch)  
Source: [#3493](https://github.com/emdash-cms/emdash/pull/3493)

Fixes bulk term assignment only working with the built-in `tag` taxonomy. Editors can now add a term from any taxonomy, such as a category or a custom taxonomy, to up to 50 posts from a collection's bulk-actions bar or from that taxonomy's page. When several taxonomies apply to a collection, the dialog asks which one to use. The `POST /_emdash/api/taxonomies/bulk-tag` endpoint now accepts a term from any taxonomy, and matches only entries in the collections that use that taxonomy.

### Change 560

Applies to: `emdash@0.42.0` (patch)  
Source: [`43565ef`](https://github.com/emdash-cms/emdash/commit/43565efe85b19b6bb5ed2e3dead627a34341698d)

List endpoints now treat a zero or negative `limit` as 1, matching the documented range of 1 to 100. Previously some lists, including public comment lists, could return more items than the maximum page size.

### Change 561

Applies to: `emdash@0.42.0` (patch)  
Source: [#3517](https://github.com/emdash-cms/emdash/pull/3517)

Fixes `emdash-env.d.ts` not updating when the schema changes during `astro dev` with the Cloudflare adapter. Adding or editing collections and fields now regenerates types on Cloudflare too, not only on Node.

### Change 562

Applies to: `emdash@0.42.0` (patch)  
Source: [#2390](https://github.com/emdash-cms/emdash/pull/2390)

Fixes the admin UI remaining on "Loading EmDash..." when running EmDash from source in development on Windows. No configuration change is required.

### Change 563

Applies to: `emdash@0.42.0` (patch)  
Source: [#2898](https://github.com/emdash-cms/emdash/pull/2898)

Fixes rich text image settings so caption, alt text, tooltip, size, and alignment edits persist when authors click back into the post. Captions and tooltip titles also round-trip independently, so clearing a caption no longer restores it from the tooltip text.

### Change 564

Applies to: `emdash@0.42.0` (patch)  
Source: [#3487](https://github.com/emdash-cms/emdash/pull/3487)

Fixes draft publication of a reference field from undoing link changes published from the opposite end of the relation in the meantime.

  Draft reference changes now merge with concurrent changes from either end of the relation. Additions and removals made in the draft take effect, while links changed only from the opposite end remain unchanged. Restoring a revision continues to replace the live selection exactly.

### Change 565

Applies to: `emdash@0.42.0` (patch)  
Source: [#3439](https://github.com/emdash-cms/emdash/pull/3439)

Fixes WordPress WXR imports failing partway through large exports. The admin now imports taxonomy terms, content, and reusable blocks in bounded requests while preserving translation links and the complete import summary.

  Direct API clients can continue using a single request for small exports. Larger exports return `WXR_IMPORT_TOO_LARGE` and must use the chunked `taxonomy`, `content`, and `finalize` phases.

### Change 566

Applies to: `emdash@0.42.0` (patch)  
Source: [#3439](https://github.com/emdash-cms/emdash/pull/3439)

Fixes `POST /_emdash/api/import/wordpress/prepare` so it also accepts the post-type shape returned by `/import/wordpress/analyze` (`suggestedCollection` and `requiredFields`), in addition to the existing `collection`/`fields` shape.

### Change 567

Applies to: `emdash@0.42.0` (patch)  
Source: [#3488](https://github.com/emdash-cms/emdash/pull/3488)

Fixes Astro route-cache fills rebuilding purged pages from stale object-cache data on Cloudflare KV. Anonymous cache fills now read from the database, while edge-cache hits continue to avoid the Worker. Content cache reads also stop fetching the retired legacy epoch, reducing KV reads while current publishers keep invalidating older rolling-deploy readers.

### Change 568

Applies to: `emdash@0.42.0` (patch)  
Source: [#3468](https://github.com/emdash-cms/emdash/pull/3468)

Fixes missing MCP tools for plugins built with `emdash-plugin build` and registered in `plugins: []`. Administrators can now review and enable those tools with the plugin's **Agent access** switch, and enabled tools appear in `tools/list`, as they already did for sandboxed and registry installs.

### Change 569

Applies to: `emdash@0.42.0` (patch)  
Source: [#3310](https://github.com/emdash-cms/emdash/pull/3310)

Fixes `ctx.kv.list("settings:")` scanning the options table twice. The general prefix scan read every settings row and discarded it before `SettingsAccess.list()` read the same rows again, so a plugin that lists its settings in a `page:metadata` hook cost every page render an extra query.

### Change 570

Applies to: `emdash@0.42.0` (patch)  
Source: [#3421](https://github.com/emdash-cms/emdash/pull/3421)

Fixes the admin marketplace plugin icon and theme thumbnail proxies following redirects off the marketplace origin, which could make the server fetch an internal or loopback URL and return the response to any user with plugin read access (Editor and above). Sites with `marketplace` configured are affected. Redirects that stay on the marketplace origin still work; others now return `502` with `PROXY_REDIRECT_UNTRUSTED`, and chains longer than five hops return `502` with `PROXY_TOO_MANY_REDIRECTS`.

### Change 571

Applies to: `emdash@0.42.0` (patch)  
Source: [#3473](https://github.com/emdash-cms/emdash/pull/3473)

Adds an optional `caption` to the MCP `media_upload` tool, stored on the media record next to `alt`. The tool previously had no caption, and its schema dropped an unknown `caption` argument without an error, so a caption sent with an upload (often the picture's credit) was lost and the record stored none.

### Change 572

Applies to: `emdash@0.42.0` (patch)  
Source: [#3463](https://github.com/emdash-cms/emdash/pull/3463)

Fixes `emdash migrate --from-config` failing with "Stripping types is currently unsupported for files under node_modules" when the Astro config imports a plugin that publishes TypeScript source, such as `@emdash-cms/plugin-forms`.

### Change 573

Applies to: `emdash@0.42.0` (patch)  
Source: [#3422](https://github.com/emdash-cms/emdash/pull/3422)

Fixes anonymous OAuth dynamic client registration (`POST /_emdash/api/oauth/register`) letting unauthenticated visitors create unlimited OAuth client records. Registration is now limited to 10 per minute per client IP. Requests over the limit get a `429` with `Retry-After: 60` and a `temporarily_unavailable` error body. Like the other auth rate limits, it applies only when EmDash can determine the client IP: on Cloudflare, or when `trustedProxyHeaders` (or `EMDASH_TRUSTED_PROXY_HEADERS`) is configured.

### Change 574

Applies to: `emdash@0.42.0` (patch)  
Source: [#3409](https://github.com/emdash-cms/emdash/pull/3409)

Fixes taxonomy-filtered listings sorted by `updated_at` or a custom field reading the whole collection on D1. `published_at` and `created_at` sorts still use the indexed path that stops at `LIMIT`; `updated_at` and field sorts now seek from the term's assignments again.

### Change 575

Applies to: `emdash@0.42.0` (patch)  
Source: [#3502](https://github.com/emdash-cms/emdash/pull/3502)

Fixes type errors when registering native plugins whose options are declared as an interface, such as `formsPlugin()`, `embedsPlugin()`, and plugins scaffolded by `emdash plugin init --native`. A type-checked `astro.config.mjs` (for example, one checked by `astro check`) no longer reports TS2322 for these `plugins` entries. Plugin options must still be an object.

### Change 576

Applies to: `emdash@0.42.0` (patch)  
Source: [#3484](https://github.com/emdash-cms/emdash/pull/3484)

Fix plugin one-shot schedules that use a space-separated date and time or a UTC offset. New and existing one-shot due times are stored as canonical UTC timestamps, so the scheduler wakes and runs them at the intended instant. Invalid saved task data or a recurring schedule with no future run is now disabled after it is claimed instead of blocking the rest of the batch and being retried indefinitely.

### Change 577

Applies to: `emdash@0.42.0` (patch)  
Source: [#3325](https://github.com/emdash-cms/emdash/pull/3325)

Fixes an open redirect in the admin login page and the logout, magic-link sign-in, and dev-bypass routes: a `?redirect=` value containing a tab, carriage return, or line feed (for example `/%09/evil.example`) could send the browser to another site. Redirect values that contain control characters are now ignored.

### Change 578

Applies to: `emdash@0.42.0` (patch)  
Source: [#3418](https://github.com/emdash-cms/emdash/pull/3418)

Fixes registry plugin updates ignoring `policy.minimumReleaseAge`. Updating an installed plugin to a release younger than the configured age, or to a release without a valid index timestamp, is now refused, just as installing it is. Publishers and packages listed in `minimumReleaseAgeExclude` remain exempt.

  The admin update endpoint (`POST /_emdash/api/admin/plugins/registry/:id/update`) now refuses a `version` older than the installed one with `DOWNGRADE_NOT_ALLOWED`; the admin dashboard never sends one, so dashboard updates are unaffected. Updates without `version` still follow the aggregator's latest release, which can be older than the installed one after a publisher withdraws the newest release. To roll back to an older release, uninstall the plugin and install that version.

### Change 579

Applies to: `emdash@0.42.0` (patch)  
Source: [#3485](https://github.com/emdash-cms/emdash/pull/3485)

Fixes fresh Cloudflare D1 sites remaining partially initialized when the first-request seed is interrupted while creating a collection. The next request now resumes the seed. Existing configured sites and sites initialized with `emdash seed` are left unchanged, so upgrades and cold starts do not recreate deleted sample content. Attempts to create a collection over an orphaned content table now return a specific conflict instead of a generic server error.

### Change 580

Applies to: `emdash@0.42.0` (patch)  
Source: [#3436](https://github.com/emdash-cms/emdash/pull/3436)

Fixes sites on Cloudflare D1 or SQLite that stay stuck on the `036_i18n_menus_and_taxonomies` migration after a first attempt stopped partway, for example on a slow cold start. Every retry failed with `no such table`, and pages rendered without CMS data. The migration now resumes where it stopped and completes, and content-taxonomy assignments come back intact.

  #### Already-stuck sites

  On a site that was already stuck at the menus, menu items, taxonomies, or taxonomy definitions table, earlier retries emptied that table. The migration completes after updating, but those rows must be restored from a backup, such as D1 Time Travel or a copy of the SQLite database file.

### Change 581

Applies to: `emdash@0.42.0` (patch)  
Source: [#1814](https://github.com/emdash-cms/emdash/pull/1814)

Fixes seed application failing with a database uniqueness error when a seeded slug or slugless entry ID belongs to content in the trash. In `skip` and `update` modes, EmDash leaves the trashed content unchanged and counts the collision as skipped. In `error` mode, it reports a conflict identifying the trashed entry. References and translations do not resolve through skipped trashed entries.

### Change 582

Applies to: `emdash@0.42.0` (patch)  
Source: [#3384](https://github.com/emdash-cms/emdash/pull/3384)

Fixes the setup wizard creating two administrator accounts when two passkey setup verifications finish at the same time. Whichever verification saves its account second now fails with `ADMIN_EXISTS`, and no second account is created.

### Change 583

Applies to: `emdash@0.42.0` (patch)  
Source: [#3326](https://github.com/emdash-cms/emdash/pull/3326)

Hardens redirect rules, including rules stored without going through the admin API:

  - The redirect middleware now only redirects to site-relative paths that start with a single `/`. It skips any rule whose destination has a scheme, starts with `//` or `/\`, or contains control characters, and logs a warning with the rule's ID.
  - Pattern sources treat parentheses and other regex characters as literal text. Previously a source such as `/(.*.*.*x)/[slug]` compiled into a regex that could stall requests, and one with an unbalanced `(` stopped every redirect on the site from working.
  - Fixes pattern rules that put a `[param]` before a `[...splat]`, such as `/[category]/[...rest]`, which swapped the two captured values.
  - Stored pattern rules whose source is malformed (for example, `/[a][b][c]`) are skipped with a warning instead of being compiled.
  - Seed files now get the same redirect checks as the redirects API. Validation fails when a pattern source is malformed, a destination uses a placeholder the source doesn't capture, or a destination would resolve to another site.

### Change 584

Applies to: `emdash@0.42.0` (patch)  
Source: [#3281](https://github.com/emdash-cms/emdash/pull/3281)

Fixes `astro build` failing with `GetStaticPathsRequired` inside an EmDash route when the Astro config sets `output: "static"`. Every route EmDash adds, including the admin, the API, `sitemap.xml`, and `robots.txt`, now renders on demand under either output setting, so a static-output site still needs a server adapter. The site's own pages keep Astro's default: under `output: "static"` they prerender at build time and show content from that build. Builds with `output: "server"` are unchanged.

### Change 585

Applies to: `emdash@0.42.0` (patch)  
Source: [#3455](https://github.com/emdash-cms/emdash/pull/3455)

Fixes `client.terms()` so dictionary consumers can skip usage counts. `client.terms("tag", { includeCounts: false })` leaves `count` off each term, and counts stay enabled by default.

### Change 586

Applies to: `emdash@0.42.0` (patch)  
Source: [#3327](https://github.com/emdash-cms/emdash/pull/3327)

Fixes stored cross-site scripting through `url` content fields. EmDash previously accepted `javascript:` and `data:` values, so a theme rendering `<a href={entry.data.website}>` could run an attacker's script on the site origin. A `url` field, including one inside a repeater or block, now accepts only these values:

  - `http:` and `https:` URLs
  - `mailto:` and `tel:` links
  - site-relative paths such as `/about`, and fragments such as `#contact`

  The REST API, MCP tools, site transfers, WordPress imports, and the admin editor reject any other value with a validation error. Seeds and plugin content updates also reject unsafe schemes and path forms that browsers resolve to another site, including `//example.com` and `/\\example.com`. The admin editor now accepts relative paths, fragments, `mailto:`, and `tel:` and keeps URL input left-to-right in every locale.

  Existing entries are not changed. An unsafe stored value is still returned by queries, and saving or duplicating that entry fails until the field is corrected. `sanitizeHref()` and `isSafeHref()` now reject unsafe protocol-relative, backslash-prefixed, and control-character forms when rendering older content.

### Change 587

Applies to: `emdash@0.42.0` (patch)  
Source: [#3303](https://github.com/emdash-cms/emdash/pull/3303)

Fixes a denial-of-service in public URL routing: a collection URL pattern with several placeholders in one path segment, such as `/{a}{b}{c}{d}{e}x`, let a single crafted request tie up the server for seconds while `resolveEmDashPath()` matched it.

  Collection URL patterns now allow at most one placeholder per path segment. `/{year}/{month}/{slug}.html` and `/p-{id}/{slug}` are still valid, but `/{year}{month}/{slug}` and `/{slug}-{id}` are rejected when a collection is created or its pattern is changed through the admin, the REST API, the MCP `schema_update_collection` tool, or a seed. Seed files with such a pattern fail validation before anything is applied. The admin's collection editor shows the problem next to the URL Pattern field.

  If a collection already has a pattern that breaks this rule, it keeps working for generating links in menus, sitemaps and redirects, but `resolveEmDashPath()` no longer matches it, and the site logs a warning naming the collection. REST, MCP and admin updates that send the stored pattern back unchanged still succeed. Give each placeholder its own segment (for example, change `/{slug}-{id}` to `/{id}/{slug}`) to route those entries again.

### Change 588

Applies to: `emdash@0.42.0` (patch)  
Source: [#3445](https://github.com/emdash-cms/emdash/pull/3445)

Fixes admin sign-in silently returning to the login page when no Astro session driver is configured. Signing in with a passkey, magic link, invite link, or signup link now fails with a `SESSION_UNAVAILABLE` error explaining that a session driver is required, and OAuth sign-in returns to the login page with the same explanation, instead of reporting success without keeping the user signed in. Magic links, invite links, and signup links stay usable for a retry. `astro dev` and `astro build` also warn when the driver is missing or sessions are disabled with `session: false`. The Node, Cloudflare, and Netlify adapters configure a driver automatically; on other adapters, such as Vercel, configure `session.driver` in `astro.config.mjs`.

### Change 589

Applies to: `emdash@0.41.0` (minor)  
Source: [#3294](https://github.com/emdash-cms/emdash/pull/3294)

Fixes `emdash export-seed` output so it survives `emdash seed` on a fresh database, and adds `--media-base-url` so exported media can be imported.

  - Exports sections and redirect rules. Anything a seed cannot represent is left out with a warning on stderr: redirect rules with status 410 or 451, duplicate redirect sources kept from older databases, and imported sections whose slug contains characters other than lowercase letters, digits, and hyphens.
  - Menu items that link to exported content now point at the restored entries instead of losing their link. `emdash seed` also restores links to entries in custom collections and collection archive links.
  - Scheduled entries are exported as drafts instead of being published on import.
  - Exports each collection's comments setting and its title and date fields, and whether each field is translatable. Seed fields accept `translatable`, and sections accept `source: "user"`.
  - Exports file fields and image sub-fields of repeaters as `$media` references, as well as image fields.

  `$media` URLs are site-relative by default, and `emdash seed` cannot download a relative URL, so those fields came back empty. Pass the source site's public URL to write absolute URLs:

  ```sh
  npx emdash export-seed --with-content=all --media-base-url=https://example.com > seed.json
  ```

  Without `--media-base-url`, the export warns when it writes relative media URLs. Images inside Portable Text fields are not converted and still refer to the source site's media.

### Change 590

Applies to: `emdash@0.41.0` (minor)  
Source: [#1928](https://github.com/emdash-cms/emdash/pull/1928)

Adds relations, and makes `reference` fields entry pickers that link through them. A relation joins two collections under a site-unique slug, with a label and an optional link limit for each side; a reference field shows one side of it. An entry's selection is shared by all its translations, and on collections with revisions it goes live when the entry is published. Send selections under `references` on entry create and update, keyed by field slug. To render them, pass the field slugs in the `references` option of `getEmDashEntry`, and use `getEmDashReferences` to page past the first 50. `emdash types` generates a `{Collection}References` interface, seeds accept a top-level `relations` array, and `emdash export-seed --with-content` exports each entry's links. See the [Relations guide](https://docs.emdashcms.com/guides/relations/).

  Upgrading changes existing data and APIs:

  - A reference field that names a target collection becomes a picker and keeps its entries. Fields with no target, fields marked searchable or indexed, and fields whose locales select different entries keep working as before; convert them by hand under Content Types.
  - Relations are no longer translated. A relation with different labels per locale keeps one set of labels. The relations API uses `slug` instead of `name`, requires `parentCollection` and `childCollection` on create, and no longer accepts `locale` or `translationOf`. `GET /_emdash/api/relations/:id/translations` is removed, and `GET /_emdash/api/relations` takes `collection` instead of `locale`.
  - `POST /_emdash/api/content/:collection/:id/references/:relation/children` is removed. Write selections through `references` on the content create and update routes instead.
  - `relations` is now a reserved collection slug. An existing collection with that slug keeps its content and API, but the admin no longer opens it.

  See [Reference fields bind to relations](https://docs.emdashcms.com/deployment/updating/#changed-reference-fields-bind-to-relations) for how existing fields are converted.

### Change 591

Applies to: `emdash@0.41.0` (patch)  
Source: [#3479](https://github.com/emdash-cms/emdash/pull/3479)

Updates the empty Plugins screen to open the registry when sandboxed plugin installation is available, or link to the plugin installation guide when it is not.

### Change 592

Applies to: `emdash@0.41.0` (patch)  
Source: [#3295](https://github.com/emdash-cms/emdash/pull/3295)

Shows the permissions a CLI or agent is requesting on the admin device authorization page (`/_emdash/admin/device`) before you approve its code. The page lists the permissions that approval will grant, and separately lists any requested permissions your role does not allow. The Authorize button stays disabled until the code is confirmed valid and at least one requested permission can be granted.

  A new authenticated `GET /_emdash/api/oauth/device/authorize?user_code=XXXX-XXXX` endpoint returns a pending code's `requestedScopes` and the `grantedScopes` an approval by the current user would receive. Unknown, already-used and expired codes return `INVALID_CODE` or `EXPIRED_CODE`.

### Change 593

Applies to: `emdash@0.41.0` (patch)  
Source: [#3478](https://github.com/emdash-cms/emdash/pull/3478)

Fixes registry plugin installs, updates, and media previews failing on Cloudflare Workers with errors such as `The publisher DID document could not be fetched.` Registry HTTPS requests now use the Workers Fetch API instead of unsupported raw TCP sockets.

### Change 594

Applies to: `emdash@0.41.0` (patch)  
Source: [#3456](https://github.com/emdash-cms/emdash/pull/3456)

Fixes cached pages continuing to show stale widget areas after an editor changes their widgets. `<WidgetArea>` now registers its cache dependency automatically, so templates do not need a separate widget-area query to receive invalidation.

### Change 595

Applies to: `emdash@0.41.0` (patch)  
Source: [#3451](https://github.com/emdash-cms/emdash/pull/3451)

Fixes `getEmDashEntry` stopping at the first locale that lacks an entry instead of continuing through the locale fallback chain. When the requested locale has no entry, it now returns the entry from the next locale in the chain, with `fallbackLocale` set, including in preview and visual-editing mode. An entry that exists in no locale now returns `entry: null` without an `error`, so pages that check `error` before `entry` show their not-found page instead of a 500 error.

### Change 596

Applies to: `emdash@0.40.1` (patch)  
Source: [`8bee2f4`](https://github.com/emdash-cms/emdash/commit/8bee2f4a2618394b6660540ea1d7d2599eccd087)

Updates the MCP `media_create` tool to complete pending signed uploads. Pass the `storageKey` returned by `POST /_emdash/api/media/upload-url` after uploading the file. Confirmation uses the same user and the file size supplied when the upload URL was issued.

  Media deletion and abandoned-upload cleanup preserve stored objects while another media record references the same key.

### Change 597

Applies to: `emdash@0.40.1` (patch)  
Source: [#3449](https://github.com/emdash-cms/emdash/pull/3449)

Fixes the inline Portable Text editor failing to load in visual editing under `astro dev` on sites installed with pnpm, along with the `Failed to resolve dependency` warnings for `lowlight`, `highlight.js`, and `highlight.js/lib/core` that `astro dev` and `astro build` printed on those sites.

### Change 598

Applies to: `emdash@0.40.1` (patch)  
Source: [`f9cac8d`](https://github.com/emdash-cms/emdash/commit/f9cac8d494952243a1c67c9a47cbc9f5b523a512)

Reduces D1 work when recording new 404 paths by moving log-cap maintenance to scheduled cleanup. The log remains bounded to 10,000 paths.

### Change 599

Applies to: `emdash@0.40.1` (patch)  
Source: [`190717a`](https://github.com/emdash-cms/emdash/commit/190717a12732c505636e231c3b2c43020d3a3a03)

Updates the `media_upload` MCP tool to accept base64-encoded content only. Pass the file bytes and `contentType`; callers that previously passed `url` must download the file before calling the tool.

### Change 600

Applies to: `emdash@0.40.1` (patch)  
Source: [`cc42ac9`](https://github.com/emdash-cms/emdash/commit/cc42ac94417a44a75aa5618e7b5c2ac2e2066c25)

Updates link rendering in nested Portable Text inside column and cover blocks. Nested and top-level Portable Text links now follow the same URL handling.

### Change 601

Applies to: `emdash@0.40.1` (patch)  
Source: [#3448](https://github.com/emdash-cms/emdash/pull/3448)

Fixes the setup wizard failing with "Failed to apply seed" on Cloudflare Workers when its sample content needs more database queries than one request allows. The wizard now adds sample content over as many requests as it needs and shows the progress. When a request fails, the content added so far is kept, and **Continue** adds the rest.

### Change 602

Applies to: `emdash@0.40.1` (patch)  
Source: [`a59690e`](https://github.com/emdash-cms/emdash/commit/a59690eea91699408994fe574c87f0e555aecc76)

Updates preview-signature snapshots to match the published site view. These snapshots include published content and its related SEO, taxonomy and media records. Signed-in editors can still request the complete draft snapshot with `?drafts=true`, and backups are unchanged.

### Change 603

Applies to: `emdash@0.40.1` (patch)  
Source: [`88253e0`](https://github.com/emdash-cms/emdash/commit/88253e0d6f68131a58316e71eb7550d413464c8a)

Updates production setup to use an explicitly configured public origin. Set `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL` before setup outside local development. Loopback development continues to use the request origin.

### Change 604

Applies to: `emdash@0.40.0` (minor)  
Source: [#3364](https://github.com/emdash-cms/emdash/pull/3364)

Adds bulk tagging for editors. Select posts from a collection's bulk-actions bar or paste up to 50 public links from the Tags page, review their exact titles and languages, and apply one existing or new tag. Assignments take effect immediately without publishing other draft edits, preserve existing tags, and report unmatched links or failed writes for retry.

### Change 605

Applies to: `emdash@0.40.0` (minor)  
Source: [#3320](https://github.com/emdash-cms/emdash/pull/3320)

Adds first-class `blocks` fields for ordered, typed page compositions. Define retained block-type versions through the schema API, MCP, or seed files; edit block cards in the admin; and render stored compositions with `<Blocks value components fallback>` from `emdash/ui`.

  Generated collection types include each retained block version, and `defineBlockComponents<T>()` type-checks that a component map covers every generated `_type`. Image, file, repeater-image, and Portable Text media inside blocks participate in normalization, MIME validation, usage tracking, and cleanup protection.

  Deploy renderer support before activating a breaking block-type version. Existing versions remain available for drafts, revisions, and stored content, and migrating a stored block to a new version requires explicit `migrateBlocks: true` intent.

  Sites upgrading from a release older than 0.39 must deploy 0.39 first and upgrade every runtime before creating a blocks field. The 0.39 unknown-field protection prevents an older runtime in a rolling deployment or rollback from overwriting block JSON.

### Change 606

Applies to: `emdash@0.40.0` (minor)  
Source: [#3167](https://github.com/emdash-cms/emdash/pull/3167)

Adds optional `link` on portable-text image blocks: editor link buttons work on image selection, and `Image.astro` wraps images in a sanitized `<a>` when `link.href` is set. Legacy `link: "https://…"` strings written by WordPress/Gutenberg imports are normalised on read, so already-imported linked images keep their link and are upgraded to the object shape on their next edit.

### Change 607

Applies to: `emdash@0.40.0` (minor)  
Source: [#1944](https://github.com/emdash-cms/emdash/pull/1944)

Localizes invite, magic-link, and account-recovery emails: they now follow the site locale (falling back to the requesting user's admin language) instead of always being sent in English. Email HTML sets `lang` and `dir` on the root element, so right-to-left languages render correctly. A non-canonical site locale (`pt-br`) is normalized to its catalog (`pt-BR`); an unsupported value falls back to the requesting user's admin language.

  `@emdash-cms/auth`'s invite and magic-link builders (`buildInviteEmail`, `buildMagicLinkEmail`, now exported) accept optional injected copy and locale via new `emailStrings`/`emailLocale` config options (`InviteEmailStrings`/`MagicLinkEmailStrings`). `@emdash-cms/admin/locales` exports the copy resolvers `getInviteEmailStrings`/`getMagicLinkEmailStrings` and the BCP 47 matcher `matchLocale`.

### Change 608

Applies to: `emdash@0.40.0` (minor)  
Source: [#3333](https://github.com/emdash-cms/emdash/pull/3333)

Adds optional `cc` and `replyTo` fields to plugin email messages, including from sandboxed plugins:

  ```ts
  await ctx.email.send({ to, cc: ["team@example.com"], replyTo: visitorEmail, subject, text });
  ```

  `ctx.email.send()` throws when `cc` is not an array of strings or `replyTo` is not a string. `email:beforeSend`, `email:deliver`, and `email:afterSend` hooks receive both fields on `event.message`, and the development console provider prints them. The Cloudflare email provider delivers both, and a message's `replyTo` overrides the provider's configured `replyTo`. Custom `email:deliver` providers should pass `cc` and `replyTo` to their email service.

### Change 609

Applies to: `emdash@0.40.0` (minor)  
Source: [#3360](https://github.com/emdash-cms/emdash/pull/3360)

Updates taxonomy definitions so `hierarchical` and `collections` belong to the taxonomy instead of to each locale. Every locale reads the same values, and translations can no longer disagree about whether a taxonomy is hierarchical or which collections it applies to. `label` and `labelSingular` stay per locale.

  This changes behavior for multilingual sites:

  - `PUT /_emdash/api/taxonomies/{name}` and the MCP `taxonomy_update` tool change `hierarchical` and `collections` for every locale, even when `locale` is passed. Previously they changed only the addressed locale's definition.
  - Creating a definition for a name that already exists in another locale joins that taxonomy, with or without `translationOf`, instead of starting a separate translation group. It takes the taxonomy's `hierarchical` and `collections`; a create that sends different values returns `VALIDATION_ERROR`, where it previously stored them for the new locale only. Change them with an update instead.
  - `getTaxonomyTerms()`, `getTaxonomyDef()` and `getTaxonomyDefs()` return a taxonomy in every locale, including a locale without its own definition, which takes its label from the first locale on its fallback chain that has one, else the default locale, else the lowest locale code. Previously such a locale got no definition and an empty term list, so the built-in Categories and Tags widgets rendered empty on sites whose default locale had no definition.
  - Seed files may omit `hierarchical` and `collections` on a taxonomy entry whose `translationOf` points at an entry with the same `name`. Applying a seed follows `translationOf` through entries with the same `name` and takes them from the last one, whatever the translations carry and wherever the entries appear in the file. Validation warns when a translation declares values other than the ones it takes, or when two entries that declare them for one taxonomy disagree. The exported `SeedTaxonomy` type marks both fields optional, so code that reads them from a seed must handle `undefined`. `emdash export-seed` writes them only on the entry the translations point at.
  - Importing a WordPress export (WXR) into a locale assigns the terms of a taxonomy that is defined only in another locale. Previously the import skipped them and reported the taxonomy as missing.

  The upgrade migration merges existing definitions of each taxonomy name into one. Where locales disagreed, the taxonomy becomes hierarchical if any locale's definition was, and applies to every collection any locale's definition listed, so no term tree flattens and no collection loses a taxonomy it showed in some locale. Definitions of one name that were in separate translation groups are joined into one group. Definitions of different names that shared a translation group, which older seed files and API versions could create, get one group per name.

  #### What should I do?

  If your site defines different `hierarchical` or `collections` values per locale on purpose, check them after upgrading and set the values you want once.

  If your code changes `hierarchical` or `collections` by writing to `_emdash_taxonomy_defs` with SQL, use the taxonomy API, the MCP `taxonomy_update` tool or a seed file instead. A direct write no longer changes what EmDash reads, only what sandboxed plugins see. EmDash still updates those columns whenever a taxonomy changes, for code that reads them.

  `@emdash-cms/plugin-test`: `runtimeHost.fixtures.taxonomyDefinition()` sets `hierarchical` and `collections` for every locale of the taxonomy.

### Change 610

Applies to: `emdash@0.40.0` (minor)  
Source: [#3346](https://github.com/emdash-cms/emdash/pull/3346)

Adds site transfer: export a whole EmDash site as a `.emdash` package and import it into an empty EmDash site, on Cloudflare (D1 and R2) or Node (SQLite or PostgreSQL). A package carries content, revisions, schema and block types, taxonomies, bylines, menus, widgets, redirects, SEO, settings, media files, and comments unless you leave them out. Imports are checked before anything is written, run in bounded steps, and end with a receipt issued only after the imported site is verified against the package.

  #### From the command line

  ```sh
  emdash site export --output site.emdash --url https://old.example.com
  emdash site import site.emdash --analyze --url https://new.example.com
  emdash site import site.emdash --plan sha256:… --confirm --url https://new.example.com
  ```

  - `site export` runs the export on the server, downloads and checks it file by file, and writes the package atomically. `--no-comments` leaves out comments and reactions. Run it again with the same `--output` to resume an interrupted export.
  - `site import <file> --analyze` checks the package locally, uploads only what the target is missing, and prints the plan: record counts, package users and suggested matches, the changes the import makes, warnings, blockers, and the plan digest. Map package users with `--map-principal <id or email>=<user id, email, or none>` (repeatable), and keep this site's title or tagline with `--use-target-title` and `--use-target-tagline`. The command exits with `2` when the plan has blockers.
  - `site import <file> --plan <digest> --confirm` runs the reviewed plan and prints the receipt. It refuses to run if the plan changed after review.
  - `site import status|resume|receipt <operation-id>` inspects, continues, or prints the receipt of an import. Resuming an import that is still uploading needs the package file as a third argument.

  Every command accepts `--json`; errors print as `{ "error": { "code", "message" } }`. The client adds matching `transfer*` methods and `users()`.

  #### REST API

  The API lives under `/_emdash/api/admin/transfer`. Exports: `POST exports` (with an optional `Idempotency-Key`), `POST exports/:id/advance` until `nextRequestInMs` is `null`, then `GET exports/:id/archive` for one archive or `GET exports/:id/manifest` and `GET exports/:id/files/<path>` file by file. Imports: `POST imports` with the package's `manifest.json`, `PUT imports/:id/files/<path>` for each file listed by `GET imports/:id/missing`, `POST imports/:id/analyze` until the plan is ready (optionally with `decisions`), `POST imports/:id/execute` with the reviewed `{ packageDigest, planDigest }`, `POST imports/:id/advance` until it finishes, and `GET imports/:id/receipt`. `GET capabilities` reports supported formats and limits and whether this site can receive an import.

  A plan lists every change the import makes as `transformations`, including those the exporter already made (for example, records left out because their parent no longer existed, or content that refers to media files the origin site did not have). `warnings` hold findings that need attention, and any `blockers` prevent execution.

  #### MCP

  The MCP server adds `site_transfer_capabilities`, `site_export_start`, `site_export_status`, `site_import_analyze`, `site_import_start`, `site_import_resume`, `site_import_status`, and `site_import_receipt`. Package files are uploaded over HTTP. Tool results are bounded summaries and never include record values, principal emails, media bytes, or download URLs.

  #### Access

  Site transfer needs the `transfer:export` or `transfer:import` permission (admins). API and OAuth tokens need `transfer:export` to export, `transfer:analyze` to upload and analyze, and `transfer:execute` to run, cancel, or abandon an import. The `admin` scope includes all three, so existing admin tokens and `emdash login` credentials can use site transfer; grant a single transfer scope to give a token, such as an agent's, narrower access.

  An MCP token without `admin` or the needed transfer scope can still start an export or import once an admin approves it: the tool fails with `TRANSFER_APPROVAL_REQUIRED` and an `approvalId`, a signed-in admin approves the request under **Settings → Transfer** (or `POST approvals/:id/approve`), and the agent repeats the call with `approvalId`. A request must be approved within 15 minutes, and an approval must be used within 15 minutes. It is single-use and bound to the user, the token, and the exact request.

  The audit log records who creates an export or import, requests, cancels, or abandons an import, or approves or denies a transfer request, and whose request completed or failed each import. Entries hold operation and approval ids, digests, record counts, and error codes, never package content.

  #### Writes during an import

  While an import is writing, and after a failed or cancelled import until it is abandoned, content and settings changes through the REST API, MCP, public comment and reaction forms, plugin routes, sandboxed plugins, and scheduled publishing return `503 TRANSFER_IMPORT_IN_PROGRESS`. Reads, sign-in, user management, API token management, and entry edit locks keep working. Do not send visitors to an imported site until its receipt is available.

  When the site cannot check whether writes are allowed, writes that returned `503 MEDIA_USAGE_ACTIVATION_CHECK_FAILED` now return `503 TRANSFER_FENCE_CHECK_FAILED`, in REST, MCP, and plugin route responses. Update any client that matches the old code.

  The public media route now refuses storage keys under `transfers/`. System cleanup removes an import's staged files 24 hours after it finishes and an export's when it expires.

### Change 611

Applies to: `emdash@0.40.0` (minor)  
Source: [#3376](https://github.com/emdash-cms/emdash/pull/3376)

Updates the `sqlite()` database adapter to open the database in write-ahead logging (WAL) mode, matching what `emdash init`, `emdash dev`, and `emdash seed` already do. Sites whose database was created or touched by those commands were already running in WAL mode; sites whose database was only ever opened by the running server switch to it on their next start.

  In WAL mode, SQLite keeps `-wal` and `-shm` files next to the database (for example `data.db-wal` and `data.db-shm`), and the server needs write access to the database directory. If your backup script copies only the `.db` file while the site is running, switch to `sqlite3 data.db ".backup backup.db"`, or stop the server first and copy all three files.

  Keep the database on a local disk or block volume: WAL does not work on network filesystems such as NFS or SMB.

### Change 612

Applies to: `emdash@0.40.0` (patch)  
Source: [#3354](https://github.com/emdash-cms/emdash/pull/3354)

Fixes entries that could not be saved because a rich text, multi-select, or repeater field held a blank string, typically left behind by an import. Saving failed with `expected array, received string` on a field the editor never touched. Blank or whitespace-only values for these fields are now stored as empty (`null`) when sent through the admin, the content API, or MCP, so such entries save normally and are repaired the next time they are saved from the admin. Blank values in required fields are still rejected as missing.

### Change 613

Applies to: `emdash@0.40.0` (patch)  
Source: [#3017](https://github.com/emdash-cms/emdash/pull/3017)

Fixes email-verification signup, which could not be completed: the verification email linked to the JSON API endpoint instead of the signup page, the signup page itself redirected anonymous visitors to login, and that redirect dropped the `?token=` from the URL. The email now links to `/_emdash/admin/signup?token=…` (as the invite email already did), the page is reachable without a session, and the login redirect preserves the query string of the page it returns to.

### Change 614

Applies to: `emdash@0.40.0` (patch)  
Source: [#3241](https://github.com/emdash-cms/emdash/pull/3241)

Fixes the General and SEO settings screens so removing the site logo, favicon, or default social image remains cleared after saving. REST, MCP, and `setSiteSettings()` callers can remove these media references by setting them to `null`; omitted settings remain unchanged.

### Change 615

Applies to: `emdash@0.40.0` (patch)  
Source: [#3400](https://github.com/emdash-cms/emdash/pull/3400)

Fixes new comments waiting for review with the reason "No moderator configured" on a site with one comment moderation plugin. When no `comment:moderate` choice is stored and exactly one plugin provides the hook, EmDash selects that plugin over the built-in moderator. EmDash no longer stores the built-in moderator as the choice when it is the only moderator, so a moderation plugin added later takes over.

  A choice stored by an earlier release is kept, which on most existing sites is the built-in moderator. The admin route `PUT /_emdash/api/admin/hooks/exclusive/comment:moderate` currently changes a stored choice.

### Change 616

Applies to: `emdash@0.40.0` (patch)  
Source: [#3382](https://github.com/emdash-cms/emdash/pull/3382)

Enforces the public comment submission rate limit under concurrent requests. Parallel submissions could previously all pass the check before any of them was saved, so a burst could post far more than the allowed 5 comments per 10 minutes per IP address (or 20 in total, shared by all visitors, when the site cannot determine a trusted client IP). The limit now resets at fixed 10-minute boundaries, so up to twice the cap can be accepted in quick succession across a boundary. On sites with Turnstile enabled, only submissions that pass the CAPTCHA count toward the limit. Submissions that pass the rate-limit check but are rejected later, for example by a `comment:beforeCreate` hook, now also count toward the limit. Rate-limited responses now include a `Retry-After` header.

### Change 617

Applies to: `emdash@0.40.0` (patch)  
Source: [#3358](https://github.com/emdash-cms/emdash/pull/3358)

Fixes `GET /_emdash/api/content/{collection}?status=all` returning an empty list. `status=all` now lists entries of every status, the same as omitting `status`. The endpoint, `EmDashClient.list()`, and `emdash content list --status` now reject any other value outside `draft`, `published`, `scheduled`, `archived`, `pending`, `private`, and `future` with a `400 VALIDATION_ERROR` instead of silently returning no items. Clients that sent a mistyped or unsupported status should send one of these values or omit `status`.

### Change 618

Applies to: `emdash@0.40.0` (patch)  
Source: [#3390](https://github.com/emdash-cms/emdash/pull/3390)

Fixes plugin cron schedules (`ctx.cron.schedule()` with `@daily`, `@hourly`, or standard cron expressions) so they resolve in UTC on every host. Node self-hosts previously resolved them in the server's `TZ`, so the same schedule fired at a different time than on Cloudflare Workers, which always runs in UTC.

  Node deployments whose `TZ` is not UTC will see recurring plugin tasks move after upgrading: `0 2 * * *` now runs at 02:00 UTC instead of 02:00 local time, and schedules no longer shift with daylight saving time. Each task switches the next time it runs or is rescheduled. Cloudflare Workers deployments and one-shot ISO 8601 schedules are unchanged. Plugin authors who need a local wall-clock time should write the expression in UTC; host-timezone resolution cannot be restored.

### Change 619

Applies to: `emdash@0.40.0` (patch)  
Source: [#3361](https://github.com/emdash-cms/emdash/pull/3361)

Fixes `definePlugin()` silently producing a plugin with no hooks when given a plugin descriptor, such as the result of `cloudflareEmail({...})`. The wrapped plugin registered normally but did nothing, so a wrapped email provider left the site with no email delivery. `definePlugin()` now throws an error that names the plugin, so a site that still wraps a descriptor fails to start until the wrapper is removed. Pass the descriptor directly to the `plugins` array of the `emdash()` integration instead:

  ```js
  // Before: a local plugin module whose createPlugin() returns
  // definePlugin(cloudflareEmail({ from: "cms@mails.example.com" }))

  // After, in astro.config.mjs
  emdash({
  	plugins: [cloudflareEmail({ from: "cms@mails.example.com" })],
  });
  ```

### Change 620

Applies to: `emdash@0.40.0` (patch)  
Source: [#3300](https://github.com/emdash-cms/emdash/pull/3300)

Fixes a D1/SQLite performance regression where taxonomy-filtered listings (e.g. `where: { category: "News" }` ordered by `published_at` or `created_at`) read orders of magnitude more rows than necessary. The `picked` CTE now uses a plain `JOIN` so the planner can drive from the content table's deleted-sort index, probe the pivot by primary key, and short-circuit at `LIMIT`, restoring the indexed-sort early-limit behavior.

### Change 621

Applies to: `emdash@0.40.0` (patch)  
Source: [#3359](https://github.com/emdash-cms/emdash/pull/3359)

Fixes every admin page (including login and the setup wizard) returning an empty response when `fonts: false` is set in the `emdash()` integration config. The admin now falls back to system fonts.

### Change 622

Applies to: `emdash@0.40.0` (patch)  
Source: [#3151](https://github.com/emdash-cms/emdash/pull/3151)

Fix `cloudflareEmail()` silently failing to reach `binding.send()` on some Astro Cloudflare builds, and make email delivery errors visible in runtime logs.

  - The provider now resolves `cloudflare:workers` `env` through a dedicated helper module (`cloudflare-email-env.ts`) so the Worker runtime evaluates it as a static import rather than a direct dynamic import of the built-in specifier. This avoids bundler/runtime paths where `import("cloudflare:workers")` inside the bundled Worker did not resolve.
  - `EmailPipeline.send()` now `console.error`s the provider and recipient before re-throwing a delivery error, so failures are not lost when callers (e.g. magic-link routes) intentionally swallow the error to avoid leaking whether an account exists.

  No configuration changes are required; existing `send_email` bindings continue to work.

### Change 623

Applies to: `emdash@0.40.0` (patch)  
Source: [#3348](https://github.com/emdash-cms/emdash/pull/3348)

Fixes gallery blocks seeded with `$media` showing empty images and losing their media on first edit. The `Gallery` component now renders these images, including galleries seeded with earlier versions, and the content editor previews them and keeps their media references, alt text, and dimensions when it saves. Seeding a gallery now stores each `$media` image as a regular gallery media reference. Galleries whose references an earlier autosave already stripped are not restored.

### Change 624

Applies to: `emdash@0.40.0` (patch)  
Source: [#3398](https://github.com/emdash-cms/emdash/pull/3398)

Fixes Portable Text image blocks seeded with `$media`, including those seeded with earlier versions, rendering with an empty `src` and losing their media reference when first edited in the admin or through visual editing. Seeding now stores the image as a regular media reference with its alt text and dimensions on the block, the same shape the editor saves. Blocks whose media reference an earlier edit already removed need their image selected again.

### Change 625

Applies to: `emdash@0.40.0` (patch)  
Source: [#3350](https://github.com/emdash-cms/emdash/pull/3350)

Fixes saving from visual editing changing custom blocks identified by `url`, such as embeds imported from WordPress, to use `id`, which dropped their `url`. Blocks now keep the identity field they were stored with: blocks with both `id` and `url` keep both, and blocks with neither no longer gain an empty `id`. Custom blocks inserted in the content editor no longer gain an empty `id` when no ID is entered.

### Change 626

Applies to: `emdash@0.40.0` (patch)  
Source: [#3438](https://github.com/emdash-cms/emdash/pull/3438)

Fixes upgrades that hang or fail on the `035_bounded_404_log` migration when `_emdash_404_log` holds many rows, on PostgreSQL, SQLite, and Cloudflare D1. Deduplicating the 404 log slowed down sharply as the log grew, so a log with a few hundred thousand entries never finished, held the migration lock, and on PostgreSQL could run the server out of memory. The migration now takes about as long as reading the log once, so sites no longer need to empty the 404 log before upgrading.

  #### Sites that already failed on this migration

  On SQLite and D1, a site whose earlier attempt stopped partway kept failing on every start with a unique-constraint error on `_emdash_404_log`. The migration now finishes deduplicating on the next start. If startup instead reports that the migration lock is held, [release the stuck migration lock](https://docs.emdashcms.com/deployment/core-migrations/#release-a-stuck-migration-lock) first. PostgreSQL sites were rolled back to their pre-migration state and simply complete on the next start.

### Change 627

Applies to: `emdash@0.40.0` (patch)  
Source: [#3338](https://github.com/emdash-cms/emdash/pull/3338)

Fixes cached published pages remaining stale when tag or category assignments change. Assignments still save immediately, and the editor clarifies that term changes do not wait for **Publish changes**.

### Change 628

Applies to: `emdash@0.40.0` (patch)  
Source: [#3337](https://github.com/emdash-cms/emdash/pull/3337)

Fixes magic link and account recovery emails failing for recipients whose mail is scanned (for example by Microsoft 365 Safe Links). Opening the link now shows a confirmation page in the admin, and the one-time link is only used when the recipient presses Continue, so a scanner that fetches the link no longer uses it up or receives the session. Links in emails sent before the upgrade keep working.

  `GET /_emdash/api/auth/magic-link/verify` no longer signs in; it redirects to the confirmation page. Scripts that signed in by requesting that URL must now send `POST /_emdash/api/auth/magic-link/verify` with a JSON body `{ "token": "..." }` and the `X-EmDash-Request: 1` header, then keep the returned session cookie.

### Change 629

Applies to: `emdash@0.40.0` (patch)  
Source: [#3416](https://github.com/emdash-cms/emdash/pull/3416)

Fixes marketplace plugin updates installing a version that failed or did not clear the marketplace security audit. Updating to a version whose audit verdict is `fail` or `warn`, whether it is the latest version or one chosen explicitly, is now refused with the same `AUDIT_FAILED` error as installing it, and the installed version stays in place.

### Change 630

Applies to: `emdash@0.40.0` (patch)  
Source: [#3433](https://github.com/emdash-cms/emdash/pull/3433)

Fixes the MCP `content_duplicate` tool letting contributors and authors copy content owned by other users. The tool now requires permission to edit the source item, matching the REST duplicate endpoint: authors can duplicate their own content, editors and above can duplicate anyone's, and contributors can no longer duplicate content through MCP. The copy is now attributed to the user who made it instead of the source item's author.

### Change 631

Applies to: `emdash@0.40.0` (patch)  
Source: [#3067](https://github.com/emdash-cms/emdash/pull/3067)

Media deletion no longer leaves files behind. The MCP `media_delete` tool and the plugin `ctx.media.delete()` API now remove the stored file as well as the record, matching the admin API. When the storage delete fails, `DELETE /_emdash/api/media/:id` reports `storageDeleted: false` instead of a plain success, and the periodic cleanup retries the file deletion until it succeeds.

### Change 632

Applies to: `emdash@0.40.0` (patch)  
Source: [#3413](https://github.com/emdash-cms/emdash/pull/3413)

Fixes the Media Library **Used in** tab reporting no usage for a file selected as the site logo, favicon, or default social image. Those settings appear as a **Site Settings** result, `GET /_emdash/api/media/{id}/usage` lists them in a new `siteSettings` array, and `usage.count` includes them. An empty **Used in** tab now says "No tracked references found" and names what is not checked, such as custom rich text blocks, instead of stating that the file is not used in any content.

### Change 633

Applies to: `emdash@0.40.0` (patch)  
Source: [#3395](https://github.com/emdash-cms/emdash/pull/3395)

Fixes `astro build` failing with `Rollup failed to resolve import "cloudflare:sockets"` on Astro 6 sites that use `@astrojs/node` or another non-Cloudflare adapter, so EmDash's own import no longer needs a `vite.build.rollupOptions.external: [/^cloudflare:/]` workaround.

### Change 634

Applies to: `emdash@0.40.0` (patch)  
Source: [#3386](https://github.com/emdash-cms/emdash/pull/3386)

Fixes passkey sign-in options revealing whether an email address has an account. `POST /_emdash/api/auth/passkey/options` now ignores the optional `email` field and returns the same options for every request, so the browser offers any passkey saved for the site. The default admin login is unaffected. Clients that posted `email` to this endpoint to sign in with passkeys not stored on the authenticator (non-discoverable credentials, such as some older security keys) can no longer sign in with those keys. Register a passkey on an authenticator that supports discoverable credentials (most platform authenticators and current security keys), or sign in with a magic link or a configured OAuth provider. The `@emdash-cms/admin` `PasskeyLogin` component's `showEmailInput` prop is deprecated and no longer shows an email field; existing callers still type-check and can drop the prop. The previous email-scoped behavior cannot be restored.

### Change 635

Applies to: `emdash@0.40.0` (patch)  
Source: [#3419](https://github.com/emdash-cms/emdash/pull/3419)

Fixes click-to-edit for text on the page in Edit mode:

  - In the Playground, clicking an editable title or text field now edits it in place, and clicking an editable image opens the image picker. Previously these fields showed an outline on hover but did nothing when clicked.
  - Multi-line text fields, such as excerpts, now edit in place when the page shows the field's stored text unchanged, and line breaks added while editing are saved. Previously, clicking a text field always opened the entry in the admin. It still does when the page shows the text transformed, for example Markdown rendered as HTML or a shortened excerpt, so an edit on the page can't overwrite the full stored text.
  - Clicking an editable field inside a link, such as a title in a post card, edits the field instead of following the link, including when the field is clicked before the editor has finished loading.

### Change 636

Applies to: `emdash@0.40.0` (patch)  
Source: [#1745](https://github.com/emdash-cms/emdash/pull/1745)

Fixes preview links 404ing on sites with a custom collection `url_pattern`. The content Preview button now resolves the collection's `url_pattern` (the same route the sitemap and "View published" links use) instead of the hard-coded `/{collection}/{id}`, falling back to `/{collection}/{id}` only when no pattern is configured. An explicit `pathPattern` or `EMDASH_PREVIEW_PATH_PATTERN` still takes precedence.

### Change 637

Applies to: `emdash@0.40.0` (patch)  
Source: [#3403](https://github.com/emdash-cms/emdash/pull/3403)

Fixes registry plugin installs and updates on Node.js sites, along with the plugin icons, banners, and screenshots on the admin's registry plugin page. Since 0.36.0, every registry download on Node.js failed, and installs stopped with errors such as `The publisher DID document could not be fetched.` Sites on Cloudflare Workers were not affected.

### Change 638

Applies to: `emdash@0.40.0` (patch)  
Source: [#3399](https://github.com/emdash-cms/emdash/pull/3399)

Fixes the admin plugin registry showing "Handle unavailable" for every publisher and scrolling sideways, so verified publisher handles now appear and unresolved publisher identifiers stay inside their cards.

  A publisher whose handle no longer resolves back to its account now shows **INVALID HANDLE**, and installing its plugins from the registry detail page is disabled until the publisher fixes the handle. Plugins that are already installed keep running.

### Change 639

Applies to: `emdash@0.40.0` (patch)  
Source: [#3410](https://github.com/emdash-cms/emdash/pull/3410)

Reduces the D1 queries needed to apply a seed with sample content, such as through the setup wizard's **Include sample content** option, from 22 to 10 per published entry with plain fields, leaving more of a Worker invocation's D1 query limit for larger seeds.

### Change 640

Applies to: `emdash@0.40.0` (patch)  
Source: [#3355](https://github.com/emdash-cms/emdash/pull/3355)

Fixes seeds that declare `category` or `tag` losing their labels and collection assignments. Every new database starts with built-in versions of these two taxonomy definitions, and seeding skipped them as existing. Until a site edits them, the built-in definitions are now replaced by the seed's in every `onConflict` mode, including `--on-conflict error`, which no longer fails on them. Edited definitions are still kept by the default `skip` mode. Running `emdash seed` against an existing site that never edited these two taxonomies now applies the seed's labels, collections, and hierarchy to them. `applySeed()` results include `taxonomies.skipped`, `emdash seed` prints it, and the automatic first-boot seed logs a warning when it keeps any existing taxonomy definitions.

### Change 641

Applies to: `emdash@0.40.0` (patch)  
Source: [#3401](https://github.com/emdash-cms/emdash/pull/3401)

Fixes `kvCache()` rate-limit (429) errors, logged as `[object-cache] epoch bump failed`, when a seed with sample content is applied on Cloudflare Workers, such as through the setup wizard's **Include sample content** option. Applying a seed now writes each invalidated cache key to KV once, when the seed finishes, instead of once per entry.

### Change 642

Applies to: `emdash@0.40.0` (patch)  
Source: [#3356](https://github.com/emdash-cms/emdash/pull/3356)

Fixes public pages redirecting visitors and crawlers to `/_emdash/admin/setup` when the database has never been migrated. With the default automatic migration mode, the first public request now migrates the database and renders the page. If that fails, the page answers with a temporary uncached `503` that links to the setup wizard. Opening `/_emdash/admin` on a new site still leads to the setup wizard.

### Change 643

Applies to: `emdash@0.40.0` (patch)  
Source: [#3357](https://github.com/emdash-cms/emdash/pull/3357)

Fixes anonymous public page requests making a second database connection attempt after the setup check on a fresh server instance has already failed to reach the database. The request now skips CMS runtime initialization and renders without plugin-contributed metadata and page fragments, as it already did when runtime initialization failed. Later requests retry the check, and a server instance whose runtime is already running keeps using it.

### Change 644

Applies to: `emdash@0.40.0` (patch)  
Source: [#3368](https://github.com/emdash-cms/emdash/pull/3368)

Fixes term translations that could sit under a different parent than the term they translate. A translation created without a parent through the REST API, MCP `taxonomy_create_term`, the plugin `createTerm()` API, a seed file or a WordPress import now takes its term's parent and position instead of becoming a root term in its locale; sending `parentId: null` does the same as leaving it out. A translation created under a different parent moves the term in every locale, as changing the parent through any locale already did.

  On sites where earlier versions left a term's locales under different parents, saving the term's parent from any locale now moves every locale under it. The admin's term dialog sends the current parent on every save, so the first save of such a nested term, even a label change, settles its parent for all locales.

### Change 645

Applies to: `emdash@0.40.0` (patch)  
Source: [#3380](https://github.com/emdash-cms/emdash/pull/3380)

Malformed invite, signup, and magic-link tokens now return a clean "invalid token" error instead of a 500. Token hashing tolerates values that aren't valid base64url, so an unrecognized token misses the lookup like any other unknown token.

### Change 646

Applies to: `emdash@0.40.0` (patch)  
Source: [#3405](https://github.com/emdash-cms/emdash/pull/3405)

Fixes `ctx.media.upload()` in trusted (in-process) plugins accepting any content type and keeping the filename's extension, which let a public plugin route, such as the forms plugin's submit endpoint, store files like HTML pages that the site then served under their own type. Trusted plugins can now upload through `ctx.media.upload()` or request an upload URL through `ctx.media.getUploadUrl()` only for the types in the default media upload allowlist: PNG, JPEG, GIF, WebP, and AVIF images, video, audio, and PDF. Any other type, including SVG and `application/octet-stream`, throws a `PluginRouteError` with status `415 UNSUPPORTED_MEDIA_TYPE`, and a malformed content type throws one with status `400`. A file stored by `upload()` or reserved by `getUploadUrl()` gets an extension that matches its content type, so an upload named `page.html` with type `image/png` is stored and served as a PNG; when the type has no known extension, the filename's extension is kept only if it belongs to an allowed media type. Trusted plugins that uploaded other types must switch to one of the accepted types.

### Change 647

Applies to: `emdash@0.40.0` (patch)  
Source: [#2889](https://github.com/emdash-cms/emdash/pull/2889)

Generated `emdash-env.d.ts` files now include `entry.data.byline?: BylineSummary | null` alongside `bylines`, matching the byline data hydrated by `getEmDashEntry` and `getEmDashCollection` at runtime.

### Change 648

Applies to: `emdash@0.40.0` (patch)  
Source: [#3397](https://github.com/emdash-cms/emdash/pull/3397)

Fixes the image popover in the visual editing toolbar: uploads no longer report "Save failed" and leave an unused copy in the media library on each attempt, the media library lists your images instead of "No images found", and alt text edits on an existing image are saved.

### Change 649

Applies to: `emdash@0.40.0` (patch)  
Source: [#3051](https://github.com/emdash-cms/emdash/pull/3051)

Fixes Workerd plugins retaining access after they are disabled or unloaded, and keeps capabilities, allowed hosts, and storage declarations scoped to the loaded plugin version. Re-enabling a plugin issues fresh credentials.

### Change 650

Applies to: `emdash@0.39.1` (patch)  
Source: [#3311](https://github.com/emdash-cms/emdash/pull/3311)

Fixes `emdash migrate` failing on Cloudflare D1 with `incomplete input: SQLITE_ERROR (migration: 081_redirect_write_guards)`. The redirect loop triggers no longer contain an inner `CASE ... END;`, which the D1 HTTP API treated as the end of the `CREATE TRIGGER` statement. Loop detection is unchanged. Sites where 081 stopped partway can run `emdash migrate` again: the migration resumes safely.

### Change 651

Applies to: `emdash@0.39.0` (minor)  
Source: [#3180](https://github.com/emdash-cms/emdash/pull/3180)

Adds binary-safe `ctx.http.fetch()` behavior to sandboxed plugins on Cloudflare Worker Loader and Node/workerd. Request and response bodies are buffered with an 8 MiB decoded limit, and the returned WHATWG `Response` preserves bytes, status text, headers, final URL, redirect state, and clones across both runners.

  Redirected requests follow Fetch method and body rules. The Node/workerd runner also applies the installed version's current network capability and host list immediately after a plugin update.

  #### Reading binary responses

  Read bytes from the buffered response with the standard Response API:

  ```ts
  const response = await ctx.http!.fetch("https://api.example.com/report");
  const bytes = new Uint8Array(await response.arrayBuffer());
  ```

  #### Testing external HTTP

  `createPluginRuntimeTestHost()` adds `http.respond()`, `http.requests()`, and `http.clear()` for deterministic production-bridge tests:

  ```ts
  await host.http.respond("https://api.example.com/report", new Response(new Uint8Array([0, 255])));
  await host.transport.invokeRoute("import-report");
  expect(host.http.requests()).toContainEqual(
  	expect.objectContaining({ url: "https://api.example.com/report" }),
  );
  ```

### Change 652

Applies to: `emdash@0.39.0` (minor)  
Source: [#3188](https://github.com/emdash-cms/emdash/pull/3188)

Adds saved-entry panels and actions for sandboxed plugins. Declare collection-filtered `admin.editorPanels` and `admin.editorActions` entries that point to private plugin routes.

  Panels load Block Kit only when an editor opens them. Actions support confirmation and can return a toast, request an entry refresh, or navigate through a structured link target. EmDash reloads and ownership-authorizes the saved entry before invocation, then exposes only its canonical identity, locale, and version through `routeCtx.ui`; unsaved editor values never cross the sandbox boundary.

  `createPluginRuntimeTestHost()` includes panel and action helpers that exercise the production authorization, response-validation, and Worker Loader path.

### Change 653

Applies to: `emdash@0.39.0` (minor)  
Source: [#3171](https://github.com/emdash-cms/emdash/pull/3171)

Adds capability-gated schema, translation, public URL, and content revision discovery for plugins.

  Declare `schema:read` to list collection and field definitions through `ctx.schema`. Existing `content:read` access can inspect safe content identity, discover locale siblings with `getTranslations()`, and resolve published routes with `getPublicUrl()`. Public URL resolution follows the site's collection pattern, locale routing, and trailing-slash policy and returns `null` for content without a public route.

  Revision snapshots require the separate `content:revisions:read` capability because retained history can contain field values that an administrator removed later. This capability implies ordinary `content:read` access. Installation and plugin updates show both new authorities for consent, and the native, Cloudflare Worker Loader, and Node.js workerd runtimes expose the same methods.

### Change 654

Applies to: `emdash@0.39.0` (minor)  
Source: [#3184](https://github.com/emdash-cms/emdash/pull/3184)

Adds capability-gated redirect access for sandboxed plugins. Declare `redirects:read` to list redirect rules with cursor pagination and read a rule with an opaque `_rev`. Declare `redirects:write` to create, update, and delete redirect rules; write access implies read access and installation consent states that the plugin can change where visitors are sent.

  Redirect mutations use EmDash's redirect validation and cache invalidation path. Writes are serialized across runtimes so duplicate-source and loop validation use a consistent rule graph. The expanded redirect schema remains compatible with writes from previous host processes during rolling deployments. Loop validation runs when a rule is created or its source or destination changes; enabled-only updates retain the host API's existing behavior. Updates and deletes require the latest `_rev`, reject concurrent changes with `CONFLICT`, and do not let plugins set the host-owned automatic redirect marker. The Cloudflare Worker Loader and Node.js workerd runners expose the same API, and `createPluginRuntimeTestHost()` includes redirect fixtures and inspection for production-boundary tests.

### Change 655

Applies to: `emdash@0.39.0` (minor)  
Source: [#3145](https://github.com/emdash-cms/emdash/pull/3145)

Updates plugin discovery to show only the registry. Sites with an enabled `sandboxRunner` use the hosted aggregator at `https://registry.emdashcms.com` by default. The new top-level `registry` option accepts a registry URL or configuration object, while `registry: false` disables registry discovery and registry-installed plugins without disabling the sandbox runner.

  The former `experimental.registry` location is deprecated but remains supported when the top-level option is omitted. A top-level value takes precedence.

  The `marketplace` integration option is deprecated but remains supported for plugins already installed from Marketplace. Those plugins continue to run and can still be updated or uninstalled from **Plugins**. Marketplace browse and install pages are hidden, and configured sites display a migration guide banner.

  #### What should I do?

  Move an existing `experimental.registry` value to the top-level `registry` option. The deprecated location continues to work during the pre-1.0 compatibility period.

  Set `registry: false` if the site needs its sandbox runner but should not load registry-installed plugins or expose registry discovery.

  Keep `marketplace` configured while any installed Marketplace plugin still needs updates. Replace or uninstall those plugins, then remove the option by following the [Marketplace migration guide](https://docs.emdashcms.com/plugins/migrate-from-marketplace/).

### Change 656

Applies to: `emdash@0.39.0` (minor)  
Source: [#3170](https://github.com/emdash-cms/emdash/pull/3170)

Adds `comments:read` and `comments:moderate` for sandboxed plugins. `ctx.comments` can get, count, and cursor-page through non-trashed comments, and can change a comment between `approved`, `pending`, and `spam` when the caller supplies the status it previously observed.

  `comments:read` exposes comment bodies, author names and email addresses, pseudonymous IP hashes, user agents, and moderation metadata. It does not expose the linked EmDash user-account ID. `comments:moderate` implies that read access, and installation or an update that requests either capability requires operator consent.

  Status changes use the core moderation path. A stale expected status rejects with `COMMENT_STATUS_CONFLICT`, and an overlapping transition can reject with `COMMENT_MODERATION_IN_PROGRESS`; a successful transition runs `comment:afterModerate` once with the calling plugin's origin and preserves approval notifications. Hard deletion and bulk status replacement are not included.

### Change 657

Applies to: `emdash@0.39.0` (minor)  
Source: [#3251](https://github.com/emdash-cms/emdash/pull/3251)

Adds explicit, consented access to selected unsaved content for sandboxed editor panels and actions.

  Plugins can request `admin.editor-draft:read` to receive extension-selected field values after an editor invokes them, and `admin.editor-draft:patch` to propose atomic whole-field `set` or `clear` operations. Patch access does not imply read access. Each extension must declare explicit collection scope and narrow its access to field slugs, translatable fields, or both.

  EmDash authenticates and authorizes the saved entry, reloads its schema and revision, validates snapshot and patch limits, and rejects stale or invalid responses. The admin shows a host-rendered before-and-after preview, applies accepted changes to the visible form, marks it dirty, and leaves saving to the editor. Panel load and ordinary typing do not expose draft data or invoke the plugin.

  `createPluginRuntimeTestHost()` now provides draft capture and host-validated patch application helpers for production-boundary plugin tests.

### Change 658

Applies to: `emdash@0.39.0` (minor)  
Source: [#3172](https://github.com/emdash-cms/emdash/pull/3172)

Adds separate sandboxed-plugin capabilities for reading media bytes and editing media metadata.

  Declare `media:bytes:read` to use `ctx.media.readBytes()`. Reads are available only for ready media, default to a 10 MiB limit, enforce the caller's limit while consuming the storage stream, and cannot request more than 16 MiB. The result includes the content hash; ordinary `media:read` metadata excludes content hashes, storage keys, and author identity.

  Ready-media metadata URLs use an authenticated media ID route. Authenticated callers with the `media:read` permission can fetch the asset without receiving its storage key; logged-out requests are rejected before the route queries media.

  Declare `media:metadata:write` to use `ctx.media.updateMetadata()` for alt text, captions, and focal points. This capability cannot upload, replace, move, or delete media. It does not imply `media:read` or `media:bytes:read`.

  `@emdash-cms/plugin-test` also provides binary media fixtures and inspection through the runtime-backed host so plugin tests can exercise the production Worker Loader bridge.

### Change 659

Applies to: `emdash@0.39.0` (minor)  
Source: [#3164](https://github.com/emdash-cms/emdash/pull/3164)

Fixes concurrent core migrations on Cloudflare D1 failing partway with errors such as `table "_plugin_storage" already exists`. `emdash migrate` and runtime migrations in `auto` mode take a migration lock in the D1 database. A second run waits up to 10 seconds: it succeeds without applying anything if the first run finishes in that time, and otherwise fails without applying migrations.

  A run that stops before releasing the lock leaves it held, because it may have stopped partway through a migration. This happens when a CI job is cancelled during `emdash migrate`, when a Worker in `auto` mode stops during a runtime migration, or when a development server is stopped while it applies migrations. Until the lock is released, pending migrations do not run and a D1 site in `auto` mode fails to initialize EmDash. Once the lock is older than a minute, migration runs fail at once with the lock's time and id, and the runtime retries after its migration-failure backoff.

  Adds `emdash migrate --release-lock <id>` to release such a lock. `emdash migrate --status` reports the lock and its id. After confirming that no migration is running, release the lock with that id:

  ```sh
  pnpm emdash migrate --release-lock 1788264000000
  ```

  Releasing the lock of a remote D1 database needs a build manifest and an API token with D1 Edit permission. A lock in the local D1 database of a development server is released with Wrangler. See [Release a stuck migration lock](https://docs.emdashcms.com/deployment/core-migrations/#release-a-stuck-migration-lock) for both procedures.

### Change 660

Applies to: `emdash@0.39.0` (minor)  
Source: [#2880](https://github.com/emdash-cms/emdash/pull/2880)

Adds the field constraints declared in a collection schema to the content editor, so authors see a limit before a save can fail on it.

  Text fields with `maxLength` show a live character count below the input and stop accepting input at the limit; a `minLength` is shown as a hint. Number fields with `min` or `max` show the allowed range and set it on the input. Content that is outside its bounds, such as text saved before a limit was lowered, is marked in the editor before a save is attempted.

  The admin manifest now carries a field's `validation` object for every field type. Previously only repeater, file and image fields exposed it, so length and range rules never reached the editor. Plugin field widgets for trusted plugins receive the same `validation` object as a prop, so a custom widget can enforce the limits without hardcoding them.

### Change 661

Applies to: `emdash@0.39.0` (minor)  
Source: [#3173](https://github.com/emdash-cms/emdash/pull/3173)

Adds `ctx.settings` for plugin configuration and encrypts fields declared as `type: "secret"` before writing them to the database. Native plugins, Cloudflare Worker Loader plugins, and Node/workerd plugins share the same versioned AES-GCM envelope and plugin-scoped API. `@emdash-cms/plugin-test` can update generated settings through the runtime host and inspect their raw persisted envelope.

  Set `EMDASH_ENCRYPTION_KEY` in the runtime process environment before saving secret settings. A standalone Node server does not load `.env` automatically. To rotate the key, place the new key first in a comma-separated list and retain old keys until every plugin secret has been saved again. EmDash does not currently report which key IDs remain in use, so track each resaved credential and verify its integration before removing an old key. Restores need both the database and every encryption key referenced by its stored envelopes.

  Cloudflare sites using `nodejs_compat` with a compatibility date before `2025-04-01` must also add `nodejs_compat_populate_process_env` before saving secrets through the generated admin form. Cloudflare enables that behavior by default for later compatibility dates.

  Existing plaintext secrets remain readable and are encrypted when saved again. The `ctx.kv.get("settings:<key>")` compatibility alias remains available throughout the EmDash 0.x release line; new plugin code should use `ctx.settings.get("<key>")`.

  Only fields declared as `type: "secret"` in `admin.settingsSchema` use this encryption path. Arbitrary plugin KV and state values are unchanged; credentials stored by the bundled AT Protocol and webhook notifier plugins are not migrated by this release.

### Change 662

Applies to: `emdash@0.39.0` (minor)  
Source: [#3120](https://github.com/emdash-cms/emdash/pull/3120)

Adds `GET /_emdash/api/health` so external tools can confirm an EmDash site is reachable and whether its plugin registry is enabled. The anonymous response does not query the database and permits cross-origin reads.

### Change 663

Applies to: `emdash@0.39.0` (minor)  
Source: [#3194](https://github.com/emdash-cms/emdash/pull/3194)

Adds separately consented publication and restore actions to native and sandboxed plugin contexts.

  Plugins with `content:publish` can read an entry with an opaque revision and publish, unpublish, schedule, or unschedule it through the same runtime behavior as REST and MCP. Each mutation requires the revision returned by the read or preceding action, and a plugin cannot recursively run the same action for the same entry. The capability implies `content:read` but not `content:write`.

  Plugins with `content:restore` can read and restore trashed entries without receiving ordinary content-read or write authority. Restore is revision-fenced and returns the next revision. Existing plugin installations receive neither capability unless a new version declares it and the administrator approves the expanded access.

### Change 664

Applies to: `emdash@0.39.0` (minor)  
Source: [#3185](https://github.com/emdash-cms/emdash/pull/3185)

Adds `hooks.content-policy:register` for sandboxed and native plugins that need to inspect and reject publication, scheduling, or unpublication without receiving content read, write, or publication-action access.

  Policy plugins can register `content:beforePublish`, `content:beforeSchedule`, and `content:beforeUnpublish`. Each event identifies the API, MCP, visual editor, plugin, scheduler, or system origin and includes the authenticated actor when one exists. Return `{ cancel: true, reason }` to reject the action with a stable error code. EmDash validates the reason as 1–500 plain-text characters. For allowed actions, the revision read before policy evaluation becomes the mutation precondition.

  Scheduled content runs `content:beforePublish` again when it becomes due. A policy rejection unschedules the entry, lists its public-safe reason and entry link on the dashboard, and avoids retrying the same permanent rejection on every scheduler tick. Successful rescheduling, publication, or deletion clears the record; administrators can dismiss stale records. `@emdash-cms/plugin-test` exposes stored scheduler rejections through `inspect.scheduledPolicyRejections()`.

### Change 665

Applies to: `emdash@0.39.0` (minor)  
Source: [#3190](https://github.com/emdash-cms/emdash/pull/3190)

Adds declared request and raw response contracts for sandboxed plugin routes across the native,
  Cloudflare Worker Loader, and Node/workerd runtimes.

  Use `methods` to have the host reject other HTTP methods with `405 Method Not Allowed`. Use
  `request.body` with `json`, `text`, `bytes`, `form-data`, or `none` for bounded buffered parsing, and
  list the safe request headers the handler needs. Undeclared routes retain their existing
  method-agnostic JSON and query-string behavior.

  Routes with `response: "raw"` return `pluginResponse()` with an unwrapped text or byte body, status,
  and allowlisted representation, download, or redirect headers. Raw responses are limited to 8 MiB.
  The host removes all other plugin-supplied headers, applies the route's cache and browser security
  policy, and rejects active same-origin content types.

  `pluginRoute()` infers a sandboxed handler's input from its declared body mode.
  `definePluginRoute()` provides the equivalent inference for trusted native routes.
  `createPluginRuntimeTestHost()` accepts `rawBody` for testing the production request parser with
  text, bytes, URL-encoded data, and multipart form data.

### Change 666

Applies to: `emdash@0.39.0` (minor)  
Source: [#3162](https://github.com/emdash-cms/emdash/pull/3162)

Adds `createPluginRuntimeTestHost()` for sandboxed plugin tests that must exercise EmDash orchestration instead of invoking an isolate directly. The host separates direct transport calls, fixtures, production actions, observable-state inspectors, scheduled time control, cold restart, and disposal.

  Runtime actions cover the shipped content lifecycle, plugin activation and deactivation, media upload, public comment submission, comment moderation, plugin-route policy, and scheduled task execution. The controlled scheduler clock applies to cron tasks and scheduled publishing. `restart()` retains D1, plugin storage, media storage, and plugin state while replacing runtime and isolate memory. The host captures delivered email for assertions.

  `createPluginTestHost()` and its top-level `invokeHook()` and `invokeRoute()` methods remain compatible for fast transport-level tests. `emdashPluginTest()` supplies the runtime modules required by the documented Vitest configuration. Generated plugin projects continue to use Worker Loader by default and describe Node/workerd parity as an opt-in test for runner-sensitive behavior.

### Change 667

Applies to: `emdash@0.39.0` (minor)  
Source: [#3174](https://github.com/emdash-cms/emdash/pull/3174)

Adds structured Block Kit navigation and host-attested administrator locale context for sandboxed plugin pages and dashboard widgets.

  Plugins can return `link` elements that target saved content, another page declared by the same plugin, generated plugin settings, or an external HTTP, HTTPS, or `mailto:` URL. EmDash constructs internal admin URLs and opens external links with `noopener noreferrer`. Links never dispatch block actions and cannot appear as form fields.

  Block Kit route handlers receive `routeCtx.ui` with the validated surface, administrator locale, and text direction. The host validates every sandboxed page and widget response before rendering it, rejects undeclared plugin-page targets and active URL protocols, and permits external images only over HTTPS to hosts declared in `allowedHosts` under `network:request` consent or under `network:request:unrestricted` consent. Responses are limited to 256 KiB, 20 levels, 2,000 nodes, 1,000 items per array, and 64 KiB per string.

  `createPluginRuntimeTestHost()` adds `admin.loadPage()`, `loadWidget()`, `act()`, and `submit()` helpers that exercise the private production route, Worker Loader isolate, host UI context, and response validation.

  This is a breaking security tightening for sandboxed plugins that return an external Block Kit image without matching network authority. EmDash rejects the complete page or widget response instead of allowing the administrator's browser to contact an unapproved host.

  #### What should I do?

  If a plugin returns external Block Kit images, add `network:request` and every image hostname to `allowedHosts`, or add `network:request:unrestricted` when the plugin genuinely requires any hostname. Publish a plugin update so administrators can review and approve the expanded authority. Root-relative images need no manifest change.

### Change 668

Applies to: `emdash@0.39.0` (minor)  
Source: [#3235](https://github.com/emdash-cms/emdash/pull/3235)

Adds a `scope=title` option to the search API and the `search()`/`searchCollection()` helpers that restricts matching to each collection's title field instead of the full indexed text.

### Change 669

Applies to: `emdash@0.39.0` (minor)  
Source: [#3182](https://github.com/emdash-cms/emdash/pull/3182)

Adds translation-aware sandboxed plugin content creation through `ctx.content.create(collection, data, { locale, translationOf })`.

  The source must be an active entry in the same collection. The new entry joins its translation group, inherits its byline credits and taxonomy assignments, and takes non-translatable field values from the source. Content validation and save hooks run in both the Cloudflare Worker Loader and Node/workerd runners. Save-hook-originated creates do not re-enter save hooks, and the creating plugin's own `content:afterSave` hook is not re-entered.

  Each translation group permits one active entry per locale. Duplicate locale creates return `CONFLICT`, missing sources return `NOT_FOUND`, invalid or unconfigured locales return `VALIDATION_ERROR`, and save hooks can return `SAVE_REJECTED`.

### Change 670

Applies to: `emdash@0.39.0` (minor)  
Source: [#3169](https://github.com/emdash-cms/emdash/pull/3169)

Adds the `taxonomies:write` sandboxed-plugin capability for creating taxonomy terms and adding or removing term assignments through `ctx.taxonomies`.

  Assignment methods accept term row IDs or translation-group IDs and apply idempotent deltas, so they do not replace existing assignments and concurrent additions are preserved. EmDash validates collection attachment, entry existence, term ownership, configured locales, translation identity, and hierarchy before changing taxonomy state. Sandboxed `createTerm()` rejects `parentId` for a non-hierarchical taxonomy instead of ignoring it. The capability implies `taxonomies:read` and requires renewed consent when an installed plugin first declares it.

  Existing REST and MCP term mutations also reject creating or updating a term with a parent in a non-hierarchical taxonomy. Callers that assign parents must mark the taxonomy as hierarchical before creating or reparenting terms.

  This release includes migration `082_taxonomy_translation_locale_unique`, which enforces one term per translation group and locale. If an existing database contains duplicate rows, the migration preserves them as independent term groups and copies their assignments before adding the unique index. It can restart safely after any completed statement.

  `@emdash-cms/plugin-test` adds taxonomy fixtures and an assignment inspector for production-boundary tests. Taxonomy definition management, assignment replacement, term updates, and term deletion remain unavailable to sandboxed plugins.

### Change 671

Applies to: `emdash@0.39.0` (patch)  
Source: [#3068](https://github.com/emdash-cms/emdash/pull/3068)

Reduces the CPU work needed to render the Archives widget on sites with many posts. Archive links, ordering, and post counts stay the same.

### Change 672

Applies to: `emdash@0.39.0` (patch)  
Source: [#3146](https://github.com/emdash-cms/emdash/pull/3146)

Fixes datetime sorting and range queries by storing every content datetime as a UTC ISO string with fixed milliseconds. The admin converts date-and-time fields through the site's configured timezone, while API, MCP, and CLI writes now require `Z` or an explicit UTC offset.

  The core migration reports noncanonical values before changing them, then normalizes content columns and revision snapshots in bounded batches. Legacy values without an offset use the site timezone. If a value falls in a repeated or skipped daylight-saving hour, the migration stops before writing and reports the content row or revision that needs an explicit offset.

### Change 673

Applies to: `emdash@0.39.0` (patch)  
Source: [#3228](https://github.com/emdash-cms/emdash/pull/3228)

Fixes content writes when a database schema contains a field type that the running EmDash version does not support. Entries remain readable, but the admin makes them read-only and content create or update requests return `UNSUPPORTED_FIELD_TYPE` instead of treating the unknown field as text and risking data loss.

  Deploy this release to every runtime before enabling a later EmDash feature that adds a new field type. Sites whose schemas use only supported field types require no action.

### Change 674

Applies to: `emdash@0.39.0` (patch)  
Source: [#3142](https://github.com/emdash-cms/emdash/pull/3142)

Fixes an entry with a pending draft becoming unsaveable after one of its fields is deleted. The draft revision stores the whole `data`, so the deleted field's value stayed in it and every read handed it back; writing that data back was then refused with `unknown field on collection`, an explicit `null` was refused too, and omitting the key was accepted but left the merge carrying it, so no request body got the entry out of the state. An update now drops a key the collection has no field for when the entry already stores it, and a saved entry is written without those keys, so it sheds them. A key the entry does not already store is still reported as an unknown field. This applies to every content write, including those made from a plugin or a sandboxed plugin bridge.

### Change 675

Applies to: `emdash@0.39.0` (patch)  
Source: [#3269](https://github.com/emdash-cms/emdash/pull/3269)

Fixes the generated OpenAPI document so publish, unpublish, and discard-draft include their optional request bodies, and restore-from-Trash describes the returned item and revision token. The MCP `content_unschedule` description now states that scheduled drafts return to draft while published entries stay published.

### Change 676

Applies to: `emdash@0.39.0` (patch)  
Source: [#3271](https://github.com/emdash-cms/emdash/pull/3271)

Fixes `emdash export-seed` changing the database it exports. The command now opens the source database read-only and stops with instructions to run `emdash migrate` when its schema is outdated, instead of applying pending migrations during an export.

### Change 677

Applies to: `emdash@0.39.0` (patch)  
Source: [#2776](https://github.com/emdash-cms/emdash/pull/2776)

Fixes `emdash export-seed --with-content` so `reference` field values survive a round trip through `emdash seed`. The export now names a reference's target by the seed id it assigns that entry, and writes a referenced collection before the collection pointing at it. Previously the export emitted the source database's row id, which the restored database does not carry: the literal `$ref:<row-id>` string was stored in the column, the restore reported success, and the reference was lost wherever it was rendered.

### Change 678

Applies to: `emdash@0.39.0` (patch)  
Source: [#2776](https://github.com/emdash-cms/emdash/pull/2776)

Fixes `emdash export-seed` so its progress line goes to stderr and kysely's `orderBy` deprecation notice is no longer triggered, allowing `emdash export-seed > seed.json` to write a file that parses as JSON. Previously the redirected file began with `ℹ Database: …` and `orderBy(array) is deprecated…`, the command still exited `0` with an empty stderr, and the corruption surfaced only when `emdash seed` rejected the file at restore time.

### Change 679

Applies to: `emdash@0.39.0` (patch)  
Source: [#3144](https://github.com/emdash-cms/emdash/pull/3144)

Fixes `menu_set_items` creating replacement items without a translation group and repairs existing affected items, so seed exports retain each item's localization identity.

### Change 680

Applies to: `emdash@0.39.0` (patch)  
Source: [#3248](https://github.com/emdash-cms/emdash/pull/3248)

Fixes registry plugins appearing in discovery but failing installation when their signed profiles predated repository metadata.

  Profiles without the optional repository extension permit releases without provenance. Manual publishing adds an available canonical HTTPS repository with optional provenance, preserves explicit profile policies on later releases, and refuses manual releases when the publisher requires provenance. EmDash routes installation verification correctly and shows site administrators actionable publisher guidance when signed records fail verification.

### Change 681

Applies to: `emdash@0.39.0` (patch)  
Source: [#2779](https://github.com/emdash-cms/emdash/pull/2779)

Fixes the image field type so a stored focal point is readable. `focalX` and `focalY` reach content entries but were missing from the generated collection types, so reading them from an image field was a type error. The dark-variant slot shares the media shape, so its focal point is readable on the same terms.

### Change 682

Applies to: `emdash@0.39.0` (patch)  
Source: [#3127](https://github.com/emdash-cms/emdash/pull/3127)

Fixes MCP write tools leaving cached pages stale on sites with Astro route caching enabled (for example `cacheCloudflare()`). A change made over MCP reached the database, but the cached page kept serving the old copy until its TTL expired. The tools now invalidate the same route-cache tags as the matching REST routes.

  #### Content tools

  `content_create`, `content_update`, `content_publish`, `content_unpublish`, `content_delete`, `content_restore`, `content_permanent_delete`, `content_schedule`, `content_unschedule`, `content_discard_draft` and `content_duplicate` invalidate the same tags as their REST routes.

  A `content_update` that only stages a draft invalidates nothing, as over REST. A `content_update` with a `status` still invalidates when its publish or unpublish step fails, if the update step already changed live content.

  #### Taxonomy, menu and settings tools

  `taxonomy_create`, `taxonomy_update`, `taxonomy_delete`, `taxonomy_create_term`, `taxonomy_update_term`, `taxonomy_delete_term`, `menu_create`, `menu_update`, `menu_delete`, `menu_set_items` and `settings_update` invalidate their taxonomy, menu or site-settings cache tags.

### Change 683

Applies to: `emdash@0.39.0` (patch)  
Source: [#3264](https://github.com/emdash-cms/emdash/pull/3264)

The MCP `taxonomy_update_term` and `taxonomy_delete_term` tools accept an optional `locale`, so a term whose translations share a slug can be edited or deleted in one language without touching the others. Without `locale`, the tools still act on the lowest matching locale, as before.

### Change 684

Applies to: `emdash@0.39.0` (patch)  
Source: [#3285](https://github.com/emdash-cms/emdash/pull/3285)

Exposes the existing media upload handler on authenticated Astro request locals, matching the published `EmDashHandlers` contract.

### Change 685

Applies to: `emdash@0.39.0` (patch)  
Source: [#3096](https://github.com/emdash-cms/emdash/pull/3096)

Fixes media usage tracking ignoring images inside Portable Text gallery blocks. A media item used only in galleries showed an empty "Used in" list and looked unused; gallery images are now indexed as `portable_text_image` references with a field path into the gallery (`body[3].images[0].asset._ref`). Indexes written before this fix are now reported as stale rather than complete, so gallery-only media no longer looks safe to delete until those indexes are rebuilt.

### Change 686

Applies to: `emdash@0.39.0` (patch)  
Source: [#3230](https://github.com/emdash-cms/emdash/pull/3230)

Fixes the `QueryOptions.limit` type comment to match the documented and enforced maximum of 100 rows. Plugin storage queries were already clamped at 100; the previous comment incorrectly stated 1000.

### Change 687

Applies to: `emdash@0.39.0` (patch)  
Source: [#3158](https://github.com/emdash-cms/emdash/pull/3158)

Fixes permanently deleting an entry leaving its byline credits in the database, where a seed that re-creates a slugless entry under the same ID picked them up. Credits left behind by entries deleted before this release are not removed.

### Change 688

Applies to: `emdash@0.39.0` (patch)  
Source: [#3180](https://github.com/emdash-cms/emdash/pull/3180)

Fixes repeat 404 hits unnecessarily running row-cap maintenance when consecutive requests share the same timestamp.

### Change 689

Applies to: `emdash@0.39.0` (patch)  
Source: [#3285](https://github.com/emdash-cms/emdash/pull/3285)

Restores the existing OpenAPI, relation-definition, and content-reference HTTP endpoints in generated Astro sites. These handlers were shipped in the package but omitted from route injection, so requests returned Astro's generic `404 Not Found` instead of reaching the API.

### Change 690

Applies to: `emdash@0.39.0` (patch)  
Source: [#3152](https://github.com/emdash-cms/emdash/pull/3152)

Fixes standard sandboxed plugins so lifecycle, content, media, comment, email, cron, and page metadata hooks run through the same ordered, capability-gated host pipeline as trusted plugins on Cloudflare Workers and Node.js.

  Sandbox contexts now expose canonical capabilities, database-backed `ctx.cron`, complete content metadata and filtering, and a real `Response` shape from `ctx.http.fetch()`. Cloudflare response bodies still cross the bridge as text. Admin-managed settings now share the `ctx.kv` settings namespace, lifecycle hooks run once at the correct install/enable boundary, and uninstall cleanup runs before plugin data or bundles are removed.

  Plugin builds also preserve hook, route permission and cache, MCP, settings, and field-widget metadata in registry bundles and npm descriptors.

### Change 691

Applies to: `emdash@0.39.0` (patch)  
Source: [#3068](https://github.com/emdash-cms/emdash/pull/3068)

Reduces duplicate database reads when widget areas render while layout prefetch is still running on remote database adapters.

### Change 692

Applies to: `emdash@0.39.0` (patch)  
Source: [#3285](https://github.com/emdash-cms/emdash/pull/3285)

Fixes registry and marketplace installation failing after the plugin bundle and state were written because the request runtime did not expose plugin lifecycle hooks. Failed plugin updates now restore the previous state, remove the failed bundle, and reactivate the previous version after resynchronizing the runtime. Registry update and uninstall requests are also registered in generated Astro sites instead of returning `404 Not Found`.

  Registry consent now uses a neutral summary when a release has no build provenance, keeps record identifiers and publisher-policy mechanics under collapsed technical details, and shows the requested permission count with a scroll cue for longer lists.

### Change 693

Applies to: `emdash@0.39.0` (patch)  
Source: [#3128](https://github.com/emdash-cms/emdash/pull/3128)

Fixes pages failing with `TypeError: Cannot read properties of undefined (reading 'set')` when a preview link, an `_edit` link or a signed-in editor reaches a response Astro renders without a route-cache handle, such as the 404 page for a URL that matches no route. EmDash's middleware now skips the route-cache opt-out when there is no cache handle instead of throwing.

### Change 694

Applies to: `emdash@0.39.0` (patch)  
Source: [#3162](https://github.com/emdash-cms/emdash/pull/3162)

Fixes ISO date-time plugin schedules being treated as recurring tasks when the cron parser accepts the timestamp. A successful one-shot task is now removed after it runs.

### Change 695

Applies to: `emdash@0.39.0` (patch)  
Source: [#3235](https://github.com/emdash-cms/emdash/pull/3235)

The search API now resolves the signed-in session, so `status=draft` queries return draft content for users with the required permission instead of silently falling back to published results. Anonymous requests are unaffected.

### Change 696

Applies to: `emdash@0.39.0` (patch)  
Source: [#3274](https://github.com/emdash-cms/emdash/pull/3274)

Fixes seed application overwriting admin-managed site settings. The default `skip` mode preserves existing settings such as `site:title` and `site:tagline` while filling in missing settings; use `update` to overwrite supplied settings or `error` to stop at the first conflict.

### Change 697

Applies to: `emdash@0.39.0` (patch)  
Source: [#3236](https://github.com/emdash-cms/emdash/pull/3236)

Adds a disposable R2 bucket to `emdashPluginTest()` so sandbox plugin tests can exercise `ctx.media.upload()` and `ctx.media.delete()` through the same Worker Loader bridge used in production.

  Fixes registry installation rejecting sandbox plugins whose manifests declare `content.publish`, `content.restore`, or `content.policy` access. These permissions now survive bundle-manifest validation and reach the normal installation consent checks.

### Change 698

Applies to: `emdash@0.39.0` (patch)  
Source: [#3221](https://github.com/emdash-cms/emdash/pull/3221)

Fixes 404 logging to enforce the `MAX_404_LOG_ROWS` cap only when a new unique path is inserted. Repeat hits now skip the full-table `COUNT(*)`, significantly reducing D1 row reads for sites that serve many repeated 404s.

### Change 699

Applies to: `emdash@0.39.0` (patch)  
Source: [#3238](https://github.com/emdash-cms/emdash/pull/3238)

Fix 404 logging on PostgreSQL. Recording a missed path failed with `column reference "hits" is ambiguous`, so the 404 log stayed empty and hit counts never incremented on Postgres. The 404 Errors tab and its hit counters now populate correctly.

### Change 700

Applies to: `emdash@0.39.0` (patch)  
Source: [#3290](https://github.com/emdash-cms/emdash/pull/3290)

Fixes API tokens scoped only to `settings:read` or `settings:manage` being accepted by the backup routes under `/_emdash/api/settings/backups`, including the full-site export. An API token now needs the `admin` scope to use any backup route; other tokens get a 403. Session sign-ins are unaffected.

  JSON backups also no longer include `emdash:site_url`, the deployment URL recorded at setup. Site settings, title, tagline, and locale are still included.

### Change 701

Applies to: `emdash@0.39.0` (patch)  
Source: [#3157](https://github.com/emdash-cms/emdash/pull/3157)

Fixes entries going live again after they were unpublished or restored from Trash.

  Unpublishing an entry cancels its pending schedule, so scheduled publishing no longer republishes it when the old time arrives. Restoring an entry from Trash returns it as a draft with no schedule, whatever its status was when it was trashed: a published entry is no longer public again the moment it is restored, and a schedule is dropped whether or not it has come due. This applies to **Restore** in the admin, `POST /_emdash/api/content/{collection}/{id}/restore`, the `content_restore` MCP tool, `emdash content restore`, and `EmDashClient.restore()`. Scripts and agents that restore an entry and expect it to be live must publish or schedule it afterwards. `content:afterRestore` hooks receive the entry with `status: "draft"`.

### Change 702

Applies to: `emdash@0.39.0` (patch)  
Source: [#3205](https://github.com/emdash-cms/emdash/pull/3205)

Fixes the content editor reporting a failed save with the field's slug and the validator's wording, such as `excerpt: Too big: expected string to have <=160 characters`. When a save, autosave, new entry or new translation fails field validation, the error toast now names each field by the label the editor shows and says what the field needs, for example "Summary can have at most 160 characters."

### Change 703

Applies to: `emdash@0.38.0` (minor)  
Source: [#3062](https://github.com/emdash-cms/emdash/pull/3062)

Adds a `group` setting to collections. Collections that share a group render as one collapsible folder in the admin sidebar, positioned where the first of them appears; a taxonomy joins the folder when every collection it is assigned to is shown in that folder. A folder you have not touched opens while one of its members is active; once you open or close it yourself, the sidebar remembers that choice in the browser. Set the group in the content type editor under Navigation, in seed files, or through the schema API and the MCP collection tools; leaving it empty keeps today's flat list.

### Change 704

Applies to: `emdash@0.38.0` (minor)  
Source: [#1963](https://github.com/emdash-cms/emdash/pull/1963)

`<EmDashHead>` now applies the entry's SEO panel values (title, description, image, canonical, noindex) automatically on server-rendered content pages. Previously the panel was silently ignored unless the page wired `getSeoMeta()` by hand.

  #### Affected pages

  Pages that include `<EmDashHead>` and fetch their entry through `getEmDashEntry()` receive the overlay. This includes warm object-cache hits, because `getEmDashEntry()` primes the same request-scoped cache from the cached snapshot when the loader never runs. Multi-entry collection results (e.g. `getEmDashCollection()`) are not currently covered.

  #### What editors can override

  Editor-set panel values replace the template-provided base fields for `description`, `og:title`, `og:description`, `og:image`, the canonical URL, and robots. They also feed the JSON-LD structured data, so head tags and structured data stay in sync.

  #### What plugins see

  Plugin `page:metadata` and `page:fragments` hooks — in the head and in the body components — receive the overlaid page context, but plugin contributions still win via first-wins dedup.

  #### What does not change
  - The `<title>` element remains the template's responsibility.
  - Prerendered pages and pages that bypass `<EmDashHead>` keep using `getSeoMeta()`.
  - No additional database query is made; the panel data rides along on the entry query the page already runs.

  #### Canonical and image URL resolution

  `getSeoMeta()` now resolves an explicit SEO panel canonical through the same resolver as `<EmDashHead>`: root-relative values (`/custom-path`) are absolutized against the site URL when one is configured (previously they were returned unchanged), and protocol-relative values (`//host/path`) pass through untouched. The same panel value now produces the same canonical URL on both paths.

  Protocol-relative SEO image references (`//cdn.example.com/x.png`) are no longer prefixed with the site URL, which previously produced a broken doubled-path URL. This corrects `og:image` output everywhere the panel image is resolved: the `<EmDashHead>` overlay, `getSeoMeta()`, and image URLs in the sitemap.

### Change 705

Applies to: `emdash@0.38.0` (minor)  
Source: [#2919](https://github.com/emdash-cms/emdash/pull/2919)

Adds an edit lock per content entry, so two people no longer discover a collision only after both have done the work.

  Opening an entry in the admin takes a lock on it. A second editor is told who has it and chooses between opening the entry read-only, where nothing they type can be lost to a refused save, and taking it over. After a take-over, the previous holder is told within two minutes that the entry moved on, their next save is refused, and a banner names who holds it now.

  The lock lasts seven minutes. The admin renews it every two minutes while the entry is open, so a pause in typing does not lose it, and every save on the entry extends it too. Leaving the editor or closing the tab releases it, as does moving the entry to the trash; a tab that loses power or network lets it lapse.

  #### Who is newly refused

  Scripts, API tokens and the CLI that update, delete, publish, unpublish, schedule or discard an entry while an editor has it open in the admin now receive `409 ENTRY_LOCKED` where the write used to succeed. This applies to every collection once the migration has run. The response's `error.message` names the holder and `error.details` carries their `userId`, `userName`, `acquiredAt` and `expiresAt`. Pass `"overrideLock": true` in the request body to write anyway, or `?overrideLock=true` on `DELETE`, which has no body. The CLI takes `--override-lock` on `content update`, `content delete`, `content publish`, `content unpublish` and `content schedule`. The MCP content tools do not honour the lock yet.

  Locks are per entry and per locale, so two translations of the same entry can be edited at once.

  Take or read a lock directly through `GET`, `POST` and `DELETE` on `/_emdash/api/content/{collection}/{id}/lock`.

  #### Turning it off

  Locking is on for every collection. Switch it off under **Content Types** → your collection → **Edit locking**, with `editLocking: false` in a seed file, or through `schema_update_collection`:

  ```json
  { "slug": "posts", "editLocking": false }
  ```

  #### Upgrading

  Includes database migration `075_entry_edit_locks`. Projects on the default `auto` runtime migration mode need no action. Projects that migrate as a deployment step: run `emdash migrate` before deploying this version.

### Change 706

Applies to: `emdash@0.38.0` (minor)  
Source: [#1526](https://github.com/emdash-cms/emdash/pull/1526)

Adds WordPress-style date tokens to collection URL patterns. `url_pattern` now supports `{year}`, `{month}`, `{day}`, `{hour}`, `{minute}`, `{second}` (resolved from the entry's publish date, zero-padded) alongside `{slug}` and `{id}` — so you can reproduce permalinks like `/{year}/{month}/{day}/{slug}.html`. The tokens resolve everywhere the pattern is used: sitemap canonical URLs, hreflang alternates, navigation menu links, slug-change auto-redirects, and the admin's preview and "View published" links. Tokens stay literal when an entry has no publish date, so canonical URLs remain stable across edits.

### Change 707

Applies to: `emdash@0.38.0` (minor)  
Source: [#2169](https://github.com/emdash-cms/emdash/pull/2169)

Adds `ctx.storage.<collection>.updateIf(id, { where, set?, delta? })` for atomic conditional updates to existing plugin documents. Use `where` to check stored fields, `set` to replace field values, and `delta` to increment or decrement integer counters. The method returns `{ applied: true, data }` with the updated document, or `{ applied: false }` when the document is absent or the condition fails. It never inserts a document.

  Malformed update arguments reject without writing. Deltas require safe integer operands and results; missing or `null` counters start at `0`. Invalid stored counters, overflow, and non-object documents return `{ applied: false }` without changing any fields.

  Available to native plugins and sandboxed plugins on Cloudflare and Workerd, with SQLite, D1, and PostgreSQL support. PostgreSQL serialization failures and deadlocks expose `code: "STORAGE_SERIALIZATION_FAILURE"` and `retryable: true`, including across sandbox transports. Retry standalone calls with bounded backoff, or restart the entire explicit transaction.

### Change 708

Applies to: `emdash@0.38.0` (minor)  
Source: [#2934](https://github.com/emdash-cms/emdash/pull/2934)

Adds responsive, lossless Portable Text tables with an accessible size picker, complete row and column controls, merge and split, persistent column widths, HTML and spreadsheet clipboard support, keyboard navigation, and right-to-left resizing. Wide tables keep their horizontal position while resizing, hide native scrollbar chrome, and show edge shadows for hidden columns.

  Use the compact, scrollable Table menu for structural actions, or press Backspace or Delete to remove selected full rows or columns. Undo restores the removed content and structure.

  The editor toolbar no longer includes Spotlight Mode, leaving more room for table controls at the standard editor width.

  The public renderer now preserves table headers, spans, alignment, and preferred widths. Existing legacy string-cell tables continue to render. `portableTextToProsemirror()` now returns real `table`, `tableRow`, `tableHeader`, and `tableCell` nodes, so custom ProseMirror schemas that consume its output must register the existing TipTap table extensions.

  Pass a localized `tablePlaceholder` string to `PortableText` to set the inline editor's initial table label. Omitted values retain the English label.

### Change 709

Applies to: `emdash@0.38.0` (minor)  
Source: [#3041](https://github.com/emdash-cms/emdash/pull/3041)

Adds the cause to the `SANDBOX_NOT_AVAILABLE` error and to the "Plugin sandbox is configured but not available on this platform" startup warning when a configured sandbox runner cannot run plugins. On Cloudflare Workers the message names the missing `worker_loaders` binding or `PluginBridge` export; on Node.js it says that the `workerd` binary did not run.

  Sandbox runners report the cause through a new optional `unavailableReason()` method on `SandboxRunner`. Runners without it keep the previous messages.

### Change 710

Applies to: `emdash@0.38.0` (minor)  
Source: [#2980](https://github.com/emdash-cms/emdash/pull/2980)

Adds `getVersioned`, `compareAndSet` and `compareAndDelete` to plugin storage collections and `ctx.kv`. Native and sandboxed plugins can create an absent key or condition a replacement or deletion on the revision they read, preventing concurrent requests from silently overwriting each other.

  Pass an explicit `null` revision to create only when absent. A successful replacement returns its new revision; a conflict returns `{ applied: false }`. Invalid input, permission failures and database failures reject the promise. Atomicity applies to one key, so changes spanning multiple records still require an application-level protocol.

  Update core and the sandbox adapter together and apply the host database migrations before using the methods. The migration initializes existing records without a backfill. Stored values are preserved, and existing unconditional writes continue to work while invalidating old revisions. Conditional keys are limited to 1,024 JavaScript string characters and values to 1 MiB of UTF-8 JSON.

### Change 711

Applies to: `emdash@0.38.0` (patch)  
Source: [#3057](https://github.com/emdash-cms/emdash/pull/3057)

Fixes content attribution for authenticated REST, visual editing, and MCP saves.

  - Revisions record the acting user without changing the entry owner. MCP updates preserve the existing owner, and actorless internal writes leave revision attribution unset instead of inferring it from ownership.
  - `content:beforeSave` and `content:afterSave` receive an actor snapshot with the authenticated user's `id` and `role`. The snapshot is isolated between hooks so one plugin cannot change the attribution seen by another.
  - The audit-log plugin stores the actor ID as `userId` on content create and update entries.

### Change 712

Applies to: `emdash@0.38.0` (patch)  
Source: [#3026](https://github.com/emdash-cms/emdash/pull/3026)

Fixes snapshot exports and content backups on PostgreSQL so preview snapshots, manual backups, and scheduled backups include the same content and portable schema metadata as SQLite.

### Change 713

Applies to: `emdash@0.38.0` (patch)  
Source: [#3075](https://github.com/emdash-cms/emdash/pull/3075)

Fixes overlapping marketplace or registry plugin updates and downgrades deleting the active plugin bundle. Updates retain previous version bundles so delayed work cannot remove a version that becomes active again.

### Change 714

Applies to: `emdash@0.38.0` (patch)  
Source: [#3078](https://github.com/emdash-cms/emdash/pull/3078)

Adds a fail-closed first-release exemption to the plugin registry's optional minimum release age policy. A package's first release can install immediately only when the aggregator reports exactly one retained release and confirms that it continuously observed the package's release history.

  Existing packages, backfilled packages, and packages with missing or incomplete history remain subject to the configured holdback. Deleted releases still count, and explicit publisher or package exemptions continue to work.

### Change 715

Applies to: `emdash@0.38.0` (patch)  
Source: [#3105](https://github.com/emdash-cms/emdash/pull/3105)

Fixes Cloudflare-backed Astro development servers hanging during initial setup or the first admin request.

### Change 716

Applies to: `emdash@0.38.0` (patch)  
Source: [#3103](https://github.com/emdash-cms/emdash/pull/3103)

Fixes the Portable Text `Gallery` component telling browsers each image fills the viewport. Its `sizes` attribute now describes one grid cell, using the gallery's column count and its two-column layout at 640px and below, so browsers stop downloading oversized images for multi-column galleries. Pass the new `sizes` prop to `Gallery` when it renders in a container narrower than the viewport.

### Change 717

Applies to: `emdash@0.38.0` (patch)  
Source: [#3074](https://github.com/emdash-cms/emdash/pull/3074)

Fixes visual editing saving a new draft when nothing changed. With edit mode on, the inline Portable Text editor saved the body every time focus left it and every time the page was left, even if no one had typed, because each save check compared freshly generated block keys against the stored ones. Entries picked up drafts that differed only in `_key` and showed "Pending changes" in the admin. The editor now compares its document with the one last saved, so an unedited body is never saved and a real edit is saved once.

### Change 718

Applies to: `emdash@0.38.0` (patch)  
Source: [#3090](https://github.com/emdash-cms/emdash/pull/3090)

Fixes non-translatable fields never reaching an entry's other translations on collections with revisions, which is the default. Publishing an entry now copies the non-translatable values it changed to the rest of its translation group, and a save that started from a translation's earlier version gets a conflict instead of overwriting the copied values. Values that already differ between translations stay as they are until a change to that field is published in one of them.

### Change 719

Applies to: `emdash@0.38.0` (patch)  
Source: [#2970](https://github.com/emdash-cms/emdash/pull/2970)

Fixes visual editing on list pages. Entries from `getEmDashCollection` now carry a working `edit` proxy in edit mode, so spreading `{...entry.edit.title}` renders the annotation and the toolbar makes the element editable. Previously every collection entry received a no-op proxy in every mode, so only pages built from `getEmDashEntry` were click-to-edit — fields shown exclusively in a list, and collections with no detail page, could not be edited on the page at all.

### Change 720

Applies to: `emdash@0.38.0` (patch)  
Source: [#3050](https://github.com/emdash-cms/emdash/pull/3050)

Fixes plugin HTTP requests with `allowedHosts` so initial URLs and redirects also pass SSRF validation. Requests are rejected when URL or DNS validation identifies an unsupported scheme or a non-public address.

  Existing callers of the shared outbound URL validator also reject these non-public ranges.

  The default validator resolves public hostnames through `cloudflare-dns.com` before dispatch. Self-hosted deployments must permit access to that endpoint when using the default resolver.

### Change 721

Applies to: `emdash@0.38.0` (patch)  
Source: [#2169](https://github.com/emdash-cms/emdash/pull/2169)

Fixes a plugin storage range filter whose every bound is `undefined` matching every row instead of failing. Building a bound from an optional value — `where: { stock: { gte: minStock } }` where `minStock` is `undefined` — type-checks, but contributed no SQL, so `query()` and `count()` returned the whole collection and `updateIf()` applied its write with no guard at all. A guarded decrement could then drive a counter past the bound the caller asked for.

  Such a filter now throws `StorageQueryError` naming the field. Pass a defined bound, or omit the field when you mean to match unconditionally:

  ```typescript
  const where = minStock === undefined ? {} : { stock: { gte: minStock } };
  await ctx.storage.products.query({ where });
  ```

### Change 722

Applies to: `emdash@0.38.0` (patch)  
Source: [#3091](https://github.com/emdash-cms/emdash/pull/3091)

Fixes permanently deleting an entry leaving its taxonomy term assignments in the database. The assignments are removed with the last translation of the entry and kept while another translation exists, including one in the trash.

### Change 723

Applies to: `emdash@0.38.0` (patch)  
Source: [#2351](https://github.com/emdash-cms/emdash/pull/2351)

New Cloudflare projects leave the paid-plan Worker Loader binding disabled so they can deploy on the Workers free plan. Enable sandboxed plugins in the scaffold prompt or with `--sandboxed-plugins`.

  The Cloudflare `sandbox()` helper now selects the runner from the `LOADER` binding in `wrangler.jsonc`, including the named environment selected with `CLOUDFLARE_ENV`. Without it, config-based sandboxed plugins do not load and marketplace or registry installs return `SANDBOX_NOT_AVAILABLE`, while browsing remains available.

### Change 724

Applies to: `emdash@0.38.0` (patch)  
Source: [#3076](https://github.com/emdash-cms/emdash/pull/3076)

Fixes marketplace plugin updates so administrators review newly requested capabilities, public routes, and MCP tools before granting them. Update confirmation remains pinned to the version that was reviewed, so a newer release requires a separate review.

### Change 725

Applies to: `emdash@0.38.0` (patch)  
Source: [#3077](https://github.com/emdash-cms/emdash/pull/3077)

Fixes invalid plugin registry settings causing the admin manifest to fail with a generic server error. EmDash reports malformed `experimental.registry` fields while Astro loads the site configuration. If invalid registry settings reach the runtime, the admin remains available and shows which field to correct in `astro.config.mjs`.

### Change 726

Applies to: `emdash@0.38.0` (patch)  
Source: [#2043](https://github.com/emdash-cms/emdash/pull/2043)

Taxonomy term counting no longer sends queries against declared collections that were never created, eliminating the phantom `no such table: ec_posts` database error logs that sites without a `posts` collection produced on every uncached taxonomy render. On multi-isolate deployments, term counts now pick up a collection created or deleted on another isolate within about a minute instead of immediately; the write-handling isolate reflects it at once.

### Change 727

Applies to: `emdash@0.38.0` (patch)  
Source: [#3101](https://github.com/emdash-cms/emdash/pull/3101)

Fixes taxonomy and menu translations being accepted under a different name than their source. Creating a taxonomy or a menu with `translationOf` through the REST API or the MCP `taxonomy_create` and `menu_create` tools now returns a validation error unless `name` matches the source.

### Change 728

Applies to: `emdash@0.38.0` (patch)  
Source: [#3092](https://github.com/emdash-cms/emdash/pull/3092)

Fix stale revision tokens after unpublish, discard, and revision restore.

  The admin editor now reads the new `_rev` returned by unpublish, discard-draft, and revision-restore responses and advances its optimistic-concurrency token before the next save. Unpublish also flushes pending editor changes before sending the request, matching the ordering already used for publish, schedule, and publication-date changes, and it now catches the promise rejection when the action is blocked by invalid fields or a click while another publishing action is already in progress. This prevents subsequent autosaves or publish actions from being refused as a 409 conflict, stops unpublished posts from overwriting unsaved edits, and avoids unhandled promise rejections from the unpublish button.

### Change 729

Applies to: `emdash@0.38.0` (patch)  
Source: [#2934](https://github.com/emdash-cms/emdash/pull/2934)

Fixes entries in wide collections failing to load on Cloudflare D1 with a "too many columns in result set" error.

### Change 730

Applies to: `emdash@0.37.0` (minor)  
Source: [#2897](https://github.com/emdash-cms/emdash/pull/2897)

Adds `id` to the `content:beforeSave` hook event when an existing item is updated, for both trusted and sandboxed plugins. `event.content` holds only the submitted field values, so a hook that needs the stored item, for example to audit or validate a change against it, can call `ctx.content.get(event.collection, event.id)`. The field is absent on creates.

### Change 731

Applies to: `emdash@0.37.0` (minor)  
Source: [#2899](https://github.com/emdash-cms/emdash/pull/2899)

Adds **Replace image** to the Media Library for ready JPEG, PNG, and WebP files stored by EmDash.

  Choose a same-format file to update every existing use of an image while preserving its media ID, filename, URL, alt text, caption, and location. The replacement can use different dimensions or an aspect ratio from the original. EmDash overwrites the original bytes and clears the focal point; it does not retain the previous file. The action works with local disk, R2, and S3-compatible storage.

### Change 732

Applies to: `emdash@0.37.0` (minor)  
Source: [#2912](https://github.com/emdash-cms/emdash/pull/2912)

**Breaking (MCP clients):** Requires `_rev` on the MCP `content_update`, `content_publish`, `content_unpublish` and `content_discard_draft` tools, so an agent can no longer write over changes it never read. The CLI has always required the token on `content update`; the MCP surface now matches it.

  The four tools previously accepted `_rev` as an optional parameter and performed the write when it was omitted. Such a call now fails validation with a message naming `content_get`. To migrate, read the item first and pass back the token from the response:

  ```json
  {
  	"collection": "posts",
  	"id": "01K4EXAMPLEID0000000000",
  	"data": { "title": "New title" },
  	"_rev": "MzoyMDI2LTA5LTA0IDEyOjMwOjAw"
  }
  ```

  The token is opaque; pass it through unchanged. A write built on a stale token fails with `CONFLICT`, so read the item again and retry with the new token. There is no option to restore the previous behavior. The tool descriptions state the same protocol, so an agent reading the schema follows it without being told.

### Change 733

Applies to: `emdash@0.37.0` (minor)  
Source: [#2926](https://github.com/emdash-cms/emdash/pull/2926)

Adds MCP tools for managing taxonomy definitions: `taxonomy_get`, `taxonomy_create`, `taxonomy_update`, and `taxonomy_delete`.

  These mirror the REST endpoints added in [#2431](https://github.com/emdash-cms/emdash/issues/2431), so MCP clients can now create taxonomies before adding terms instead of dropping out to a hand-rolled API call. `taxonomy_create` accepts `name`, `label`, `labelSingular`, `hierarchical`, `collections`, `locale`, and `translationOf`. When `translationOf` is used and `hierarchical` or `collections` are omitted, the new definition inherits them from the source taxonomy, fixing the defaulting trap described in [#2525](https://github.com/emdash-cms/emdash/issues/2525).

### Change 734

Applies to: `emdash@0.37.0` (minor)  
Source: [#2746](https://github.com/emdash-cms/emdash/pull/2746)

Adds `DirectPdsClient` for reading package profiles and releases with AT Protocol repository proofs, and updates experimental decentralized registry installs and updates to verify current signed records directly from the publisher's PDS.

  #### Aggregator record integrity

  Install and update reject aggregator-supplied profile or release metadata whose URI or CID does not match the publisher's signed records. The server returns `AGGREGATOR_RECORD_MISMATCH` before fetching the artifact or requesting consent.

  #### Publisher identity display

  The admin treats handle resolution as an advisory identity signal. It keeps the install button disabled while attempting to resolve the package DID back to a handle, then blocks installation when `resolveDidToHandle()` conclusively returns `"invalid"`. An indeterminate result caused by a network failure, unsupported DID method, or missing handle displays the publisher DID and does not block installation.

  Install and update trust the publisher DID and the signed repository proofs for the profile and release records. A handle is display metadata and is not an authorization or record-integrity input.

  #### Provenance and release policy

  The installer applies the signed profile's release policy, independently fetches and verifies supplied Sigstore/SLSA provenance, and binds moderation labels to the exact profile or release CID. Missing required provenance and any supplied provenance that is unavailable, malformed, mismatched, or unsupported block installation and updates. Artifact checksums, archive paths, bundle limits, manifest identity, and version use the same verification rules as the registry release tooling.

  The verification package also exports `inspectPackageReleaseRecords` for validating signed records and policy before artifact and provenance evidence is available.

  Registry install and update consent now show the exact verified profile and release CIDs, signed publisher policy, and provenance status. Install consent uses permissions and MCP tools read from the verified bundle rather than the aggregator's record copy.

  Install, update, and delegated-release verification require lowercase base32 multibase `sha2-256` multihashes for package artifacts and provenance documents. The plugin CLI already produces this format. The authenticated image-artifact proxy still accepts legacy bare hexadecimal SHA-256 checksums for display-only images.

### Change 735

Applies to: `emdash@0.37.0` (patch)  
Source: [#2895](https://github.com/emdash-cms/emdash/pull/2895)

Fixes admin “View published” and “Live View” links so translated entries include the locale prefix required by the site’s Astro i18n routing configuration.

### Change 736

Applies to: `emdash@0.37.0` (patch)  
Source: [#2876](https://github.com/emdash-cms/emdash/pull/2876)

Fixes the Archives widget so monthly and yearly lists include posts whose `publishedAt` value is a `Date` object instead of rendering an empty list.

### Change 737

Applies to: `emdash@0.37.0` (patch)  
Source: [#2783](https://github.com/emdash-cms/emdash/pull/2783)

Fixes publication workflows so callers can pass the approved `_rev` to publish, unpublish, or discard a draft and receive a `CONFLICT` response when the entry changed.

### Change 738

Applies to: `emdash@0.37.0` (patch)  
Source: [#2852](https://github.com/emdash-cms/emdash/pull/2852)

Fixes scheduled media-usage cleanup reading far more rows than its batch size on large sites. A cleanup run that had lost its lease scanned the whole occurrence table before returning nothing, so cron ticks could spike into the hundreds of thousands of rows read. Sites on Cloudflare D1 will see those spikes disappear.

### Change 739

Applies to: `emdash@0.37.0` (patch)  
Source: [#2885](https://github.com/emdash-cms/emdash/pull/2885)

Fixes byline profile pages having no way to render the byline's avatar ([#2613](https://github.com/emdash-cms/emdash/issues/2613)). `getByline`, `getBylineBySlug`, and the underlying single-row `BylineRepository` finders now resolve the avatar's media row in the same query, so `avatarStorageKey`, `avatarAlt`, `avatarBlurhash`, and `avatarDominantColor` are populated alongside `avatarMediaId`:

  ```astro
  ---
  import { getBylineBySlug } from "emdash";

  const byline = await getBylineBySlug(Astro.params.slug, {
  	locale: Astro.currentLocale,
  });
  const avatar = byline?.avatarStorageKey
  	? Astro.locals.emdash.getPublicMediaUrl(byline.avatarStorageKey)
  	: null;
  ---

  {avatar && <img src={avatar} alt={byline.avatarAlt ?? byline.displayName} />}
  ```

  Previously these fields were populated only when a byline was hydrated as a credit on a content entry, so a page keyed on the byline itself — `/authors/<slug>` and the like — held a bare media id with no public API to turn it into a URL. Nothing else changes: the lookup still costs one query (the avatar is a `LEFT JOIN`, not a second round trip), and `findMany` still skips the join, so byline list pages are unaffected.

### Change 740

Applies to: `emdash@0.37.0` (patch)  
Source: [#2886](https://github.com/emdash-cms/emdash/pull/2886)

Fixes unpublishing content resetting its publication date. Previously published drafts keep their date visible and editable in the admin, and republishing them without a date override reuses it.

### Change 741

Applies to: `emdash@0.37.0` (patch)  
Source: [#2931](https://github.com/emdash-cms/emdash/pull/2931)

Fixes the editor image settings panel overflowing at narrow widths and aligns its fields, help, and actions with the standard editor sidebar.

  Changing image alignment or text preserves the existing display size. Reset clears custom dimensions, constrained editor images retain their aspect ratio, floated images stay visible, and None and Center have distinct positions.

  Preserves image alignment through the exported Portable Text converters. Image settings offer None, Left, Center, and Right; existing imported Wide and Full values and public theme hooks are retained.

### Change 742

Applies to: `emdash@0.37.0` (patch)  
Source: [#2945](https://github.com/emdash-cms/emdash/pull/2945)

Chrome subsystems (site settings, menus, taxonomies and widget areas) now invalidate the Workers edge cache when mutated through the admin API, and public read helpers gained additive `*WithCacheHint` variants that return page-level cache hints. Stable invalidation tags are `emdash:settings`, `emdash:menu:<name>`, `emdash:taxonomy:<name>` and `emdash:widget-area:<name>`.

### Change 743

Applies to: `emdash@0.37.0` (patch)  
Source: [#2822](https://github.com/emdash-cms/emdash/pull/2822)

Fixes `getEmDashCollection()` and `getEmDashEntry()` returning SQLite-backed boolean fields as `0` or `1`. Boolean fields now return `true` or `false`, matching their generated TypeScript types, while integer fields retain numeric values.

### Change 744

Applies to: `emdash@0.37.0` (patch)  
Source: [#2936](https://github.com/emdash-cms/emdash/pull/2936)

Regenerate `emdash-env.d.ts` immediately when the schema changes during `astro dev`, so newly added fields and collections are available in types without reloading the dev server.

### Change 745

Applies to: `emdash@0.37.0` (patch)  
Source: [#2925](https://github.com/emdash-cms/emdash/pull/2925)

Fixes the OpenAPI document for content taxonomy terms so it matches the shipped route. The documented `PUT /_emdash/api/content/{collection}/{id}/terms` path has been removed; use `GET` or `POST /_emdash/api/content/{collection}/{id}/terms/{taxonomy}` instead. The `taxonomy` path parameter is required, and `POST` validates that every term id belongs to that taxonomy.

### Change 746

Applies to: `emdash@0.37.0` (patch)  
Source: [#2900](https://github.com/emdash-cms/emdash/pull/2900)

Fixes Cloudflare development servers failing during cold start with Astro 7.3.1 after Vite discovers `astro/logger/console` and invalidates prebundled server chunks.

### Change 747

Applies to: `emdash@0.37.0` (patch)  
Source: [#2921](https://github.com/emdash-cms/emdash/pull/2921)

Fixes the inline Portable Text editor failing to hydrate in development when visual editing is enabled. The editor's code-block extension loads lowlight, which default-imports a CommonJS highlight.js module. The Vite client optimizer now pre-bundles `lowlight`, `highlight.js`, and `highlight.js/lib/core` so the deep CJS import is wrapped with ESM interop before it reaches the browser.

### Change 748

Applies to: `emdash@0.37.0` (patch)  
Source: [#2910](https://github.com/emdash-cms/emdash/pull/2910)

Fixes media-usage cleanup reading the entire backlog on every run instead of only the rows it cleans, which made the scheduled cleanup task steadily more expensive as a site's backlog grew.

### Change 749

Applies to: `emdash@0.37.0` (patch)  
Source: [#1645](https://github.com/emdash-cms/emdash/pull/1645)

Fixes admin manifest field mapping so database-backed collections expose field IDs, widget hints, selected validation, SEO flags, and URL patterns with matching public types.

### Change 750

Applies to: `emdash@0.37.0` (patch)  
Source: [#2937](https://github.com/emdash-cms/emdash/pull/2937)

Fixes Cloudflare Workers requests hanging indefinitely after another request is cancelled while the object cache backend is loading. A timed-out request now bypasses the cache and loads the requested data directly, while later requests can initialize the cache again.

### Change 751

Applies to: `emdash@0.37.0` (patch)  
Source: [#2812](https://github.com/emdash-cms/emdash/pull/2812)

Adds an `includeCounts` option to `getTerm()`, matching `getTaxonomyTerms()`. Pass `includeCounts: false` to get a term's label, slug and children without its entry count, which skips the aggregate over the taxonomy's assignments. Counts are still included by default. The built-in category and tag archive pages, which render only the label, opt out.

### Change 752

Applies to: `emdash@0.37.0` (patch)  
Source: [#2745](https://github.com/emdash-cms/emdash/pull/2745)

Adds `PasskeyConfig.userVerification` so sites can require, prefer, or discourage passkey user verification. Existing callers keep the `preferred` behavior.

  Adds typed, versioned challenge contexts for registration and authentication. Declare a codec with `defineChallengeContext()`, bind data with `bindChallengeContext()` when generating options, and pass the codec with an `AtomicChallengeStore` to `verifyAuthenticationResponse()` or `verifyRegistrationResponse()` to recover the typed value after verification.

  Atomic challenge stores declare `readonly atomic: true`, so an unrelated `consume()` method on an existing challenge store cannot silently change its behavior. EmDash retains optional challenge context data in its database-backed challenge store.

  Authentication rejects assertions whose signature counter drops from a nonzero value to zero because the counter change can indicate a cloned authenticator.

### Change 753

Applies to: `emdash@0.37.0` (patch)  
Source: [#2699](https://github.com/emdash-cms/emdash/pull/2699)

Fixes plugin storage cursor pagination returning duplicate rows and skipping others whenever `query()` is called with `orderBy`. The cursor stepped through the `created_at` column while the results were sorted by the requested `data` field, so the two disagreed: paging newest-first re-returned page one and never reached older rows, and paging ascending broke too whenever the sort field did not happen to match insertion order. Pages now seek on the same expression they are sorted by, and `id` is appended as a tiebreaker so a page boundary cannot fall inside a group of equal sort values.

  Documents that omit the sorted field are also paged correctly now. A missing key extracts as NULL, which made every comparison against it UNKNOWN and dropped those rows from later pages. NULLs are given an explicit position in the sort — last when ascending, first when descending — so they land in the same place on SQLite and Postgres instead of following each dialect's own default, and they page through like any other value. If you relied on the previous per-dialect NULL placement for a collection whose documents omit an indexed field, the order of those rows changes.

  Paginating with a cursor while sorting several fields in different directions now throws `StorageQueryError` instead of silently returning wrong pages. Sort every field the same way, or read the collection without a cursor.

### Change 754

Applies to: `emdash@0.37.0` (patch)  
Source: [#2939](https://github.com/emdash-cms/emdash/pull/2939)

Fixes the admin rich-text editor replacing payload-less custom blocks with an `[Unknown block type: …]` paragraph during autosave. Custom blocks, existing block and span keys, supported marks, and link definitions survive editor round trips, and the editor does not save a synthetic trailing paragraph.

  Applications using the exported converters can pass `{ preserveIdentity: true }` to `portableTextToProsemirror()` and add `portableTextIdentityExtensions` to their TipTap schema for the same lossless behavior. The default conversion remains compatible with standard ProseMirror schemas.

### Change 755

Applies to: `emdash@0.37.0` (patch)  
Source: [#2830](https://github.com/emdash-cms/emdash/pull/2830)

Fixes image fields and Portable Text editors so they preserve direct image URLs and external provider identities, allowing selected images to continue rendering after saving or replacement.

### Change 756

Applies to: `emdash@0.37.0` (patch)  
Source: [#2935](https://github.com/emdash-cms/emdash/pull/2935)

Fixes PostgreSQL deployments crashing when an idle pooled connection fails. EmDash now logs the idle-client error without exposing connection credentials while node-postgres discards the failed client and keeps the pool available.

  The `postgres()` adapter's `pool` option also accepts `connectionTimeoutMillis` and `idleTimeoutMillis`. Set `connectionTimeoutMillis` to bound how long a request waits for a connection when PostgreSQL is unreachable. Both options remain unset by default, preserving node-postgres's existing timeout behavior.

### Change 757

Applies to: `emdash@0.37.0` (patch)  
Source: [#2858](https://github.com/emdash-cms/emdash/pull/2858)

Fixes sandboxed `content:beforeSave` hooks being unable to reject content creation or updates.

  Return a version 1 sandbox hook result with a `SAVE_REJECTED` error to stop the save and show the reason to the editor:

  ```ts
  return {
  	__emdashSandboxHookResult: true,
  	version: 1,
  	error: {
  		code: "SAVE_REJECTED",
  		reason: "Add a title before saving.",
  	},
  };
  ```

  The reason must contain 1–500 characters of plain text. Invalid error results and unexpected sandbox exceptions stop the save with a generic hook error instead of exposing internal details.

### Change 758

Applies to: `emdash@0.37.0` (patch)  
Source: [#2913](https://github.com/emdash-cms/emdash/pull/2913)

Fixes `content.schedule()` and content updates so offset dates are stored as canonical UTC ISO 8601 timestamps. Positive and negative offsets now publish at the represented instant instead of several hours late or early.

### Change 759

Applies to: `emdash@0.37.0` (patch)  
Source: [#2890](https://github.com/emdash-cms/emdash/pull/2890)

Fixes scheduled publishing so its recurring check no longer reads every content entry on each run. Sites running the scheduler on a frequent cron trigger, as the Cloudflare deployment guide recommends, previously saw database reads grow with the size of their content library rather than with the amount of scheduled work — a cost that is directly billable on D1 and was paid even when nothing was scheduled. Existing sites pick up the fix when migrations run on upgrade; no configuration or code changes are needed.

### Change 760

Applies to: `emdash@0.37.0` (patch)  
Source: [#2581](https://github.com/emdash-cms/emdash/pull/2581)

Fixes `PUT /_emdash/api/schema/collections/{slug}` so `titleField` and `dateField` are no longer silently dropped from the request body. Both fields are now validated, persisted, and returned in the collection response, restoring parity with `UpdateCollectionInput` and the in-process `SchemaRegistry` path.

### Change 761

Applies to: `emdash@0.37.0` (patch)  
Source: [#2891](https://github.com/emdash-cms/emdash/pull/2891)

Updates the content editor's Publish section so authors can distinguish the live version from draft changes and choose immediate or scheduled publishing from one contextual action menu.

  Publishing dates and schedules display in the browser's local time zone while stored timestamp values remain unchanged.

  Schedule and unschedule responses now return the current revision token so subsequent editor saves retain optimistic-concurrency protection.

### Change 762

Applies to: `emdash@0.37.0` (patch)  
Source: [#2884](https://github.com/emdash-cms/emdash/pull/2884)

Fixes the OpenAPI description for `GET /_emdash/api/taxonomies/{name}`, which said that omitting `locale` returns the lowest-locale definition. The endpoint returns the configured default locale's definition and only falls back to the lowest locale code when the default locale has none. Behavior is unchanged; only the generated API description was wrong.

### Change 763

Applies to: `emdash@0.37.0` (patch)  
Source: [#2875](https://github.com/emdash-cms/emdash/pull/2875)

Fixes Cloudflare D1 sites that could never finish migrating after migration 017 was interrupted. Every retry failed with `table "_emdash_authorization_codes" already exists`; the migration now skips the statements that already ran.

### Change 764

Applies to: `emdash@0.37.0` (patch)  
Source: [#2807](https://github.com/emdash-cms/emdash/pull/2807)

Fixes the admin Trash tab on multilingual sites, where it listed trashed entries from every locale regardless of the locale picker. Trash now follows the same locale filter as the All tab and shows a Locale column, so switching locales narrows the trash to that locale's entries.

  `GET /_emdash/api/content/{collection}/trash` accepts an optional `locale` query parameter to scope the listing, and each item in the response now carries `locale` and `translationGroup`. Omitting `locale` still returns every locale, so existing API callers are unaffected.

### Change 765

Applies to: `emdash@0.36.0` (minor)  
Source: [#2617](https://github.com/emdash-cms/emdash/pull/2617)

Adds `ContentSaveRejectedError` so a `content:beforeSave` hook can reject a save with a message for the editor. Throwing it from a trusted plugin makes the content API respond with a structured `SAVE_REJECTED` error (HTTP 422) that carries the message, and the admin shows it in the save and autosave toasts. Any other exception thrown by the hook still cancels the save, but now returns a generic `CONTENT_HOOK_ERROR` response instead of escaping as an unstructured 500 that could leak exception details. A plugin running in the sandbox cannot reject a save yet; the save proceeds as before, and the sandbox log states that a sandboxed plugin cannot cancel a save. Moving the plugin into `plugins: []` runs it in the host process, where rejection works. The generated OpenAPI document lists the 422 response on content create and update.

### Change 766

Applies to: `emdash@0.36.0` (minor)  
Source: [#2765](https://github.com/emdash-cms/emdash/pull/2765)

Updates plugin publishing to host package bundles, icons, banners, and screenshots as blobs on the publisher's Personal Data Server by default. Run `emdash-plugin publish` from the plugin directory; the CLI builds the bundle, checks the stored OAuth grant, uploads the artifacts, and writes CID-bound checksums into the release record.

  Existing scripts can keep externally hosted package bundles with `emdash-plugin publish --url <https-url>`. The CLI still downloads that URL to validate and hash the served bytes. Listing images are uploaded as publisher blobs on both paths.

  The experimental aggregator release envelope replaces `mirrors` with typed `artifactCaches`. The field is optional during rolling upgrades, and updated clients treat an omitted field as an empty cache list. A record-scoped cache descriptor supplies its service endpoint; clients derive `/r/{did}/{collection}/{rkey}/{recordCid}/{blobCid}` so cache admission is bound to the exact release revision.

  Install and update verify raw cache, PDS, and external fallback bytes against the signed checksum and blob metadata. The authenticated image proxy may serve a transformed record-scoped cache rendition; if that cache is unavailable, it falls back to checksum-verified PDS or external bytes. Listing images remain capped at 1 MiB.

  Sites must upgrade EmDash before installing a release whose package artifact is available only as a PDS blob. Older EmDash versions require an external package URL.

  #### What should I do?

  Remove `--artifact-base-url` from publish scripts and stop pre-uploading listing images. The CLI rejects the removed option with migration guidance. Replace any experimental `releaseView.mirrors` access with `releaseView.artifactCaches ?? []`. If an existing granular login reports `MISSING_BLOB_SCOPE`, run `emdash-plugin logout` and log in again to grant `blob:application/gzip` and `blob:image/*`.

### Change 767

Applies to: `emdash@0.36.0` (minor)  
Source: [#2582](https://github.com/emdash-cms/emdash/pull/2582)

Adds numbered page navigation and page-size controls to the local Media Library. Media list requests can opt into numbered pages with `page` and receive an exact `totalCount`; cursor pagination remains the default.

  `MediaLibrary` accepts controlled numbered pagination through `pagination`. Existing `hasMore` and `onLoadMore` props remain supported when `pagination` is omitted.

### Change 768

Applies to: `emdash@0.36.0` (minor)  
Source: [#2622](https://github.com/emdash-cms/emdash/pull/2622)

Adds Lua and Zig to code block language selectors in the admin and inline visual editors. Lua code is syntax highlighted, while Zig uses the existing plain-text fallback.

### Change 769

Applies to: `emdash@0.36.0` (minor)  
Source: [#2584](https://github.com/emdash-cms/emdash/pull/2584)

Adds flat media folders to the `emdash` REST and typed client APIs. Existing media remains in the
  Main library after upgrade, so sites do not need to migrate media assignments.

  - Includes database migration `072_media_folders`.

  Use `GET` or `POST /_emdash/api/media/folders` to list or create folders, and `PUT` or
  `DELETE /_emdash/api/media/folders/:id` to rename or delete them. Folder reads require
  `media:read`; folder writes require `media:edit_any`. Typed clients expose the corresponding
  `mediaFolderList`, `mediaFolderCreate`, `mediaFolderUpdate`, and `mediaFolderDelete` methods.

  Media list requests can filter by a folder ID or use `folderId=unfiled` for the Main library.
  Media updates and `mediaSetFolder` accept a folder ID, `null`, or `unfiled`. Authors can assign
  their own media, while editors can assign any media.

  Deleting a folder returns its media to the Main library without changing media IDs, storage keys,
  URLs, or usage records.

### Change 770

Applies to: `emdash@0.36.0` (minor)  
Source: [#2609](https://github.com/emdash-cms/emdash/pull/2609)

Adds an optional dark mode counterpart to image fields, so editors can pick a second image that the site shows in dark color schemes.

  Enable the slot per field with the `darkVariant` widget option (`"options": { "darkVariant": true }` in a seed file, or the **Dark mode variant** switch in the admin field editor). Editors then see **Add dark mode variant** below the selected image. The variant is stored inside the field value as `darkVariant`, in the same shape as the primary image.

  The `Image` component from `emdash/ui` renders both images when a variant is present and shows the matching one with CSS: a `dark` or `light` class on `<html>` pins the scheme, otherwise `prefers-color-scheme` decides. Both images share the primary image's alt text and loading attributes, and an `id` you pass lands on the primary image while the variant gets it with a `--dark` suffix. Without `priority`, the hidden one stays lazy and is not fetched until the scheme changes; with `priority`, both images download. Sites with another theme convention can override the `.emdash-image--light` and `.emdash-image--dark` selectors; the [Dark Mode guide](https://docs.emdashcms.com/guides/dark-mode/) shows the rules. Fields without the option, and values without a variant, render exactly as before.

### Change 771

Applies to: `emdash@0.36.0` (minor)  
Source: [#2480](https://github.com/emdash-cms/emdash/pull/2480)

`LiveSearch` now scopes its results to the locale of the page it is used on.

  **Behaviour change.** The component reads `Astro.currentLocale` and forwards it as the `locale` query parameter to `/_emdash/api/search` and `/_emdash/api/search/suggest`, which both already filtered on it. Until now the component never sent one, so a translated site got every entry back once per language — a French visitor searching from a French page saw each result twice, the second one opening its English page. Sites with `i18n` configured that relied on searching across every locale will see fewer results than before.

  Two ways to opt out: pass an explicit `locale` to search a different one, or `locale={null}` to search across every locale, which is the previous behaviour.

  ```astro
  <!-- results in the page's own locale (new default) -->
  <LiveSearch collections={["posts", "pages"]} />

  <!-- every locale, as before -->
  <LiveSearch collections={["posts", "pages"]} locale={null} />
  ```

  Sites without Astro's `i18n` configured are unaffected: `Astro.currentLocale` is `undefined` there, so no `locale` parameter is sent and the search still spans everything.

### Change 772

Applies to: `emdash@0.36.0` (minor)  
Source: [#2624](https://github.com/emdash-cms/emdash/pull/2624)

Adds focal points for local images so cover-cropped thumbnails, galleries, and image components keep the selected subject visible.

### Change 773

Applies to: `emdash@0.36.0` (minor)  
Source: [#2586](https://github.com/emdash-cms/emdash/pull/2586)

Adds flat-folder organization to the local Media Library. Editors can create, rename, and delete folders. Authors can organize their own local media, and editors can organize any local media, through Media Details or by dragging a media card or row onto a visible folder.

  Uploads continue to enter the Main library. Deleting a folder returns its media to the Main library without deleting files or changing their URLs.

### Change 774

Applies to: `emdash@0.36.0` (minor)  
Source: [#2538](https://github.com/emdash-cms/emdash/pull/2538)

Adds a media usage tracking setting. Tracking is enabled during initial setup. Existing sites enable it from Settings, keep the page open while EmDash scans existing content, and can return later to continue from saved progress.

### Change 775

Applies to: `emdash@0.36.0` (minor)  
Source: [#2106](https://github.com/emdash-cms/emdash/pull/2106)

Updates `sqlite()` and the EmDash CLI to use Node.js's built-in SQLite driver. Node.js deployments can install and run EmDash without compiling or downloading the `better-sqlite3` native add-on. Existing SQLite database files and `sqlite({ url })` configuration continue to work.

  This release requires Node.js 22.16 or later. Check the installed version with `node --version` and upgrade Node.js before updating EmDash if it reports an earlier release.

  Node.js 22 prints its standard `ExperimentalWarning: SQLite is an experimental feature` message when the SQLite adapter loads. Node.js 24 does not print this warning.

  If `better-sqlite3` is listed in the site's `package.json` only for EmDash, remove that dependency after updating.

### Change 776

Applies to: `emdash@0.36.0` (minor)  
Source: [#2647](https://github.com/emdash-cms/emdash/pull/2647)

Adds signed-label policy and listing-status support to the plugin registry client. Registry requests use the aggregator's required listing policy with an optional accepted-labeler declaration, and withdrawn releases are excluded from install and update results.

  The EmDash admin waits for a fresh listing-policy response before rendering registry metadata, uses the approved author name or publisher DID instead of a mutable handle, and does not request media for an unapproved release. Install, update, and media-proxy checks enforce listing withdrawal independently from the existing plugin-code and capability checks.

  Registry artifact downloads and proxied media connect only to the public IP addresses validated for each URL, preventing DNS changes between validation and connection from reaching private services.

### Change 777

Applies to: `emdash@0.36.0` (patch)  
Source: [#2683](https://github.com/emdash-cms/emdash/pull/2683)

Fixes AVIF images being rejected with "File type not allowed" on upload. `image/avif` is back in the default media allowlist alongside PNG, JPEG, GIF, and WebP, so editors can upload `.avif` files again from the media library and from image fields that use the default allowlist.

  The admin file picker now offers `.avif` files and renders their thumbnails, the built-in "Images" preset in a field's allowed-types editor includes AVIF, and `.avif` works as extension shorthand in a field's `allowedMimeTypes`.

  SVG stays excluded from the default allowlist.

### Change 778

Applies to: `emdash@0.36.0` (patch)  
Source: [#2606](https://github.com/emdash-cms/emdash/pull/2606)

Fixes code blocks in the admin and inline visual editors with syntax highlighting for supported languages and readable, borderless styling in light and dark appearances.

### Change 779

Applies to: `emdash@0.36.0` (patch)  
Source: [#2808](https://github.com/emdash-cms/emdash/pull/2808)

Fixes fresh Cloudflare projects failing to start `astro dev` with a missing `node_modules/.vite/deps_ssr` file when Vite discovers `astro/app/manifest` after startup.

### Change 780

Applies to: `emdash@0.36.0` (patch)  
Source: [#2599](https://github.com/emdash-cms/emdash/pull/2599)

Fixes code blocks in the admin and inline visual editors so Tab and Shift+Tab indent and outdent code instead of moving focus.

### Change 781

Applies to: `emdash@0.36.0` (patch)  
Source: [#2445](https://github.com/emdash-cms/emdash/pull/2445)

Adds a one-time, administrator-controlled process for enabling automatic media usage indexing in production.

### Change 782

Applies to: `emdash@0.36.0` (patch)  
Source: [#2538](https://github.com/emdash-cms/emdash/pull/2538)

Speeds up the initial scan when administrators turn on media usage tracking on Cloudflare Workers and Node.js.

### Change 783

Applies to: `emdash@0.36.0` (patch)  
Source: [#2814](https://github.com/emdash-cms/emdash/pull/2814)

Fixes reordering content types in the admin sidebar, which failed with a server error instead of saving the new order. Reordering fields within a content type was unaffected.

### Change 784

Applies to: `emdash@0.36.0` (patch)  
Source: [#2598](https://github.com/emdash-cms/emdash/pull/2598)

Fixes session-authenticated CMS comment submissions so they retain the user identity and honor automatic approval settings.

### Change 785

Applies to: `emdash@0.36.0` (patch)  
Source: [#2600](https://github.com/emdash-cms/emdash/pull/2600)

Fixes the Playground welcome dialog reappearing after it has been dismissed and the page is reloaded or Edit mode is toggled.

### Change 786

Applies to: `emdash@0.36.0` (patch)  
Source: [#2556](https://github.com/emdash-cms/emdash/pull/2556)

Fixes `emdash content create` and `content update` failing with "Cannot construct a Request with a Request object that has already been used" when the stored access token has expired. Requests carrying a body are now retried correctly after the token is refreshed.

### Change 787

Applies to: `emdash@0.36.0` (patch)  
Source: [#2470](https://github.com/emdash-cms/emdash/pull/2470)

Adds a coverage-aware Used in section to local media details.

### Change 788

Applies to: `emdash@0.36.0` (patch)  
Source: [#2816](https://github.com/emdash-cms/emdash/pull/2816)

Fixes plugin installation and activation times shifting by the server's local UTC offset when SQLite stores a zone-less timestamp.

### Change 789

Applies to: `emdash@0.36.0` (patch)  
Source: [#2603](https://github.com/emdash-cms/emdash/pull/2603)

Adds one-click copy actions to code-block controls in the admin and inline visual editors, and polishes the layout so controls stay usable on narrow screens and in right-to-left locales.

### Change 790

Applies to: `emdash@0.36.0` (patch)  
Source: [#2612](https://github.com/emdash-cms/emdash/pull/2612)

Fixes SQLite and D1 sites where an interrupted upgrade left the byline credits table staged as `_emdash_content_bylines_new`, so pages, feeds and the admin reported no entries although the content was intact. The next migration run restores the table and the stored credits.

### Change 791

Applies to: `emdash@0.36.0` (patch)  
Source: [#2472](https://github.com/emdash-cms/emdash/pull/2472)

Fixes seeded media references using a different ID from their media-library item and prepares Used in data for newly seeded development sites.

### Change 792

Applies to: `emdash@0.36.0` (patch)  
Source: [#2106](https://github.com/emdash-cms/emdash/pull/2106)

Fixes boolean query parameters on SQLite, including boolean equality filters in the plugin storage API.

## Agent skills

The updater ran:

```sh
npx --yes skills@1.7.0 add emdash-cms/skills -y
```

Use the refreshed `upgrading-emdash` skill for this work order. If the skills command reported a conflict or failure, resolve that before continuing.

## Core database migrations

Installed EmDash changed from `0.35.0` to `1.7.1`.

The target package adds these core migrations:

- `071_restore_content_bylines_table`
- `072_media_folders`
- `073_media_focal_point`
- `074_content_deleted_scheduled_index`
- `075_entry_edit_locks`
- `076_collection_nav_group`
- `077_plugin_storage_revisions`
- `078_menu_item_translation_groups`
- `079_datetime_normalization`
- `080_content_translation_locale_unique`
- `081_redirect_write_guards`
- `082_taxonomy_translation_locale_unique`
- `083_block_types`
- `084_site_transfer`
- `085_taxonomy_def_groups`
- `086_relations_structural`
- `087_reference_field_relations`
- `088_cron_oneshot_utc`
- `089_auto_seed_completion`
- `090_redirect_enable_loop_guard`
- `091_redirect_artifacts`
- `092_plugin_kv_options`
- `093_menu_item_orphans`
- `094_media_usage_file_url_reindex`
- `095_plugin_storage_unique_scope`
- `096_revision_kind_and_editors`
- `097_room_storage`
- `098_user_last_login`
- `099_editorial_comments`
- `100_options_prefix_index`

Do not apply migrations until the application changes compile and the target build has generated `.emdash/migrations.json`. Before starting or deploying the upgraded build, follow [Backups and recovery](https://docs.emdashcms.com/guides/backups/) to create a restorable database backup, back up media storage separately, and retain the `EMDASH_ENCRYPTION_KEY` rotation list. A JSON backup is not a recovery point. Apply migrations from the same build artifact that will be deployed.

Build the upgraded project and inspect the exact database target:

```sh
pnpm build
pnpm exec emdash migrate --status
```

After a human has reviewed the target and backup, apply pending migrations:

```sh
pnpm exec emdash migrate
```

The command shows the target and asks for confirmation. In a non-interactive shell, add `--expected-target-fingerprint` with the target fingerprint that the status command printed for the reviewed database.

Deploy the same build artifact with the project's deployment workflow, without rebuilding it. On Cloudflare Workers, run `wrangler deploy`.

Verify the deployed database against that artifact:

```sh
pnpm exec emdash migrate --check
```

Do not run migration `down()` functions or delete migration records to roll back. Restore the matching pre-migration database, media, keys, and application artifact together if recovery is required.

## Verification

1. Assess every release entry above and make the project changes it requires.
2. Run the project's format, tests, typecheck, and build commands.
3. Inspect the migration target and pending names before applying them.
4. Verify the public site, admin sign-in, content editing, media reads, and encrypted plugin settings after deployment.
