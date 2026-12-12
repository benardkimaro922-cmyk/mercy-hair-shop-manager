MERCY HAIR SHOP MANAGER
========================

Included files
- index.html: complete application (interface, logic, charts, local storage, PIN and backup/restore)
- manifest.json: PWA installation details
- sw.js: offline service worker cache
- icon.svg: app icon

Publish free with GitHub Pages
1. On a computer, extract this ZIP.
2. Sign in or create a free account at https://github.com.
3. Create a new public repository named mercy-hair-shop-manager.
4. Upload the four files above to the repository root (not inside another folder).
5. Open repository Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch.
7. Select branch main and folder /(root), then Save.
8. Wait for GitHub Pages to publish. Open the Pages URL it shows. The app requires HTTPS to install as a PWA.

Install on Android
1. Open the published HTTPS address in Chrome on Android.
2. Wait for the page to load once while online.
3. Tap Chrome menu (three dots) > Install app or Add to Home screen.
4. Confirm Install. Open MERCY HAIR SHOP MANAGER from the home screen.
5. On first launch create a 4-8 digit PIN.

Important data notes
- Records are stored in the browser storage on that phone. They do not automatically sync to another phone.
- Use Settings > Download backup regularly. Keep backup files in Google Drive or another safe place.
- To move to a new phone, open the app there and use Settings > Restore backup.
- Do not clear Chrome site data or uninstall/reset the browser before exporting a backup.
- The PIN is a convenience lock, not bank-grade encryption. Anyone with access to the phone/browser storage may be able to access locally stored records.
- Offline mode works after the app has been opened once online and the service worker has cached its files.
- The app's reported profit is sales minus recorded expenses. For accurate net profit, record relevant costs such as stock purchases and rent as expenses.
- Product stock is reduced automatically when a product sale is saved. To restock, edit the product quantity in Inventory.
