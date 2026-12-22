# CII Release Registry

[The dashboard](docs/index.html) and every client read [the same version file](docs/version.json). Add tools and publish versions by editing `docs/version.json` on GitHub. The dashboard is read-only. It can search by name or ID and copy the endpoint or a tool ID.

## Publish with GitHub Pages

1. [Create a repository](https://github.com/new) under your GitHub account. Name it `release-registry`. For GitHub Free, choose **Public**. Leave **Add README** off because this package already contains one. Everything you publish here should be suitable for public access.
2. Extract the ZIP. On the empty repository page, click **uploading an existing file**. For an initialized repository, choose **Add file → Upload files**.
3. Drag the **docs folder** and **README.md** together onto the page. Check for the paths `docs/index.html`, `docs/version.json` and `README.md`. Commit the upload to `main`. Avoid an extra enclosing directory.
4. Open **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, then select **main** and **/docs**. Click **Save**. If your branch has another name, select the one containing these files.
5. Check the deployment in **Actions**. Once it succeeds, go to **Settings → Pages → Visit site**. Use **View JSON** to inspect the response and **Copy JSON URL** to get the address for your clients. Publication can take up to 10 minutes.

| Resource | Example default address |
| --- | --- |
| Dashboard | `https://USERNAME.github.io/release-registry/` |
| Client endpoint | `https://USERNAME.github.io/release-registry/version.json` |

The published site starts inside `docs`, so the public address omits that folder. A custom domain or different repo name changes the address. Use the URL copied from the deployed page.

## Publish a new version or tool

Open `docs/version.json` in the repository and click the pencil icon. Edit the right entry, then choose **Commit changes**. Once the change reaches the publishing branch, Pages redeploys automatically. Verify the response with **View JSON** before announcing the release.

- For desktop releases, change `latest_version` to the version you are distributing.
- For Android releases, set both `latest_version` and the integer `version_code` from the same build.
- If you have a public download, set `download_url` to its HTTPS address. Leave it empty otherwise. Never publish credentials, tokens or private access links.
- To add a tool, insert a comma after the last entry in `tools` and add a new property like the one below. Use a unique, permanent ID, then change the example values. Keep the enclosing braces for `tools` and the root object. No HTML changes are needed.

```json
"another-tool": {
  "name": "Another Tool",
  "latest_version": "1.0.0",
  "download_url": "",
  "message": "An update is available."
}
```

## Client response

Send an HTTP GET to the JSON URL without parameters, credentials or a request body. On success, HTTP 200 returns [the complete JSON document](docs/version.json). Read the entry by exact ID. The following lookups apply to the included tools.

| Client | Version lookup | Value in the initial release |
| --- | --- | --- |
| CII-OPS-SM1 | `tools["cii-ops-sm1"].latest_version` | `"3.4.5"` |
| Reelgaleo Desktop | `tools["reelgaleo-desktop"].latest_version` | `"3.4.0"` |
| Reelgaleo Companion | `tools["reelgaleo-companion"].latest_version` | `"2.4.0"` |
| Companion Android build | `tools["reelgaleo-companion"].version_code` | `45` |

| Field | Type | How to use it |
| --- | --- | --- |
| `schema` | integer | Expect 1. This describes the format of the registry. |
| `tools` | object | A map from case-sensitive ID to tool metadata. |
| `tools[id].name` | string | Display name. You can rename it without changing the ID. |
| `tools[id].latest_version` | string | Use three numeric parts, such as `1.10.0`, without a leading v. |
| `tools[id].version_code` | positive integer, optional | For Android, compare against the installed version code. |
| `tools[id].download_url` | string | Use an HTTPS URL or an empty string. Hide the download action when empty. |
| `tools[id].message` | string | Display as plain text when an update is available. May be empty. |

Compare desktop versions numerically, one part at a time. For example, `1.10.0` is newer than `1.9.9`. Prompt only if the published version is higher than the installed one. The client decides whether updating is mandatory. If the check times out, the JSON is invalid, the schema is unknown or the ID is missing, report that the check is unavailable and allow a retry.

### Test the deployed endpoint in Windows PowerShell

Paste your copied JSON URL when prompted.

```powershell
$url = Read-Host 'Paste the published JSON URL'
$registry = Invoke-RestMethod -Uri $url -Method Get -TimeoutSec 10 -ErrorAction Stop
if ($registry.schema -ne 1) { throw 'Unsupported registry schema' }
$registry.tools.'reelgaleo-desktop'
$registry.tools.'reelgaleo-companion'
```

### Optional local preview

From the extracted folder on Windows, run `py -m http.server 8000 --bind 127.0.0.1 --directory docs` and open [the local dashboard](http://127.0.0.1:8000/). Use Ctrl+C to stop. A local server lets the page fetch the JSON. Double-clicking the HTML file directly can block that request.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Finding the published URL](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#viewing-your-published-site)
