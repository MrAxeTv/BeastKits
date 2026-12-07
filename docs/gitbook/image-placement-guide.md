# Image Placement Guide

Use screenshots to show real configured behavior. Crop out unrelated chat, player coordinates, server addresses, and private plugin lists. Capture at the default GUI scale where names and lore remain readable.

## Required screenshots

| File | GitBook section | What the image must show |
| --- | --- | --- |
| images/beast-vault-main.png | Welcome and Menus | Full 54-slot Beast Vault with the cyan/violet frame and at least three kit cards |
| images/state-available.png | GUI Safety And Behavior | Green AVAILABLE card with claim and preview hints |
| images/state-cooldown.png | GUI Safety And Behavior | Gold RECHARGING card with a formatted cooldown |
| images/state-locked.png | GUI Safety And Behavior | Rose LOCKED card with a real denial reason |
| images/state-purchasable.png | Claims, Purchases, And Upgrades | Gold purchasable card with provider-aware price |
| images/state-overused.png | GUI Safety And Behavior | Violet usage-limit card |
| images/progression-category.png | Menus | 45-slot Progression category with working back navigation |
| images/trailblazer-preview.png | Kit Files | Preview showing rewards, level paging, and primary action |
| images/upgrade-success.png | Claims, Purchases, And Upgrades | Upgrade title, particle halo, and changed owned level |
| images/voucher-redeem.png | Effects And Vouchers | Signed voucher before use and successful redemption effect |
| images/admin-validation.png | Validation And Common Problems | A concise validation issue with file, path, severity, and suggestion |
| images/admin-exact-editor.png | Admin Commands | The 54-slot capture review with inventory destinations, an equipment item, one excluded item, and save/cancel controls |

## Capture rules

- Never manufacture a slot 0 example. Native positions are 1..Rows*9.
- Use a non-operator test account for available, locked, cooldown, and purchase states.
- Do not place secrets, connection strings, UUIDs, request ids, or database errors in screenshots.
- Use PNG for inventory screenshots.
- Add alt text describing the state, not merely “screenshot.”
- When a GUI changes, replace the image and re-check the matching instructions in this guide.
