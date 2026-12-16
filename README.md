<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>OPD Goshwara — Digital OPD Register &amp; Report Generator</title>
  <meta name="description" content="Offline-first OPD register app for doctors and clinics. Log daily patient visits, generate OPD Goshwara summaries, and export clean PDF and Excel reports." />
  <link rel="icon" type="image/png" href="https://opd-goshwara.github.io/icon.png" />
  <style>
    :root {
      --bg-canvas: #ffffff;
      --bg-subtle: #f6f8fa;
      --border-default: #d0d7de;
      --border-muted: #d8dee4;
      --fg-default: #1f2328;
      --fg-muted: #656d76;
      --accent-fg: #0969da;
      --accent-emphasis: #1f883d;
      --accent-emphasis-hover: #1a7f37;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg-canvas: #0d1117;
        --bg-subtle: #161b22;
        --border-default: #30363d;
        --border-muted: #21262d;
        --fg-default: #e6edf3;
        --fg-muted: #848d97;
        --accent-fg: #2f81f7;
        --accent-emphasis: #238636;
        --accent-emphasis-hover: #2ea043;
      }
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 24px 16px;
      background-color: var(--bg-canvas);
      color: var(--fg-default);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif;
      font-size: 16px;
      line-height: 1.6;
    }

    .container {
      max-width: 896px;
      margin: 0 auto;
    }

    /* GitHub Repo Header Bar */
    .repo-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      padding: 12px 16px;
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-default);
      border-bottom: none;
      border-top-left-radius: 6px;
      border-top-right-radius: 6px;
      font-size: 14px;
      font-weight: 600;
    }

    .repo-header .file-label {
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--fg-default);
    }

    .brand-logo {
      width: 26px;
      height: 26px;
      border-radius: 6px;
      object-fit: cover;
      border: 1px solid var(--border-default);
      display: block;
    }

    .repo-header nav a {
      color: var(--accent-fg);
      text-decoration: none;
      margin-left: 16px;
      font-weight: 500;
    }

    .repo-header nav a:hover {
      text-decoration: underline;
    }

    /* Markdown Body Container */
    .markdown-body {
      padding: 32px;
      border: 1px solid var(--border-default);
      border-bottom-left-radius: 6px;
      border-bottom-right-radius: 6px;
      background-color: var(--bg-canvas);
    }

    @media (max-width: 600px) {
      .markdown-body {
        padding: 20px 16px;
      }
    }

    .hero {
      display: flex;
      align-items: center;
      gap: 20px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }

    .app-icon {
      width: 72px;
      height: 72px;
      border-radius: 16px;
      border: 1px solid var(--border-default);
      background: var(--bg-subtle);
      object-fit: cover;
      flex-shrink: 0;
    }

    h1 {
      margin: 0 0 8px 0;
      font-size: 2em;
      font-weight: 600;
      line-height: 1.25;
      padding-bottom: 0.3em;
      border-bottom: 1px solid var(--border-muted);
    }

    h2 {
      margin-top: 24px;
      margin-bottom: 16px;
      font-size: 1.5em;
      font-weight: 600;
      line-height: 1.25;
      padding-bottom: 0.3em;
      border-bottom: 1px solid var(--border-muted);
    }

    h3 {
      margin-top: 20px;
      margin-bottom: 12px;
      font-size: 1.25em;
      font-weight: 600;
    }

    p {
      margin-top: 0;
      margin-bottom: 16px;
    }

    a {
      color: var(--accent-fg);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    /* Badges */
    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 20px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      font-size: 12px;
      font-weight: 600;
      border-radius: 4px;
      overflow: hidden;
      border: 1px solid var(--border-default);
    }

    .badge span:first-child {
      padding: 3px 8px;
      background-color: #24292f;
      color: #ffffff;
    }

    .badge span:last-child {
      padding: 3px 8px;
      background-color: var(--bg-subtle);
      color: var(--fg-default);
    }

    /* CTA Buttons */
    .cta-group {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin: 20px 0 24px 0;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 8px 16px;
      font-size: 14px;
      font-weight: 600;
      border-radius: 6px;
      text-decoration: none !important;
      border: 1px solid var(--border-default);
      transition: background-color 0.15s ease;
    }

    .btn-primary {
      background-color: var(--accent-emphasis);
      color: #ffffff !important;
      border-color: rgba(31, 35, 40, 0.15);
    }

    .btn-primary:hover {
      background-color: var(--accent-emphasis-hover);
    }

    .btn-secondary {
      background-color: var(--bg-subtle);
      color: var(--fg-default) !important;
    }

    .btn-secondary:hover {
      background-color: var(--border-muted);
    }

    /* Blockquote */
    blockquote {
      margin: 0 0 16px 0;
      padding: 0 1em;
      color: var(--fg-muted);
      border-left: 0.25em solid var(--border-default);
    }

    /* Lists */
    ul {
      padding-left: 2em;
      margin-top: 0;
      margin-bottom: 16px;
    }

    li + li {
      margin-top: 0.35em;
    }

    /* Markdown Table */
    table {
      border-spacing: 0;
      border-collapse: collapse;
      width: 100%;
      margin-bottom: 16px;
      display: block;
      overflow-x: auto;
    }

    table th,
    table td {
      padding: 8px 13px;
      border: 1px solid var(--border-default);
      text-align: left;
    }

    table th {
      font-weight: 600;
      background-color: var(--bg-subtle);
    }

    table tr:nth-child(2n) {
      background-color: var(--bg-subtle);
    }

    code {
      padding: 0.2em 0.4em;
      font-size: 85%;
      background-color: var(--bg-subtle);
      border-radius: 6px;
      font-family: ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, monospace;
    }

    footer {
      margin-top: 24px;
      text-align: center;
      font-size: 13px;
      color: var(--fg-muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Top Header -->
    <div class="repo-header">
      <div class="file-label">
        <img src="https://opd-goshwara.github.io/icon.png" alt="OPD Goshwara Logo" class="brand-logo" />
        <span>OPD Goshwara</span>
      </div>
      <nav>
        <a href="#features">Features</a>
        <a href="#exports">Reports</a>
        <a href="https://opd-goshwara.github.io/privacy-policy">Privacy Policy</a>
        <a href="#support">Support</a>
      </nav>
    </div>

    <!-- Main Markdown Content -->
    <main class="markdown-body">
      <div class="hero">
        <img src="https://opd-goshwara.github.io/icon.png" alt="OPD Goshwara App Icon" class="app-icon" />
        <div>
          <h1 style="border: none; margin: 0; padding: 0;">OPD Goshwara</h1>
          <p style="margin: 4px 0 0 0; color: var(--fg-muted);">
            Offline-First Digital OPD Register &amp; Monthly Goshwara Report Generator for Android
          </p>
        </div>
      </div>

      <hr style="border: 0; border-top: 1px solid var(--border-muted); margin: 16px 0;" />

      <div class="badges">
        <div class="badge"><span>Platform</span><span>Android</span></div>
        <div class="badge"><span>Storage</span><span>Offline Local DB</span></div>
        <div class="badge"><span>Exports</span><span>PDF &amp; Excel (.xlsx)</span></div>
        <div class="badge"><span>Developer</span><span>Mahendra S Choudhary</span></div>
      </div>

      <blockquote>
        Simplify daily outpatient department (OPD) logging and generate clean, formatted Goshwara summaries in seconds—without needing an internet connection.
      </blockquote>

      <div class="cta-group">
        <a class="btn btn-primary" href="https://play.google.com/store/apps/details?id=com.msc.opdgoshwara" target="_blank" rel="noopener">
          ▶ Get it on Google Play
        </a>
        <a class="btn btn-secondary" href="https://play.google.com/store/apps/developer?id=Mahendra+S+Choudhary" target="_blank" rel="noopener">
          More Apps by Developer
        </a>
      </div>

      <h2 id="features">✨ Key Features</h2>
      <ul>
        <li><strong>Fast Daily OPD Entry:</strong> Record patient visits quickly with structured demographic, visit-type (New / Old), and diagnosis details.</li>
        <li><strong>Automated Goshwara Summaries:</strong> Instantly compile daily, date-range, and monthly OPD statistical breakdowns without manual tallying.</li>
        <li><strong>One-Tap PDF &amp; Excel Export:</strong> Generate print-ready <code>.pdf</code> registers and editable <code>.xlsx</code> spreadsheets with balanced margins and clean tables.</li>
        <li><strong>Offline-First Reliability:</strong> All clinic and patient records stay stored locally on your device—works seamlessly in low-connectivity clinics and rural health centers.</li>
        <li><strong>Local Backup &amp; Restore:</strong> Export encrypted/portable database backups and restore them anytime when switching devices.</li>
      </ul>

      <h2 id="exports">📊 Supported Report Formats</h2>
      <table>
        <thead>
          <tr>
            <th>Format</th>
            <th>Use Case</th>
            <th>Details</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>PDF Report (<code>.pdf</code>)</strong></td>
            <td>Official submission &amp; printing</td>
            <td>Formatted A4 register layout with balanced left/right margins and summary totals.</td>
          </tr>
          <tr>
            <td><strong>Excel Workbook (<code>.xlsx</code>)</strong></td>
            <td>Further analysis &amp; archiving</td>
            <td>Structured tabular data compatible with Microsoft Excel, Google Sheets, and LibreOffice.</td>
          </tr>
          <tr>
            <td><strong>Database Backup</strong></td>
            <td>Device migration &amp; safety</td>
            <td>Full offline snapshot of your OPD register for one-tap restoration.</td>
          </tr>
        </tbody>
      </table>

      <h2 id="privacy">🔒 Privacy &amp; Data Security</h2>
      <p>
        <strong>OPD Goshwara</strong> is built with a local-first architecture. Patient records and OPD entries created in the app are stored locally on your Android device and are not uploaded to external cloud servers.
      </p>
      <ul>
        <li><strong>Local Storage:</strong> You retain complete control over your clinic data, exports, and backup files.</li>
        <li><strong>Third-Party Services:</strong> The free version uses Google AdMob to display non-intrusive ads and Google Play Services for app distribution and crash diagnostics.</li>
        <li><strong>Full Policy:</strong> Need a dedicated <code>privacy-policy.html</code> page for your Google Play Console listing? Link it directly here or host it alongside this file.</li>
      </ul>

      <h2 id="support">📬 Contact &amp; Support</h2>
      <p>
        For feedback, feature requests, or bug reports regarding <strong>OPD Goshwara</strong> (<code>com.msc.opdgoshwara</code>):
      </p>
      <ul>
        <li><strong>Google Play Developer Page:</strong> <a href="https://play.google.com/store/apps/developer?id=Mahendra+S+Choudhary" target="_blank" rel="noopener">Mahendra S Choudhary</a></li>
        <li><strong>App Package:</strong> <code>com.msc.opdgoshwara</code></li>
      </ul>
    </main>

    <footer>
      &copy; 2026 Mahendra S Choudhary &bull; Hosted on GitHub Pages
    </footer>
  </div>
</body>
</html>
