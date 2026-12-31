# RNL Logistics — Beyond Every Mile

A minimalist, responsive landing page for **RNL Logistics** featuring the brand's logo, core services, supporting services, industries served, interactive fleet catalog, and dispatch inquiry form.

## Structure

```text
.
├── index.html          # Main landing page
├── assets/
│   ├── logo.png        # Transparent metallic RNL logo
│   ├── hero-bg.png     # Minimalist expressway hero background
│   └── vehicles/       # 9 fleet drawings, 2560x960 PNG, vector sources in vehicles/svg
└── README.md
```

## Deploy with GitHub Pages

1. Upload the contents of this folder to your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select your default branch (`main`) and `/ (root)`, then click **Save**.
5. Your site will go live at `https://<username>.github.io/<repo-name>/`.

## Updating Content

- **Services & Industries:** Edit the `SERVICES`, `SUPPORTING_SERVICES`, and `INDUSTRIES` arrays inside the `<script>` tag in `index.html`.
- **Fleet:** Edit the `VEHICLES` array in `index.html` to update payload capacities, dimensions, or add new units. New drawings should use the same 8:3 canvas, with tyres ending 11/12 of the way down.
- **Contact Details:** Replace the placeholder email and phone number inside the `#inquire` section of `index.html`.
