// screenshot.js
const { chromium, devices } = require('playwright');

(async () => {
  const url = 'https://esports-tournament-a-cfdb.bolt.host'; // change to your page or form URL
  const viewports = [
    { name: 'desktop', width: 1280, height: 800 },
    { name: 'tablet', device: devices['iPad (gen 7)'] },
    { name: 'mobile', device: devices['iPhone 12'] },
  ];

  for (const vp of viewports) {
    const browser = await chromium.launch();
    const context = vp.device ? await browser.newContext({ ...vp.device }) : await browser.newContext({ viewport: { width: vp.width, height: vp.height } });
    const page = await context.newPage();
    await page.goto(url, { waitUntil: 'networkidle' });

    // 1) Empty form
    await page.screenshot({ path: `screenshot-${vp.name}-empty.png`, fullPage: false });

    // 2) Full page
    await page.screenshot({ path: `screenshot-${vp.name}-full.png`, fullPage: true });

    // 3) Filled valid (example selectors)
    await page.fill('input[name="username"]', 'testuser');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'Password123!');
    await page.screenshot({ path: `screenshot-${vp.name}-filled.png` });

    // 4) Trigger validation error (example: clear required field)
    await page.fill('input[name="email"]', '');
    await page.click('button[type="submit"]');
    // wait a bit for validation error message
    await page.waitForTimeout(800);
    await page.screenshot({ path: `screenshot-${vp.name}-error.png` });

    // 5) (Optional) submit and capture success — only if safe to run
    // await page.fill('input[name="email"]', 'test@example.com');
    // await page.click('button[type="submit"]');
    // await page.waitForNavigation();
    // await page.screenshot({ path: `screenshot-${vp.name}-success.png` });

    await browser.close();
  }
  console.log('Screenshots saved.');
})();
