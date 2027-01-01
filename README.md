# OrderLens Free · v0.3.0

By Nikki Yang · [Download the Windows ZIP](https://github.com/bobiyang5555-cloud/OrderLens/releases/download/v0.3.0/OrderLens-Windows-x64-0.3.0.zip) · [Release notes and checksums](https://github.com/bobiyang5555-cloud/OrderLens/releases/tag/v0.3.0)

[简体中文](README.zh-CN.md) · [English user guide](docs/guide.en.md) · [中文使用指南](docs/guide.zh-CN.md)

**Windows only. Requires Windows 11 x64.** Free for personal and internal business use. Resale, redistribution and third-party hosting require separate permission. Read the [software license](OrderLens-Free-License.en.md) before installing or importing. Verify orders before saving.

Turn a scrolling **Jihuanshe** sales list into an order history you can filter by month. Record the list on your phone, open it on your Windows PC, and review what Windows OCR found before saving anything.

![Illustration of the sales chart, import panel and order history with fictional data](docs/dashboard.svg)

**Windows 11 x64** · Local n8n · Chinese and English interface · No paid OCR API

## Try it with three sample orders

1. In **Releases**, open the **0.3.0** release and download `OrderLens-Windows-x64-0.3.0.zip` from **Assets**. The source archives do not contain the desktop app.
2. Extract the ZIP, start your own local n8n instance and open `OrderLens.exe`. Choose **English** at the top of the dashboard.
3. Follow the [connection guide](docs/guide.en.md#first-connection) to import [OrderLens.json](OrderLens.json) once and create your own credential.
4. Click **Check and run sample**. Expect **3 orders totaling ¥525.40** after three repeat observations are removed. The sample leaves your order history untouched.

## From video to ledger

| Step | What happens |
| --- | --- |
| Import | Select up to 20 screenshots or a single portrait recording. The browser samples frames in sequence. |
| Check | Windows reads the Chinese text. n8n checks order IDs, times, amounts and statuses. Open a timestamp to inspect its source. |
| Save | Select verified rows. Matching repeats are skipped. Changes to a stored amount or status require confirmation. |
| Reconcile | Compare completed payments by day, filter orders by month and status, or export the filtered rows as CSV. |

## Where your data goes

The desktop app passes selected OCR text and positions to your local workflow. It does not send the video or screenshots to n8n. The workflow keeps reviewed orders in `OrderLensFreeSales03`. Your n8n volume and any exported CSV files need their own backups.

The workflow accepts structured OCR JSON. The companion app provides the upload screen, local OCR and visual review. The interface language does not change what the OCR recognizes.

## Supported orders

One Jihuanshe seller, one writer and CNY payments. No marketplace login, background sync or profit calculation. Keep the tab visible during video processing. Check large amounts, missing intervals and flagged records against the source.

The Windows executable is unsigned. Verify the checksum before opening it. [Requirements, verification and troubleshooting](docs/guide.en.md)
