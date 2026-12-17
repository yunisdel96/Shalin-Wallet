# Independent Wallet Rebuild — development starter

Clean-room implementation based on observable features and API route strings recovered from the uploaded Android package. It is NOT the original Dart source and does not claim to reproduce proprietary server logic.

## Included
- Flutter Android client: Arabic RTL login/OTP, wallet dashboard, transactions, P2P transfer.
- FastAPI development backend: OTP demo, JWT bearer auth, wallet, transactions, P2P transfers.
- Transfer checks: positive amount, recipient existence, self-transfer rejection, available balance, daily cap, idempotency key, SQL transaction and paired debit/credit ledger rows.
- Extracted route inventory and architecture notes.

## Run backend
```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
OTP appears in backend console in development mode. Open `/docs` for API docs.

## Run mobile
Install Flutter SDK, then `cd mobile && flutter pub get && flutter run`.
Android emulator API default: `http://10.0.2.2:8000`. For a physical phone set `--dart-define=API_BASE_URL=http://YOUR_LAN_IP:8000`.

## Critical limitations
The archive contains compiled Flutter AOT (`libapp.so`), Android resources and decompiled native components. It does not contain original Dart source, server source, database schema or production credentials. Route names alone cannot reveal server-side algorithms. This backend is a development reference, not production financial software. Do not connect it to the original production service or use its branding/keys/customer data without authorization. Replace demo OTP, SQLite and demo JWT secret before deployment. Production use requires PostgreSQL row locking, double-entry accounting, reconciliation, TLS, managed secrets, rate limits, audit trails, KYC/AML and independent security review.

## Build Android APK with GitHub Actions
See `GITHUB_BUILD_GUIDE_AR.md`. The workflow is `.github/workflows/android-apk.yml`; it builds from `mobile/` and requires the repository Actions variable `API_BASE_URL` to be an HTTPS URL for your own deployed backend.
