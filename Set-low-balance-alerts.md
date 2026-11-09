<!-- Generated from src/docs by scripts/build-wiki.py. Edit the source, not this page. -->

# Set low-balance alerts

Registrations, renewals and transfers fail when your Gateway SRS account runs out of credit. Low-funds alerts email your WHMCS administrators before that happens, so you can top up in time.

The module watches your **available credit**: your account balance plus any credit facility. All amounts are in **USD**.

## What you need

- The [Gateway SRS Manager addon](Enable-the-Gateway-SRS-Manager-addon) activated, so you can see the balance and run checks.
- The WHMCS **daily cron** running. Balances are checked once a day.
- At least one administrator with **system emails** turned on (**Configuration → System Settings → Manage Admin Users → Edit → System Emails**). The alerts go to these administrators. Customers never see them.

## 1. Choose your thresholds

Pick two amounts of available credit:

| Threshold | What happens at or below it | Example |
| --- | --- | --- |
| **Low available credit** | A warning email and an amber banner in the WHMCS admin area | USD 1000 |
| **Critical available credit** | An urgent email and a red banner | USD 100 |

The low threshold must be higher than the critical one. A good rule of thumb: set **low** to about a week of your normal spend, and **critical** to a day or two of it.

## 2. Turn on alerts

1. Go to **Configuration → System Settings → Domain Registrars**.
2. Click **Configure** next to **Gateway SRS**.
3. Tick **Low-funds alerts**.
4. Enter **Low available credit** and **Critical available credit** in USD, as plain numbers such as `1000` and `100`.
5. Click **Save Changes**.

If the low amount isn't higher than the critical amount, WHMCS won't save and shows *The low-funds threshold must be greater than the critical threshold.*

## 3. Check the balance

1. Go to **Addons → Gateway SRS Manager**.
2. Click **Check now**.
3. The **Gateway SRS account balance** panel shows available credit, account balance, credit limit and the time of the last check. Its message tells you whether credit is above your thresholds, low or critical.

## What the alerts look like

- **Low:** an email with the subject *Gateway SRS funds: low*, plus an amber **Gateway SRS funds** banner on admin pages.
- **Critical:** an email with the subject *URGENT: Gateway SRS funds: critical*, plus a red banner.
- **Recovered:** once available credit rises back above the low threshold, administrators get one recovery email and the banner disappears.

Each level is emailed **once per incident**, not every day. If the balance drops from low to critical, you get the urgent email as well. After a recovery, the next drop starts a new incident. If you change the thresholds, the alert history starts again with the new amounts.

## Good to know

- With alerts turned off, the balance is still shown in the manager. Only the emails and banners stop.
- If a balance check fails, the manager keeps showing the last successful values with a warning. It doesn't treat a failed check as a zero balance and doesn't send a false recovery email.
- A balance more than two days old is marked out of date. This usually means the daily cron isn't running.
- If your account ever reports a currency other than USD, the manager shows a configuration alert instead of comparing amounts. Contact Gateway SRS support if you see it.
- These alerts are separate from any balance notifications set up in the Gateway SRS portal.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| "Balance has not been checked. Use Check now or wait for the daily cron." | Click **Check now** in the manager. |
| "This balance is out of date. Run Check now and verify the daily cron." | Make sure the WHMCS cron runs daily (**Configuration → System Settings → Automation Settings**). |
| "The balance check failed…" | The portal couldn't be reached, or your API user can't read billing balances. Check that the API user has billing permissions in the Gateway SRS portal. |
| No alert emails arrive | Check that an administrator has **System Emails** turned on, and that WHMCS can send email. |
