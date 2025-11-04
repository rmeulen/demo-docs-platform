# Platform Engineering Documentation

A comprehensive documentation platform covering Platform Engineering practices, DevOps practices, DORA metrics, and customer-centric platform design.

## 📚 Topics Covered

- **Platform Engineering**: Building internal developer platforms, platform as a product, self-service capabilities, golden paths, and developer portals
- **DevOps Practices**: Continuous Integration, Continuous Delivery, Infrastructure as Code, Monitoring & Observability, and DevSecOps
- **DORA Metrics**: The four key metrics for measuring software delivery performance
- **Customer-Centric Design**: Understanding users, developer experience, platform metrics, feedback loops, and building trust

## 🚀 Quick Start

### View the Documentation

Visit the published documentation at: https://rmeulen.github.io/demo-docs-platform/

### Local Development

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Serve locally:
```bash
mkdocs serve
```

3. Open your browser to http://127.0.0.1:8000

### Build the Documentation

```bash
mkdocs build
```

This creates a `site/` directory with the static HTML files.

## 📖 Documentation Structure

```
docs/
├── index.md                          # Home page
├── platform-engineering/             # Platform Engineering docs
│   ├── index.md
│   ├── platform-as-product.md
│   ├── self-service.md
│   ├── golden-paths.md
│   └── developer-portal.md
├── devops-practices/                 # DevOps Practices docs
│   ├── index.md
│   ├── continuous-integration.md
│   ├── continuous-delivery.md
│   ├── infrastructure-as-code.md
│   ├── monitoring-observability.md
│   └── devsecops.md
├── dora-metrics/                     # DORA Metrics docs
│   ├── index.md
│   ├── deployment-frequency.md
│   ├── lead-time.md
│   ├── change-failure-rate.md
│   ├── time-to-restore.md
│   └── measuring-improving.md
└── customer-centric-design/          # Customer-Centric Design docs
    ├── index.md
    ├── understanding-users.md
    ├── developer-experience.md
    ├── platform-metrics.md
    ├── feedback-loops.md
    └── building-trust.md
```

## 🛠️ Technology Stack

- **[MkDocs](https://www.mkdocs.org/)**: Static site generator
- **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)**: Beautiful theme
- **[GitHub Pages](https://pages.github.com/)**: Hosting platform
- **[GitHub Actions](https://github.com/features/actions)**: CI/CD for automatic deployment

## 📝 Contributing

Contributions are welcome! To add or improve documentation:

1. Fork the repository
2. Create a feature branch
3. Make your changes in the `docs/` directory
4. Test locally with `mkdocs serve`
5. Submit a pull request

## 📄 License

This documentation is provided as-is for educational and reference purposes.

## 🔗 Resources

- [Platform Engineering](https://platformengineering.org/)
- [DORA Research](https://dora.dev/)
- [DevOps Institute](https://devopsinstitute.com/)
- [Team Topologies](https://teamtopologies.com/)