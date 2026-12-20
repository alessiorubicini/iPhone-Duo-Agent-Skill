# Maintenance: iPhone Duo SDK Refresh

The executable maintenance skill is [`update-iphone-duo-apis/SKILL.md`](update-iphone-duo-apis/SKILL.md). Its scan manifest is [`update-iphone-duo-apis/references/scan-manifest.md`](update-iphone-duo-apis/references/scan-manifest.md).

Invoke it after Apple ships a new iOS/Xcode release or revises iPhone Duo documentation:

```text
Use $update-iphone-duo-apis to verify iPhone Duo changes in the new SDK and refresh the skill references.
```

The workflow requires network access to official Apple sources and the new Xcode for interface comparison and compilation.
