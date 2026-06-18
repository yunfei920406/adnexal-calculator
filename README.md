# Adnexal Mass Malignancy Probability Calculator

> **Precision Clinical** — a refined, open-source tool for estimating adnexal malignancy probability.

A browser-based logistic regression calculator that estimates the probability of adnexal malignancy using O-RADS score and selected serum biomarkers (CEA, HE4, CA125, Size). All computations run **locally in the browser** — no data is ever uploaded.

## Live Demo

🌐 **[yunfei920406.github.io/adnexal-calculator](https://yunfei920406.github.io/adnexal-calculator)**

## Features

- **Privacy-first** — 100% client-side computation, no server, no tracking
- **Shareable links** — input values are encoded in the URL for easy sharing
- **Adjustable font size** — preference stored locally
- **Responsive** — works on desktop, tablet, and mobile
- **Print-friendly** — clean printed output for clinical documentation
- **Accessible** — semantic HTML, ARIA labels, keyboard navigation

## Model

The calculator implements a logistic regression model:

```
logit(p) = -6.14207 + 1.18241×O-RADS + 0.111881×CEA + 0.00297854×CA125 + 0.00471025×HE4 + 0.0058813×Size
```

## Usage

1. Open the [live page](https://yunfei920406.github.io/adnexal-calculator)
2. Enter O-RADS score and biomarker values
3. View the estimated probability, linear predictor, and clinical interpretation
4. Use **Copy shareable link** to save or share your inputs

Or open `index.html` directly in any browser — no build step or server required.

## Design

- **Direction**: "Precision Clinical" — inspired by premium medical journals and laboratory instruments
- **Typography**: System sans-serif with monospace for data display
- **Color**: Refined dark palette with teal-cyan medical accent
- **Components**: Card-based layout with subtle depth and smooth transitions

## References

- Thomassin-Naggara I, et al. *O-RADS MRI Score for Risk Stratification of Sonographically Indeterminate Adnexal Masses.* JAMA Netw Open. 2020;3(1):e1919896. [doi:10.1001/jamanetworkopen.2019.19896](https://doi.org/10.1001/jamanetworkopen.2019.19896)
- American College of Radiology. *O-RADS™ (US and MRI) reporting and data systems.*

## License

This project is open-source and intended for research/educational use. It is **not** a substitute for clinician judgment or institutional guidelines.

---

Made with ❤️ for clinical research transparency.
