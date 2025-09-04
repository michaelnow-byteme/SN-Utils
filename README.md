**SN Utils Browser Extension for ServiceNow.**
Allowed to contribute, not to republish the extension to the Chrome / FireFox / Any other Store or marketplace.
Also not allowed to use parts of the extension functionality or republish to other stores / markets as part of other services,
without prior consent of the author/owner: Arnoud Kooi.

Please open an issue to discuss new features, prior to starting development. 
PR's without prior consult may not be accepted.

## Recent Improvements

### `/list` Command Enhancement
- **Fixed non-admin access**: The `/list` slash command now works for all users, not just administrators
- **Improved reliability**: Added fallback mechanisms to extract table/sys_id information when `g_form` access is restricted
- **Better error handling**: Enhanced variable resolution with try-catch blocks and multiple data extraction methods

The `/list` command opens the current record in list view, filtered to show that specific record. Previously, this required admin privileges due to form access restrictions.

## Development & Testing

### Loading Extension for Development
1. Open Chrome → `chrome://extensions/`
2. Enable **Developer mode**
3. Click **"Load unpacked"**
4. Select the project root directory

### Building Distribution Packages
```bash
./publish.sh
```
Creates ZIP/XPI files in `publish/` directory for distribution:
- `snutils-chrome-base.zip` - Standard Chrome version
- `snutils-firefox-base.xpi` - Firefox version
- Additional variants for on-premise and other browsers

**FAQ**
Question: Can I use SN Utils on non service-now.com domains?
Answer: For Chrome, download the [OnPrem](https://chrome.google.com/webstore/detail/sn-utils-onprem/lfabkiipmidkmhplochgpbaeekjjfbch) version from the webstore.
Check [arnoudkooi.com](https://www.arnoudkooi.com/) for all available versions.
