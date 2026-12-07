# Selenium functional tests

Black-box tests that drive a real Chrome browser against the running site. They are not part of `npm run test:run` and don't run in CI, so run them yourself before your PR.

## Setup (once)

```
pip install -r Testing/selenium/requirements.txt
```

You don't need to download ChromeDriver yourself. Selenium 4 finds the version that matches your Chrome.

## Run all tests

All the tests need two runs: one against the normal site, and one for sign up, which needs a mock server.

### Run 1: everything except sign up

Terminal 1:

```powershell
npm run dev
```

Terminal 2:

```powershell
$env:TEST_CUSTOMER_EMAIL = 'customer@example.com'; $env:TEST_CUSTOMER_PASSWORD = '...'
$env:TEST_ADMIN_EMAIL = 'admin@example.com'; $env:TEST_ADMIN_PASSWORD = '...'
python -m pytest Testing/selenium -v --ignore=Testing/selenium/test_sign_up.py
```

### Run 2: sign up

**Why a second run?** The sign up tests fill in the Create Account form. Against the normal site, that would create a real account in Supabase and send a real confirmation email every time. To avoid that, these tests run against a version of the site that uses a fake Supabase (`mockSupabaseClient.js`), which only pretends to create the account. That version needs its own server, so it can't run in the same pass as everything else.

If you run `test_sign_up.py` against the normal server by mistake, it stops with "The SCRUM-228 mock is not active" before typing anything. That's why Run 1 leaves it out with `--ignore`.

Stop the first server (Ctrl+C), then in terminal 1:

```powershell
npm run dev -- --config Testing/selenium/vite.config.js --host 127.0.0.1 --port 5173 --strictPort
```

- `--config Testing/selenium/vite.config.js` starts the site with the fake Supabase in place of the real one.
- `--strictPort` stops with an error if port 5173 is still in use, which is why the Run 1 server has to be stopped first.

Terminal 2 (`BASE_URL` points the tests at the mock server, and is cleared afterwards so later runs use the normal default):

```powershell
$env:BASE_URL = 'http://127.0.0.1:5173'
python -m pytest Testing/selenium/test_sign_up.py -v
Remove-Item Env:BASE_URL
```

### Run one file

```powershell
python -m pytest Testing/selenium/test_sign_in.py -v
```

To run without opening a browser window, set `$env:HEADLESS = '1'` first.

## Environment variables

Set these in terminal 2 before running pytest. They only last until you close that terminal.

### Test accounts

Tests that need an account are **skipped** if it isn't set.

| Variable | What to put |
|---|---|
| `TEST_CUSTOMER_EMAIL` | Email of a real customer account |
| `TEST_CUSTOMER_PASSWORD` | Password of that customer account |
| `TEST_ADMIN_EMAIL` | Email of a real admin account (`is_admin = true` in `profiles`) |
| `TEST_ADMIN_PASSWORD` | Password of that admin account |

Which test files use them:

| Test file | Customer | Admin |
|---|:---:|:---:|
| `test_sign_in.py` | ✓ | |
| `test_customer_portal.py` | ✓ | |
| `test_settings_page.py` | ✓ | |
| `test_admin_dashboard.py` | | ✓ |
| `test_service_photos.py` | | ✓ |
| `test_admin_sign_in.py` | ✓ | ✓ |
| `test_header.py` | ✓ | ✓ |
| `test_footer.py` | ✓ | ✓ |
| `test_mobile_view.py` | ✓ | ✓ |
| `test_security.py` | ✓ | ✓ |

### Settings

| Variable | Default | What it does |
|---|---|---|
| `BASE_URL` | `http://localhost:5173` | The site address the tests open |
| `HEADLESS` | off | Set to `1` to run Chrome without opening a window |

### Opt-in tests that change real data

These tests are **off** unless you set the variable. Leave them unset for a normal run.

| Variable | Turns on | Clean up |
|---|---|---|
| `RUN_QUOTE_SAVE_TESTS=1` | Address verification tests that save real quotes | **Always:** delete the `Selenium Test 239` rows from `quotes` |
| `RUN_SERVICE_WRITE_TESTS=1` | Edit Services test that adds, edits and deletes a real service | **Only if it stops early:** delete `Selenium Test 253` rows from `services` and their photos from `service-images` |
| `ALLOW_DATA_CHANGES=1` + `TEST_QUOTE_NAME` | Admin quote lifecycle test (see [below](#the-lifecycle-test-changes-real-data)) | None, the quote ends back in Manage Quotes |

To turn one off again: `Remove-Item Env:RUN_SERVICE_WRITE_TESTS` (use the variable's name).

---

## Admin Dashboard tests (SCRUM-230)

`test_admin_dashboard.py` signs in as the test admin and checks the dashboard in a real browser:

| Test | What it checks | Saves data? |
|---|---|---|
| Every box loads without errors | All six boxes appear and no "Unable to load" error shows (real RLS lets the admin read) | No |
| Reviews popup opens and closes | View Review Table shows the groups and × closes it | No |
| Search with no match empties every box | Search filters all four lists, and Hide Search restores it | No |
| Time category shows a time picker | Scrum 219 search field | No |
| Decline without a reason is blocked | Validation message, then Cancel | No |
| Accept, then Cancel, keeps the quote | The confirm popup closes and the quote stays pending | No |
| Cancel appointment without a reason is blocked | Validation message, then Keep Appointment | No |
| Update with no changes is blocked | "No changes to save" message, then Cancel | No |
| Quote lifecycle | Accept, then cancel with a reason, then Move to Manage Quotes | **Yes (opt-in)** |

Tests that need a pending quote or an appointment skip themselves when the database has none.

### The lifecycle test (changes real data)

1. On the site, submit a quote with **your own email** and a unique name, for example `Selenium Test 230`.
2. Run with the extra variables:

```powershell
$env:ALLOW_DATA_CHANGES = '1'; $env:TEST_QUOTE_NAME = 'Selenium Test 230'
python -m pytest Testing/selenium/test_admin_dashboard.py -v
Remove-Item Env:ALLOW_DATA_CHANGES
```

It ends with the quote back in Manage Quotes, so you can run it again. Each run sends real emails: the quote-accepted email to you, and the cancellation email to you **and to the business admin address**.

---

## Security tests

`test_security.py` holds the security checks that need a real browser. The raw-HTTP attack suite is in [`Testing/securityTest/`](../securityTest/README.md).

| Test | What it checks | Saves data? |
|---|---|---|
| Script in a quote does not run | A quote full of `<script>` / `onerror` payloads shows as plain text on the admin dashboard and nothing runs | One `SELTEST-` quote, deleted afterwards |
| Script in the URL does not run | Payloads in the path, query string and `#` part of five pages | No |
| Demo flag does not open the dashboard | A visitor setting `prasad-admin-demo-access` in localStorage is still sent to sign in | No |
| Customer cannot fake admin | A customer who edits their saved session to claim admin is still denied `/admin` | No |
| Back button after sign out | The session is removed from the browser and Back never shows the dashboard | No |
| Site cannot be framed | Another page that puts the **deployed** site (`SITE_URL`, default `https://prasadscleaning.com`) in an iframe gets a blocked frame | No |

This file also reads the test accounts and Supabase keys from the project's `.env`, so they don't have to be set in the shell. If the run stops before cleanup, delete any `SELTEST-` rows from `quotes`.

---

## Sign up tests (SCRUM-228)

`test_sign_up.py` uses the in-memory Supabase mock in `Testing/selenium/mockSupabaseClient.js`. It checks a valid registration, form validation, and a registration-service error without creating real accounts or sending confirmation emails.

These tests must use the local mock server ([Run 2](#run-2-sign-up) above). Do not point them at the deployed site or a real Supabase project. Against the normal `npm run dev` server they fail on purpose with "The SCRUM-228 mock is not active", before entering any data.

On macOS or Linux:

```bash
BASE_URL=http://127.0.0.1:5173 HEADLESS=1 python3 -m pytest Testing/selenium/test_sign_up.py -v
```
