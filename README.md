# Keel

A phone-first daily tracker: food and sodium, habits, a thought coach, and recipes. All data stays on your device (localStorage).

## Run it on your phone
1. Put this folder in a GitHub repo and turn on **Settings > Pages** (deploy from the main branch, root folder).
2. Open `https://<you>.github.io/<repo>/` on your phone. Camera access needs https, which Pages provides.
3. Add to Home Screen (Share menu on iPhone, browser menu on Android) to launch it like an app.

## Barcode scanning
Add food > Custom food > **Scan a barcode with the camera**. Keel reads the code (built-in BarcodeDetector, or ZXing from unpkg on browsers without it), then fetches the product from Open Food Facts and fills in the fields. That data is volunteer-entered, so check it against the package.

## Online food search
Type 3+ letters in Add food and results from USDA FoodData Central (generic foods) and Open Food Facts (packaged) appear under your own foods. It uses the shared USDA DEMO_KEY, which is rate-limited; a free personal key from fdc.nal.usda.gov can replace `DEMO_KEY` in index.html.

## Not included
The Claude-powered thought coach and photo label reading only work inside Claude, so they stay hidden here. Data does not carry over from the Claude version automatically.
