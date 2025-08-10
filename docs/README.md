# 📚 Project Documentation

Welcome to the comprehensive documentation for the **Advanced Web Application Suite**. This documentation will help you understand, use, and contribute to our project.

## 📋 Table of Contents

### 🚀 Getting Started
- [Quick Start Guide](getting-started.md)
- [Installation](installation.md)
- [Configuration](configuration.md)
- [Development Setup](development.md)

### 🧩 Components
- [Fencing Calculator](components/fencing-calculator.md)
- [Delivery Calculator](components/delivery-calculator.md)
- [Enhanced Quote Form](components/quote-form.md)
- [Form Filler Modal](components/form-filler.md)

### 🛠️ Development
- [Architecture Overview](architecture.md)
- [API Reference](api/README.md)
- [Testing Guide](testing.md)
- [Deployment](deployment.md)

### 📖 User Guides
- [User Manual](user-guide.md)
- [Troubleshooting](troubleshooting.md)
- [FAQ](faq.md)

## 🎯 Project Overview

The **Advanced Web Application Suite** is a comprehensive Next.js application that provides multiple business tools and calculators. Built with modern web technologies, it offers a professional, responsive, and user-friendly experience.

### ✨ Key Features

- **🧮 Interactive Calculators**: Fencing and delivery cost calculators
- **📝 Professional Forms**: Enhanced quote generation and form handling
- **🎨 Modern UI**: Beautiful, accessible interface built with NextUI and Tailwind CSS
- **📱 Responsive Design**: Mobile-first approach for all devices
- **🔒 Type Safety**: Full TypeScript support for reliability
- **⚡ Performance**: Optimized for speed and user experience

### 🏗️ Technology Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS, NextUI, Radix UI
- **Forms**: React Hook Form, Zod validation
- **Animations**: Framer Motion
- **Maps**: Google Maps integration
- **Deployment**: Vercel platform

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- pnpm (recommended) or npm

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

### Open in Browser
Navigate to [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```
├── app/                    # Next.js app directory
│   ├── page.tsx          # Home page
│   ├── layout.tsx        # Root layout
│   └── globals.css       # Global styles
├── components/            # Reusable React components
│   ├── ui/               # UI components (NextUI, Radix)
│   ├── forms/            # Form components
│   └── calculators/      # Calculator components
├── hooks/                 # Custom React hooks
├── lib/                   # Utility libraries
├── public/                # Static assets
├── styles/                # Tailwind configuration
├── utils/                 # Helper functions
└── docs/                  # Documentation
```

## 🧩 Core Components

### Fencing Calculator
Advanced fencing project calculator with material costs, labor estimates, and project timeline planning.

**Features:**
- Material cost calculations
- Labor time estimates
- Project timeline planning
- Cost breakdown analysis

### Delivery Calculator
Smart delivery cost calculator with distance-based pricing and route optimization.

**Features:**
- Distance-based pricing
- Time estimates
- Route optimization
- Cost comparisons

### Enhanced Quote Form
Professional business quoting system with dynamic pricing and customer management.

**Features:**
- Dynamic pricing calculations
- Customer information management
- Quote generation
- PDF export (planned)

### Form Filler Modal
Streamlined data entry interface with validation and auto-completion.

**Features:**
- Form validation
- Auto-completion
- User-friendly interface
- Responsive design

## 🔧 Development

### Code Standards
- **TypeScript**: Strict mode enabled
- **ESLint**: Code quality enforcement
- **Prettier**: Code formatting
- **Conventional Commits**: Git commit standards

### Testing
- **Unit Tests**: Jest and React Testing Library
- **E2E Tests**: Playwright (planned)
- **Coverage**: Code coverage reporting

### CI/CD
- **GitHub Actions**: Automated testing and deployment
- **Vercel**: Automatic deployments
- **Quality Gates**: Automated quality checks

## 📚 Contributing

We welcome contributions! Please see our [Contributing Guide](../CONTRIBUTING.md) for details.

### How to Contribute
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Development Setup
1. Follow the [Development Guide](development.md)
2. Set up your environment
3. Run tests locally
4. Follow coding standards

## 🐛 Support & Issues

### Getting Help
- **Documentation**: Check this documentation first
- **Issues**: Use GitHub issues for bugs and feature requests
- **Discussions**: Join our community discussions
- **Contact**: Reach out to maintainers

### Reporting Issues
- Use the [Bug Report Template](../.github/ISSUE_TEMPLATE/bug_report.md)
- Provide detailed information
- Include steps to reproduce
- Add screenshots if applicable

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Vercel for hosting and deployment
- All contributors and supporters
- Open source community

## 📞 Contact

- **Project**: [GitHub Repository](https://github.com/yourusername/your-repo-name)
- **Issues**: [GitHub Issues](https://github.com/yourusername/your-repo-name/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/your-repo-name/discussions)
- **Maintainers**: [@maintainer](https://github.com/maintainer)

---

**Need help?** Check our [FAQ](faq.md) or [open an issue](https://github.com/yourusername/your-repo-name/issues/new)!

*Last updated: December 19, 2024*