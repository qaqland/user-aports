# user-aports

Personal Alpine `APKBUILD`s in `user/<pkgname>/`.

```sh
doas apk add alpine-sdk abuild-rootbld  # alpine-sdk pulls in abuild, build-base, git
doas addgroup "$USER" abuild
abuild-keygen -a -i                     # -i uses doas itself to install the pubkey
doas setup-apkcache /var/cache/apk      # optional: enable the apk cache
# log out and back in for the group change to take effect
```

Workflow cheat sheet: [docs/abuild.md](docs/abuild.md).
