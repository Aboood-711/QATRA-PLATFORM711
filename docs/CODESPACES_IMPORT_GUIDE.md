# Import the original QATRA archives using Codespaces (phone workflow)

## Important
- Work only on the `development` branch.
- The GitHub repository is public. Do not upload real `.env` files, production data, signing keys, API secrets, or private credentials.
- Upload only the three reviewed source ZIPs. Keep the original archives on your phone as backups.
- The archive named `QATRA_ADMIN_SYSTEM_V1_AUDITED.zip` contains both a Flutter admin app and the Django backend.

## 1. Open a cloud workspace
Open this URL while signed in to GitHub:
`https://github.com/codespaces/new?repo=Aboood-711%2FQATRA-PLATFORM711&ref=development`

Choose the `development` branch and create the Codespace. If GitHub asks for machine type, choose the smallest available machine that can run the editor. Codespaces usage may consume account quota/billing.

## 2. Upload the three ZIPs from your phone
In the Codespaces VS Code browser:
1. Open the Explorer (file icon).
2. Use the Explorer context menu and choose **Upload Files** (wording may vary).
3. Upload:
   - `QATRA_CUSTOMER_APP_V1.zip`
   - `QATRA_DRIVER_V1.zip`
   - `QATRA_ADMIN_SYSTEM_V1_AUDITED.zip`

Wait for all three uploads to finish. Do not upload them into a public repository by committing the ZIPs; they are temporary workspace inputs.

## 3. Extract into the planned monorepo layout
Open Terminal → New Terminal and run:

```bash
mkdir -p /tmp/qatra-source/customer /tmp/qatra-source/driver /tmp/qatra-source/admin
unzip -q QATRA_CUSTOMER_APP_V1.zip -d /tmp/qatra-source/customer
unzip -q QATRA_DRIVER_V1.zip -d /tmp/qatra-source/driver
unzip -q QATRA_ADMIN_SYSTEM_V1_AUDITED.zip -d /tmp/qatra-source/admin

mkdir -p apps
mv /tmp/qatra-source/customer/customer_app apps/customer_app
mv /tmp/qatra-source/driver/qatra_driver apps/driver
mv /tmp/qatra-source/admin/qatra_admin apps/admin_flutter
mv /tmp/qatra-source/admin/qatra_backend backend

# Remove generated Python bytecode/cache artifacts from the imported source.
find backend -type d -name __pycache__ -prune -exec rm -rf {} +
find backend -type f -name '*.pyc' -delete

# Remove temporary ZIP files from the workspace after extraction.
rm -f QATRA_CUSTOMER_APP_V1.zip QATRA_DRIVER_V1.zip QATRA_ADMIN_SYSTEM_V1_AUDITED.zip
```

## 4. Review before committing
Run:

```bash
git status --short
find apps backend -type f | sort | head -250
```

Check carefully that no real credentials, local databases, signing files, or production data appear in the staged changes. The repository's `.gitignore` should exclude `.env`, local databases, build output, `__pycache__`, and key files.

If clean, commit and push:

```bash
git add apps backend
git status --short
git commit -m "chore: import original Qatra customer driver and backend sources"
git push origin development
```

Do not use `git add .` until you have reviewed all untracked files.

## 5. After import
Run `flutter doctor -v`, then resolve dependencies and analyze each Flutter app. Validate Django in a Python virtual environment. Do not deploy or run migrations against production at this stage.

## If Upload Files is unavailable on mobile
Use the Codespaces terminal and its upload control if shown, or switch the browser to Desktop site. Do not paste ZIP contents into chat and do not create a public upload link.
