# 🇮🇳 Indian D2C Profitability Calculator

A lightweight, browser-based profitability calculator designed specifically for Indian D2C ecommerce brands. Unlike per-unit calculators, this tool uses a **Total Amount Input** model, allowing you to plug in exact numbers directly from your Shopify, Meta Ads, and Shiprocket dashboards at the end of the week or month.

🔗 **Live Demo**: [https://yourusername.github.io/your-repo-name/](#) *(Update this link after deploying)*

---

## ✨ Key Features

- **Total Amount Input**: No need to calculate per-unit metrics manually. Just paste your total monthly/weekly spends.
- **Indian GST Compliant**: Automatically calculates GST Output *only* on Delivered sales (as per Indian GST law, RTO/Canceled orders are not considered a "supply").
- **RTO Reality Check**: Factors in the true cost of RTO (lost forward shipping + return shipping charges).
- **Zero Dependencies**: Built with pure HTML, CSS (Tailwind via CDN), and Vanilla JavaScript. No build steps or backend required.
- **Privacy First**: All calculations happen locally in your browser. No data is sent to any server.

---

## 📊 How to Use

1. **Revenue & Funnel**: Enter your Total Sales (₹) and Total Orders. Adjust the Canceled, Delivered, and RTO percentages (they should sum to 100%).
2. **Total Costs**: Paste your total costs (inclusive of GST) for Product COGS, Packaging, Shipping (forward + return), Meta Ads, Shopify fees, and Payment Gateway fees.
3. **GST Settings**: Verify the GST rate (default is 18%, typical for electronics/accessories like phone tripods).
4. **Read the Dashboard**: Instantly see your Net Revenue, GST Liability, Total Costs, and Net Profit Margin.

---

## 🧠 The D2C Business Logic Embedded Here

| Metric | How it's Calculated | Why it Matters |
|--------|---------------------|----------------|
| **GST Output** | Calculated *only* on `Delivered Sales` | Under Indian GST law, canceled and RTO orders are not a "supply of goods". You do not owe GST on them. |
| **GST Input** | Extracted from all cost inputs (assuming they are entered as "Inc. GST") | You can claim Input Tax Credit (ITC) on your product, packaging, shipping, and Meta ad spends. |
| **Product Cost** | Should reflect COGS of *Delivered* units only | RTO units return to your inventory. They are not an immediate P&L expense, though the shipping on them is. |
| **Shipping Cost** | Should include *both* forward and RTO return charges | Indian couriers (e.g., Shiprocket, Delhivery) charge for both legs on an RTO. |

---

## 🚀 How to Deploy on GitHub Pages

1. Create a new public repository on GitHub.