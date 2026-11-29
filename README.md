# Unraid CA Templates

Unraid templates for RayLabsHQ containers, kept in their own repository as Community Applications (CA) requires.

| Template | Image | Docs |
| --- | --- | --- |
| [`templates/gitea-mirror.xml`](templates/gitea-mirror.xml) | `ghcr.io/raylabshq/gitea-mirror` | [Gitea Mirror on Unraid](https://gitea-mirror.raylabs.io/use-cases/unraid-github-backup/) |

## Install Gitea Mirror

### From Community Applications

Once this repository is listed in CA, open the **Apps** tab, search for **Gitea Mirror**, pick the one from RayLabsHQ's repository and click **Install**.

Until then, the CA result is a community template maintained by masterwishx. It runs the same image and works, but it is not this template.

### Add the template by hand

Open the Unraid terminal and download the template into your user templates:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-Gitea-Mirror.xml \
  https://raw.githubusercontent.com/RayLabsHQ/Unraid-CA-Templates/main/templates/gitea-mirror.xml
```

Then go to **Docker**, **Add Container**, and choose **Gitea-Mirror** under **[ User templates ]** in the **Template** list.

The **Template repositories** setting found in older guides no longer does anything: current Unraid releases do not download templates from it.

### First run

1. Keep the defaults: port `4321` and App Data at `/mnt/user/appdata/gitea-mirror`. Leave the other fields empty and click **Apply**.
2. Open `http://<server-ip>:4321` and create the first account. It becomes the admin, and sign-up closes after it.
3. On the Configuration page, add your sources (GitHub, GitLab, Gitea, Forgejo or a git URL) and the Gitea or Forgejo you mirror into. If that Gitea runs on the same server, use `http://<server-ip>:3000`, not `localhost`: inside the container, `localhost` is the container itself.
4. Add `/mnt/user/appdata/gitea-mirror` to your appdata backup. It holds the database and the `.encryption_secret` file, and the tokens you saved can only be read with that file.

Set **Public URL** only when the app runs behind a reverse proxy or you use SSO. Opening it by the server's address works without it.

## Notes on the template

- **Runs as `nobody:users` (`--user=99:100`).** The image's own user is uid 1001, which cannot write to the appdata folder Unraid creates (owned by 99:100). Without the flag the container stops at once with `cannot create /app/data/.better_auth_secret: Permission denied`. With it, the files in appdata belong to `nobody:users` like the rest of your appdata.
- **Coming from the earlier version of this template**, which ran as uid 1001: Unraid never rewrites an installed template, so an existing container keeps working. If you install from this template onto that old appdata folder, run `chown -R 99:100 /mnt/user/appdata/gitea-mirror` first.
- **Custom CA certificates** is mounted read-only. Gitea Mirror 3.61.0 and earlier write `ca-bundle.crt` into that folder and stop at startup with `Read-only file system` when it holds `.crt` files; on those versions, set the access mode to read/write.
- **No token or sync settings in the template, on purpose.** Tokens saved in the web UI are encrypted in the database, while template values sit in plain text on the flash drive (`my-Gitea-Mirror.xml`). Connection variables such as `GITHUB_TOKEN` also overwrite what you change in the UI at every start. Every variable from the [environment variable reference](https://gitea-mirror.raylabs.io/docs/environment-variables/) still works if you add it to the template yourself.

## Submitting to Community Applications

For maintainers. Checked on 2026-11-29 against these posts by the CA maintainer:

- Docker FAQ, "How do I create my own Docker templates?", section "Publishing to CA": https://forums.unraid.net/topic/57181-docker-faq/
- CA Application Policies: https://forums.unraid.net/topic/87144-ca-application-policies-notes/
- Maintainer profiles (`ca_profile.xml`): https://forums.unraid.net/topic/38619-docker-template-xml-schema/page/3/#comment-919111

What CA asks for, and where this repository stands:

1. **A separate repository with the XML on `main` or `master`.** Done.
2. **Two-factor authentication** on the GitHub repository, with an acknowledgement in the submission. Turn it on for every account that can push here; the organization can require it for all members.
3. **A support thread on the Unraid forums.** Create it anywhere; a moderator moves it to the Docker Containers board. Then set `<Support>` in the template to the thread URL and add it to `ca_profile.xml` as `<Forum>`.
4. **Categories.** Done: `Backup:` and `Tools:Utilities`.
5. **The submission form**: https://form.asana.com/?k=qtIUrf5ydiXvXzPI57BiJw&d=714739274360802. Allow up to 48 hours, then check **Apps**, **Statistics**, **Repositories** (and **Template Errors** if the app does not show up).
6. **One app per image.** CA does not accept a new app for an image that is already listed, though moderators may replace the existing template. masterwishx's template already uses `ghcr.io/raylabshq/gitea-mirror`, so say in the form that this is the upstream project's template and ask for it to replace that one, ideally after talking to masterwishx.

After listing:

- CA reads changes to the XML every 2 hours. There is no need to tell anyone about updates.
- Do not rename or transfer this repository or the organization. The feed treats that as a possible takeover and removes the repository first.
- Do not add commands to run after `docker run` (`PostArgs` and the like). CA treats that as a security violation and blacklists the whole repository.
- Unraid substitutes `[IP]` and `[PORT:x]` only in `<WebUI>`. Variable values are passed to the container as written, so a default such as `http://[IP]:[PORT:4321]` reaches the app literally.
