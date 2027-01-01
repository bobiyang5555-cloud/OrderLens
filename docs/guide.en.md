# OrderLens user guide · v0.3.0

[Home](../README.md) · [简体中文](guide.zh-CN.md)

**Windows only. Requires Windows 11 x64.** Free for personal and internal business use. Resale, redistribution and third-party hosting require separate permission. Read the [software license](../OrderLens-Free-License.en.md) before installing or importing. Verify orders before saving.

## Requirements

- Windows 11 x64, a recent Edge or Chrome browser and the Windows Simplified Chinese OCR feature.
- A private n8n instance with Data Tables on [this PC](http://127.0.0.1:5678/). Persist the n8n volume if you use Docker. The desktop app uses fixed loopback addresses and cannot connect directly to n8n Cloud.
- Use a dedicated project, one seller per table and one writer at a time. The desktop app does not bundle n8n. It requires no additional Python, Node.js or FFmpeg installation.

## Download and verify

Download `OrderLens-Windows-x64-0.3.0.zip` and `SHA256SUMS.txt` from the same release. Open PowerShell in your download folder.

```powershell
Get-FileHash -Algorithm SHA256 .\OrderLens-Windows-x64-0.3.0.zip
```

Compare the result to the corresponding entry in the checksum file. Stop if they differ. The client is unsigned. A matching checksum only verifies file consistency. If your device blocks the app, contact your administrator and keep protections enabled.

## First connection

1. Extract the full ZIP. Start n8n, then open `OrderLens.exe`. Keep its console open. Go to the [local dashboard](http://127.0.0.1:8793/) if it does not open automatically. Select **English** next to the logo. The browser remembers your choice.
2. Create a blank workflow in n8n and select **Import JSON** in the actions menu. Choose the extracted `OrderLens.json`. If you already imported this template, open that workflow instead of registering the same webhook twice.
3. Open **Receive OrderLens requests**. Choose **Create new credential** under Header Auth even if another credential is already selected. In **Connection setup**, use **Copy header name** for the **Name** field (`X-OrderLens-Key`), then **Copy local key** for **Value**. Save the credential and clear the clipboard. Never share the key.
4. Use the arrow next to Execute workflow and choose **From Set up and test**. Run it to create or reuse `OrderLensFreeSales03`. Expect two completed orders totaling ¥257.67, one duplicate and two review alerts. The sample does not write to your table.
5. Click **Publish** to activate the local workflow. On the dashboard, select **Check and run sample**. This second test runs the Windows OCR engine on a different sample. Expect three orders totaling ¥525.40 and three repeated observations removed. The table stays unchanged.

## Import a batch

1. In Jihuanshe, open the sold orders list (我卖出的). Keep the order ID, time, status and payment visible. For recordings, scroll slowly and pause for a second at the start and end.
2. Drop files into **Import orders** or click to browse. Select either 1–20 PNG, JPEG or WebP screenshots (up to 80 slices after splitting long images) or one portrait MP4 or MOV up to 3 minutes and 150 MB. H.264 MP4 is recommended.
3. Select **Scan and review**. Keep this tab visible. The browser samples about six frames per second. About half are scanned at two sizes. Uncertain results trigger extra checks of nearby frames. Processing time varies by PC.
4. Check yellow rows and decimal points first. Click a timestamp to compare against the source. Gaps of about 1.5 seconds without valid orders trigger a warning. Isolated variants are excluded from the batch. If one is a separate order, submit its screenshot. Check your total even when no warning appears.
5. Tick verified orders and select **Save reviewed orders**. **Select unflagged orders** skips flagged video rows. Matching repeats are skipped. Changes to a saved amount or status require confirmation. Refresh before retrying an interrupted save. Unsaved reviews are lost on reload or close.

## History and backup

The month selector uses transaction dates. Average order value divides completed payments by the completed order count. Hover, tap or focus a bar for the daily amount. Only days with completed orders appear.

The status filter affects only the table and CSV. CSV labels follow the selected language. The `ID:` prefix protects long order numbers from spreadsheet rounding. The client does not restore history from CSV. Back up your n8n volume and credentials separately before upgrades.

Press Ctrl+C in the client console to stop the dashboard. Your saved orders remain in n8n. Restart both services to view them again.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Dashboard unavailable | Keep the console open, check port 8793 and open the local dashboard manually. |
| Connection failure or 404 | Check port 5678, the published workflow and `/webhook/orderlens-03`. |
| 401 or 403 | Verify the header name and key on your dedicated credential. Save and republish. |
| Waiting for a trigger | Stop waiting and choose From Set up and test. |
| Missing table or 500 | Run setup in the project that owns the table. Check the execution result. |
| Video cannot play | Keep the tab visible. Convert to H.264 MP4 or try screenshots. |
| OCR unavailable in English mode | Install Windows Simplified Chinese OCR. Switching languages only changes the interface and CSV. |

Use a trusted PC. Keep the dashboard and webhook private. Local n8n receives selected text, positions and reviewed order fields. Protect recordings, CSV files and backups.
